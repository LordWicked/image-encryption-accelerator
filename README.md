# Image Encryption Accelerator

**Ascon-AEAD128 image encryption in hardware, written as Chisel generators and running on a Digilent Nexys A7-100T FPGA.**

The PC sends an image (or a live camera feed) over USB. The FPGA encrypts the pixels on the fly while they stream through it and sends back the ciphertext with a 128-bit authentication tag. The PC decrypts and verifies the result with the official Ascon reference implementation.

![Live video through the FPGA: live camera, frame sent, encrypted by the FPGA, decrypted on the PC](docs/images/video_demo.svg)

*Live 64x64 video at ~24 fps (here with the test video instead of the camera). From left to right: the video, the frame being sent to the FPGA, what the FPGA sent back, and that frame decrypted on the PC (shown only because the tag matched). The last two are a couple of frames behind the one being sent, because the next frames are already on their way while one is decrypted.*

> Course project for [*Agile Hardware Design*](https://github.com/schoeberl/agile-hw) (2026). This README is the project report, containing what we built, why we built it this way, how to run it and what we measured.

**Running the accelerator:** Go to [8.1 Quick start](#81-quick-start-about-5-minutes).

---

## Contents

1. [Summary](#1-summary)
2. [The problem](#2-the-problem)
3. [Goals and what we delivered](#3-goals-and-what-we-delivered)
4. [Background: Ascon-AEAD128](#4-background-ascon-aead128)
5. [Design decisions](#5-design-decisions)
6. [Architecture](#6-architecture)
7. [Verification](#7-verification)
8. [How to run it](#8-how-to-run-it)
9. [Results and evaluation](#9-results-and-evaluation)
10. [How we developed it](#10-how-we-developed-it)
11. [Limitations and future work](#11-limitations-and-future-work)
12. [Repository layout](#12-repository-layout)
13. [Appendix: byte order](#13-appendix-byte-order)
14. [Team](#14-team)
15. [Use of AI tools](#15-use-of-ai-tools)
16. [References](#16-references)

---

## 1. Summary

| | |
|---|---|
| Algorithm | Ascon-AEAD128 (NIST SP 800-232): 128-bit key, nonce and tag |
| Hardware | Chisel 6 generators, SystemVerilog generated with CIRCT, Vivado 2023.2 |
| Board | Digilent Nexys A7-100T, Artix-7 `xc7a100tcsg324-1`, 100 MHz |
| Image formats | any width x height, RGB or grayscale, chosen when the hardware is generated |
| Area | ~1194 LUTs per encryption lane, **about 2% of the FPGA**; no block RAM |
| Timing | met at 100 MHz with 2.5 ns of slack on the board design |
| Speed of the logic | 90 MB/s per lane at 100 MHz |
| Speed on the board | 256x256 RGB image in **0.67 s**; live 64x64 RGB video at **~24 fps** |
| Bottleneck | the USB-UART link, ~300x slower than the encryption logic |
| Verification | chiseltest against `pyascon` test vectors, formal checks with z3; every board result checked byte for byte |

## 2. The problem

Images carry private information: medical scans, camera feeds, documents. Encrypting them is not as
simple as it looks. With a naive block cipher mode (ECB), identical blocks of pixels encrypt to
identical ciphertext, so the outline of the picture stays visible in the "encrypted" image. Encryption
also costs time and energy, which matters for small devices such as cameras and sensors that send images
all day.

We wanted an accelerator that:

- encrypts an image while it streams through, without storing it;
- leaves **no visible structure** in the encrypted image;
- also **authenticates** it, so any change on the way is detected;
- is small enough for a cheap FPGA and can be reshaped (image size, colour, parallelism) without
  rewriting the hardware.

## 3. Goals and what we delivered

The plan at the start of the course (see `docs/scrum.md`) and where we ended:

| Planned | Status |
|---|---|
| Ascon permutation and encryption core in Chisel | done, matches the reference |
| Stream a 128x128 grayscale image through the core in simulation (MVP) | done, demo on 2026-10-27 |
| Software decryption recovers the image exactly | done |
| Colour images | done: RGB and grayscale, any size, as generator parameters |
| Several images at once | done: one independent lane per image |
| Load the image over UART on the Nexys A7 | done, up to 3 Mbaud |
| Rounds-per-cycle parameter, synthesis results per setting | done: 1, 2 and 4 rounds per cycle evaluated |
| Decryption on the FPGA | not done, the PC decrypts (see [future work](#11-limitations-and-future-work)) |
| *Extra:* live camera video through the FPGA | done, ~24 fps |
| *Extra:* progress bar and image counters on the board | done |

## 4. Background: Ascon-AEAD128

Ascon is the lightweight cipher standardised by NIST in 2025 (SP 800-232). It is an **authenticated encryption** scheme: besides hiding the data, it produces a tag that proves the data was not changed.

**State.** 320 bits, as five 64-bit words `x0 .. x4`.

**Permutation round.** Three steps, only XOR, AND, NOT and rotations, which is why it maps so well to hardware:

1. *Constant addition:* a round constant is XORed into `x2`.
2. *Substitution layer:* a 5-bit S-box applied to every bit column of the five words.
3. *Linear diffusion layer:* each word is XORed with two rotated copies of itself.

**Encryption of a message.**

```
 key, nonce ──► [ init: 12 rounds ] ──► for every 16-byte block:          ──► [ final: 12 rounds ] ──► tag
                                          ciphertext = block XOR (x0,x1)
                                          (x0,x1) = ciphertext
                                          8 rounds
```

The ciphertext is the plaintext XORed with bytes that come out of the state (a keystream). Those bytes depend on the key **and the nonce**, which is why:

- the encrypted image looks like noise, even for a black image (black = zeros, and zero XOR keystream = keystream);
- the same image with a new nonce gives completely different noise;
- **a nonce must never be used twice with the same key**: otherwise XORing two ciphertexts cancels the keystream and leaks the difference between the two images.

The nonce is not secret, so it can be sent along with the ciphertext. The key is secret.

## 5. Design decisions

### 5.1 Why Ascon?
AES is the most common encryption algorithm and frequently used in dedicated cryptoprocessors, but it needs large S-box tables and key expansion. Ascon is the new NIST lightweight standard, uses only bitwise operations on a 320-bit state and gives authentication for free.
It is small in hardware and a better fit for small devices like FPGAs.
(We implement **Ascon-AEAD128 as in SP 800-232**.)

### 5.2 Chisel generators instead of fixed RTL
The course is about hardware generators, and the questions we wanted to explore (image size, colour, number of lanes, rounds per clock cycle) are a perfect fit for chisel parameters. One Scala call gives a different circuit:

```scala
new Top(width = 256, height = 256, channels = 3, numImages = 1)   // 256x256 RGB, one lane
new Top(64, 64, 1, numImages = 4, roundsPerCycle = 2)            // 64x64 grayscale, four lanes, 2 rounds per cycle
new BoardTop(64, 64, 3, baudRate = 3000000, echo = false)        // the video bitstream
```

The tests live in the same code base and run against the same generators.

### 5.3 Streaming instead of storing

The core never holds the image. Pixels come in, are grouped into 16-byte blocks, encrypted and sent out. So **the area does not depend on the resolution**: a 64x64 and a 3840x2160 image use the same circuit, only a counter is wider. No block RAM is needed.

### 5.4 Ready/valid byte streams between modules

Every module talks through Chisel's `Decoupled` (ready/valid) interface. A module only moves data when both sides agree, so modules with different speeds (UART, packer, core) can be chained without extra timing logic, and each one can be tested on its own. The MVP started with a pass-through engine with the same interface, which let the rest of the pipeline be built and tested before the Ascon core existed.

### 5.5 Colour as bytes in the same stream

An RGB pixel becomes three bytes R, G, B in the same 8-bit stream that grayscale uses. The core does not know about colour at all: `PixelFormatter` decides how many bytes a pixel gives. RGB and grayscale share
every other module.

### 5.6 One lane per image

To encrypt several images at once we replicate the whole path (formatter, packer, core, unpacker) once per image instead of sharing one core. Each lane has its own stream and its own nonce. It is simple, it scales linearly and the evaluation shows ~43 lanes fit on the FPGA.

### 5.7 One round per clock cycle

We expected that doing more permutation rounds per cycle would make the accelerator faster. We built a `roundsPerCycle` parameter (1, 2 or 4: they must divide both 12 and 8, the round counts of Ascon) and measured it (section 9.4). More rounds per cycle make the core need fewer cycles, but the circuit gets bigger and its clock slower; with 4 rounds per cycle it does not reach 100 MHz. For the whole design **1 round per cycle wins** on area, clock, latency, power and efficiency, so it is the default.

### 5.8 UART as the link to the PC

The board offers three ways to move image data: the USB-UART bridge, a microSD slot and a 10/100 Ethernet port. We chose the UART. Unlike the SD card, it needs no file system, and unlike Ethernet, it needs no network stack: before the first pixel could arrive over Ethernet, the FPGA would need an Ethernet MAC and handling for IP and UDP packets. The same USB cable also programs the board, and the PC can stay in the loop for a live demo. The downside is speed (see section 9.1), which makes Ethernet the natural next step (section 11).

- The standard 115 200 baud needs 17 s per 256x256 image. The FTDI chip on the board accepts up to **3 Mbaud**, which gives 0.67 s.
- **The board transmits 1% faster than it receives.** With exactly the same rate on both sides, tiny clock differences slowly filled the receive queue until bytes were lost (we saw this at 2 Mbaud). The receiver on the PC samples in the middle of each bit, so 1% is well within what it tolerates.
- A 256-byte queue sits between the UART receiver and the core to cover the moments the core is busy.
- On the PC, sending and receiving run in two threads at the same time (full duplex). Reading only after writing lost data, because the board answers while the image is still arriving.
- **The board resets itself for 256 clock cycles after programming.** Right after programming, the registers do not all start at their reset value: Vivado had mapped the transmitter's idle bit to a flip-flop that starts at 0, so the TX line stayed low and the PC lost the first byte. A small counter without reset holds the rest of the design in reset until it has counted to 255.

### 5.9 A new nonce for every image, sent with the ciphertext

The board starts from a fixed nonce and adds one after every image. It sends the 16 nonce bytes before each ciphertext, so the PC always knows which nonce to decrypt with. The nonce is only sent once the first byte of that image has arrived, so the PC is already listening.

### 5.10 PC tools in Python, checked with the official reference

The hardware is all Chisel. The PC side (sending images, decrypting, the video window) is written in Python because it has ready libraries for the serial port, images and the camera, 
and because it lets us decrypt with **`pyascon`, the reference implementation by the Ascon designers**. If the PC used our own Scala implementation, an error in both would go unnoticed, so we decrypt with the reference implementation instead.

### 5.11 Little-endian everywhere

Ascon-AEAD128 defines byte 0 as the least significant byte. We use that order everywhere (key, nonce, data, tag), so the core needs no byte swapping. See the [appendix](#13-appendix-byte-order).

## 6. Architecture

### 6.1 The whole system

```
 PC (Python)                         Nexys A7-100T (BoardTop)                                   PC (Python)
 ───────────                         ─────────────────────────────────────────────────          ───────────
 image / camera                      UartRx ─► Queue(256) ─► 3 bytes ─► Top ─┐                  nonce
 scale to W x H  ── RGB bytes ─────► (2-FF sync)              = 1 pixel     ├─► BoardUartTx ──► ciphertext
                    USB-UART                                                │    (1% faster)     tag
                                     nonce counter ─► 16 nonce bytes first ─┘                    │
                                     progress LEDs, 7-segment counters                     decrypt + check
                                                                                            (pyascon)
```

### 6.2 Inside `Top` (one lane)

```
 24-bit pixel ─► PixelFormatter ─► Packer ─► Ascon core ─► Unpacker ─► bytes: ciphertext, then tag
                 (RGB: 3 bytes,    (16 B →   (128-bit      (128 bit →
                  gray: 1 byte)     128 bit)  blocks)        16 B)
```

### 6.3 Modules

| Module | File | Role |
|---|---|---|
| `AsconPermutation`, `AsconRoundUnit` | `Ascon.scala` | One permutation round (constant, S-box, diffusion); `roundsPerCycle` rounds chained in one cycle |
| `Ascon` | `Ascon.scala` | The AEAD core: initialisation, data blocks, finalisation, tag |
| `PixelFormatter` | `PixelFormatter.scala` | 24-bit pixel to R, G, B bytes or one grayscale byte |
| `Packer`, `Unpacker` | `PackerUnpacker.scala` | Bytes to 128-bit blocks and back |
| `ImageLane`, `Top` | `Top.scala` | One lane per image, for a given width, height and colour mode |
| `UartRx`, `UartTx` | `UartRx.scala`, `UartTx.scala` | Serial link to the PC |
| `BoardUartTx` | `BoardUartTx.scala` | UART transmitter with a ready/valid input and a bit time in clock cycles |
| `BoardTop` | `BoardTop.scala` | The board: UART, pixel assembly, nonce per image, LEDs, display |
| `SevenSegment`, `BcdCounter` | `BoardDisplay.scala` | Drive the 8-digit display with decimal counters |
| `Main`, `ImageFile` | `Main.scala`, `ImageFile.scala` | Simulation pipeline: read and scale images, stream them through `Top` |
| `BoardMain`, `RoundsSweep`, `LanesSweep` | | Write the Verilog for the board and for the evaluation |

### 6.4 The Ascon core state machine

```
 sIdle ──start──► sInit ──12 rounds──► sWaitPixel ◄──────────────┐
                                           │ block arrives:        │ 8 rounds
                                           │ out = block XOR rate  │
                                           ▼                       │
                                        sPermute ──(not last)──────┘
                                           │ last block
                                           ▼
                                        sPad ──► sFinal ──12 rounds──► sTag ──tag sent──► sIdle
```

With one round per cycle a block costs 1 cycle to absorb plus 8 cycles of permutation: about 9 cycles
per 16 bytes for the core alone. With `roundsPerCycle = k`, the round counter steps by `k` and the
permutation takes 12/k and 8/k cycles.

### 6.5 Generator parameters

| Parameter | Where | Values | Effect |
|---|---|---|---|
| `width`, `height` | `Top`, `BoardTop` | any, image must be a multiple of 16 bytes | size of the block counter |
| `channels` | `Top`, `BoardTop` | 1 (gray) or 3 (RGB) | bytes per pixel in `PixelFormatter` |
| `numImages` | `Top` | 1 .. ~43 | number of parallel lanes |
| `roundsPerCycle` | `Top`, `Ascon` | 1, 2, 4 | rounds per clock cycle (area against cycles) |
| `baudRate` | `BoardTop` | up to 3 000 000 | UART speed |
| `echo` | `BoardTop` | true / false | UART loop-back test without the core |

### 6.6 The board protocol

For every image the PC sends `width x height x 3` bytes (R, G, B, row by row). The board answers with:

| Bytes | Content |
|---|---|
| 16 | nonce used for this image (little-endian) |
| `width x height x channels` | ciphertext |
| 16 | tag |

Images can be sent back to back; the board restarts the core after each tag.

### 6.7 On the board

| | |
|---|---|
| LEDs | progress bar of the image being encrypted (16 steps); all on when it is done |
| 7-segment display | left 4 digits: images received, right 4 digits: images encrypted |
| BTNC (centre button) | reset: counters, nonce and any half-received image |

## 7. Verification

**Reference values.** All expected values come from `pyascon`, the reference implementation of the Ascon
designers, for Ascon-AEAD128 as in SP 800-232.

**Unit and integration tests** (`sbt test`, also run by GitHub Actions on every push and pull request):

| Spec | Checks |
|---|---|
| `AsconPermutationSpec` | each step of a round (constant, S-box table, diffusion) and one full round against the reference |
| `AsconInitSpec` | the state after initialisation, for 1, 2 and 4 rounds per cycle |
| `AsconDataSpec` | the ciphertext of data blocks, for 1, 2 and 4 rounds per cycle |
| `AsconTagSpec` | the tag, for 1, 2 and 4 rounds per cycle |
| `PackerUnpackerSpec` | 16 bytes come back unchanged through pack and unpack |
| `PixelFormatterSpec` | RGB and grayscale pixel to bytes |
| `TopSpec` | whole lane: different sizes, RGB and gray, several lanes, 1/2/4 rounds per cycle, compared with the reference; refuses invalid formats |
| `ImagePipelineSpec` | a real image streamed pixel by pixel through the stream interface |
| `BoardTopSpec` | the board in simulation, through its UART pins: echo, and two images giving nonce + ciphertext + tag exactly like `pyascon` with the nonce going up; progress LEDs; decimal counter |
| `CyclesSpec` | counts the clock cycles per block for 1, 2 and 4 rounds per cycle (input for the evaluation) |
| `PassthroughCoreSpec` | the pass-through engine from the MVP passes data unchanged and respects backpressure |
| `FormalSpec` | formal checks with z3 (bounded model checking): the gray value is exact for all 2^24 pixels, R, G and B are sent once and in order with any backpressure, the packer only outputs full words, and packer plus unpacker never lose, repeat or swap a byte |

**On the board.**

- UART echo test (`tools/echo_test.py`): 1 000 000 bytes sent and received back unchanged at 2 Mbaud.
- Every image and video frame is decrypted with `pyascon` and compared with the original. Over the
  evaluation runs (dozens of images and over 1000 video frames) every result matched.
- Programming the board and sending right after it, three times in a row: no byte lost (this is what the
  power-on reset in 5.8 fixed).
- Tamper test: changing a single bit of the ciphertext makes the tag fail and nothing is shown.
- The same image sent twice gives two different ciphertexts and tags, because the nonce changes.

**Definition of Done** (from `docs/scrum.md`): a test that proves the story works, `sbt test` green in CI,
a review by a teammate before merging, docs updated when an interface changes.

## 8. How to run it

### 8.1 Quick start (about 5 minutes)

Ready bitstreams are in `bitstreams/`, so the board can run without building anything.

**You need:** a Nexys A7-100T with its micro-USB cable, Python 3.10 or newer, and Vivado to program the board (2023.2 was used; the free *Vivado Lab Edition* is enough and much smaller. On Windows keep the *cable drivers* option ticked in the installer).

```
git clone https://github.com/LordWicked/image-encryption-accelerator.git
cd image-encryption-accelerator
pip install -r requirements.txt
```

1. Connect the board to the PC with the USB cable (the port marked PROG/UART) and switch it on.
2. Program it and encrypt an image:
   
   ```
   python tools/program.py images
   python tools/send_images.py assets/128x128-pixel-art.jpg
   ```
   
   The terminal shows the nonce, the tag and `decrypted == original`. Open `output/board/side_by_side/` to see the original, the encrypted image and the decrypted one. 
   The LEDs fill up while the image is encrypted and the display counts the images.
   
   ![An image through the board: original, encrypted by the FPGA, decrypted on the PC](docs/images/images_demo.svg)
3. Live video:
   
   ```
   python tools/program.py video
   python tools/video.py                      # laptop camera
   ```
   
   No camera? `python tools/make_test_video.py` and then `python tools/video.py output/video/test.mp4`.
   In the window: `t` tamper on/off, `s` screenshot, `q` quit.

   The serial port of the board is found automatically; if that fails, add `--port COM3` (Windows) or
   `--port /dev/ttyUSB1` (Linux). If something looks wrong, see [8.6 Troubleshooting](#86-troubleshooting).

### 8.2 Requirements

| For | You need |
|---|---|
| The quick start | Python 3.10+ with `pip install -r requirements.txt`, Vivado or Vivado Lab Edition, the board |
| Simulation and tests | JDK 11 or newer, [sbt](https://www.scala-sbt.org/), [z3](https://github.com/Z3Prover/z3) for the formal checks |
| Building your own bitstream | Vivado 2023.2 (free Standard edition; the Lab edition can not synthesise) |

### 8.3 The PC tools

| Command | What it does |
|---|---|
| `python tools/program.py images` | programs the 256x256 RGB, 2 Mbaud bitstream |
| `python tools/program.py video` | programs the 64x64 RGB, 3 Mbaud bitstream |
| `python tools/program.py path/to/BoardTop.bit` | programs any bitstream |
| `python tools/send_images.py a.jpg b.png` | encrypts images on the board, one after the other (also a folder) |
| `python tools/decrypt.py` | decrypts every `.enc` in `output/board/encrypted/` again on the PC |
| `python tools/decrypt.py --tamper` | flips one bit first: the tag fails and nothing is written |
| `python tools/video.py [file]` | live video through the board |
| `python tools/echo_test.py --count 100000` | UART test, needs an `echo` bitstream |
| `python tools/bench.py --counts 1,2,4` | timing measurements, appended to `evaluation/data/board.csv` |

`send_images.py`, `video.py` and `bench.py` take `--size` and `--baud`, which must match the bitstream.
Results go to `output/` (not in git):

- `output/board/encrypted/<n>_<name>_encrypted.png`: the encrypted image;
- `output/board/encrypted/<n>_<name>.enc`: nonce + ciphertext + tag exactly as the board sent them;
- `output/board/side_by_side/<n>_<name>.png`: original, encrypted, decrypted;
- `output/video/`: screenshots of the video window.

### 8.4 Tests and simulation

```
sbt test                                   # all hardware tests (a few minutes)
sbt run                                    # simulate the pipeline on the default image, 256x256 RGB
sbt "run path/to/image.png 128 96 rgb"     # another image: width, height, gray or rgb
sbt "run a.png,b.png 128 128 rgb"          # several images at once, one lane each
sbt "run a.png 128 128 rgb 2"              # with 2 Ascon rounds per clock cycle
```

Results go to `output/`: `original.png`, `encrypted.png`, `encrypted.bin` and `tag.bin` (with several
images the names end in `_0`, `_1`, ...). The Verilog of `Top` goes to `generated/Top.sv`.

> Write the arguments **without spaces after the commas**, or sbt splits them into separate arguments.

### 8.5 Building a bitstream

For another image size or baud rate. From the repository root:

```
sbt "runMain engine.BoardMain 128 128 rgb 3000000"      # -> generated/board/BoardTop.sv
vivado -mode batch -source fpga/build.tcl               # -> generated/board/BoardTop.bit (~6 minutes)
python tools/program.py generated/board/BoardTop.bit
python tools/send_images.py --size 128 --baud 3000000 photo.jpg
```

Add `echo` after the baud rate for the UART loop-back test. `fpga/build.tcl` also writes the area, timing and power reports next to the bitstream.

**Or in the Vivado GUI:**

1. *Create Project* → RTL project.
2. Add `generated/board/BoardTop.sv` as a source and `fpga/nexys_a7.xdc` as a constraint.
3. Pick the part **`xc7a100tcsg324-1`**. Check all three parts of the name: *100t*, *csg324*, *-1*. 
  The part selected by default is a smaller chip; synthesis still works on it but the bitstream fails because the pins do not exist.
4. *Generate Bitstream*. Vivado runs synthesis and implementation first (about 6 minutes).
5. *Open Hardware Manager* → *Open Target* → *Auto Connect* → right click `xc7a100t_0` → *Program Device* with `<project>.runs/impl_1/BoardTop.bit`. 
  Close the Hardware Manager before using the PC tools.

What the three steps do:

| Step | What happens |
|---|---|
| Synthesis | turns the SystemVerilog into the parts the FPGA has (LUTs, flip-flops, carry chains) |
| Implementation | *place*: picks which physical LUT each part uses; *route*: picks the wires; then checks timing |
| Bitstream | the configuration bits for every LUT and switch; the FPGA has no processor and runs no code |

The bitstream is lost when the board is switched off; program it again after power-up.

**Reproducing the evaluation.** `sbt "runMain engine.RoundsSweep"` and `sbt "runMain engine.LanesSweep"` write the Verilog of every configuration to `generated/`; 
`fpga/ooc.tcl` gives the area, timing and power of each one (the exact commands are at the top of the scripts); `sbt "testOnly engine.CyclesSpec"` counts
the cycles; `tools/bench.py` measures the board; `python evaluation/make_graphs.py`, `make_perf.py` and `make_core.py` draw the graphs from `evaluation/data/`.

### 8.6 Troubleshooting

| Problem | Cause and fix |
|---|---|
| `program.py`: Vivado not found | set `VIVADO` to the full path of `vivado.bat` / `vivado`, or add its `bin` folder to the PATH |
| `program.py`: programming failed | board not connected or off, cable drivers missing, or the Vivado Hardware Manager is open |
| `no Nexys A7 found` | the board is off or on another port: give it with `--port` |
| "incomplete" or "TAG FAIL" on every image | wrong bitstream for `--size`/`--baud`, or the board is in the middle of an image: press **BTNC** and send again |
| A script was stopped in the middle of an image | the board is still waiting for the rest of that image: press **BTNC** before sending again |
| Random byte losses with many images | the PC is overloaded (for example Vivado running); close heavy programs |
| `could not open port` | another program uses the port (a serial terminal, another script) |
| Bitstream fails, synthesis says ~15% of 8000 LUTs | wrong part in the GUI; set *Project Settings → Project device* to `xc7a100tcsg324-1` |
| `NumberFormatException` from sbt | spaces after commas in the arguments |

## 9. Results and evaluation

All numbers come from the real board, from Vivado place and route on the Artix-7 100T, or from clock cycles counted in simulation. 
**Power figures are Vivado estimates**, not measurements. The data and the scripts that draw every graph are in `evaluation/`; `evaluation/summary.txt` lists every number.

### 9.1 The UART bottleneck

![Throughput of the UART and of the FPGA logic](evaluation/graphs/2_bottleneck.svg)

Even at 3 Mbaud the USB-UART carries ~293 KB/s; one lane of the encryption logic handles 90 MB/s at 100 MHz, about **300x more**. 
For one 256x256 image the FPGA works for 2.2 ms of the 1 s the round trip takes at 2 Mbaud:

![Where the time of one image goes](evaluation/graphs/8_time_breakdown.svg)

**Conclusion:** On this board, the link limits the speed, so a faster cipher would not shorten the time per image.

### 9.2 Time on the board

| Baud rate | 256x256 RGB | | Resolution at 2 Mbaud | Time per image |
|---|---|---|---|---|
| 115 200 | 17.05 s | | 64x64 | 78 ms (~13 per second) |
| 1 Mbaud | 1.98 s | | 128x128 | 262 ms |
| 2 Mbaud | 1.00 s | | 256x256 | 1.00 s |
| 3 Mbaud | **0.67 s** | | 64x64 at 3 Mbaud (video) | ~24 fps |

The measured times follow the theory (10 bits on the wire per byte) almost exactly, because the link is the only limit:

![Time per image against baud rate](evaluation/graphs/3_time_vs_baud.svg)

Sending several images in one go costs the same per image (0.98 s at 2 Mbaud), and the time follows the number of pixels:

![Time against number of images](evaluation/graphs/4_time_vs_images.svg)
![Time against resolution](evaluation/graphs/5_time_vs_resolution.svg)

### 9.3 Area and parallel lanes

Each lane costs ~1194 LUTs no matter the resolution, because nothing is stored. About **43 lanes** fit in 80% of the FPGA (above that, routing and timing get hard), 53 at 100%:

![Area against number of lanes](evaluation/graphs/1_area_vs_lanes.svg)

### 9.4 Rounds per clock cycle

The initial question: is it worth doing several permutation rounds per clock cycle? 
We generated the core with 1, 2 and 4 rounds per cycle and measured each one.

**The whole lane (`Top`).** The lane moves one byte per cycle in and out, so it needs ~17.7 cycles per block no matter how fast the core is. 
More rounds per cycle only bring a slower clock and more area:

![Rounds per cycle: area, clock and throughput](evaluation/graphs/6_rounds_per_cycle.svg)
![Performance of 1, 2 and 4 rounds per cycle](evaluation/graphs/7_fpga_performance.svg)

**The core alone.** Without the byte interface the core does get faster per cycle (9.6, 5.3 and 3.2 cycles per block). 
Spending the same LUTs on more cores instead, 1 and 2 rounds per cycle reach about the same total with the FPGA filled, and 1 round needs the least energy per byte:

![Ascon core alone](evaluation/graphs/9_core_alone.svg)

| Rounds per cycle | LUTs (core) | Max clock | Cycles per block | One core | Cores in 80% | All cores | Energy |
|---|---|---|---|---|---|---|---|
| 1 | 1052 | 149 MHz | 9.6 | 250 MB/s | 48 | 12.0 GB/s | 0.19 nJ/B |
| 2 | 1681 | 131 MHz | 5.3 | 396 MB/s | 30 | 11.9 GB/s | 0.31 nJ/B |
| 4 | 3265 | 60 MHz | 3.2 | 302 MB/s | 15 | 4.5 GB/s | 1.27 nJ/B |

**Conclusion:** 1 round per cycle. Unrolling helps one core, but not the chip as a whole, and costs energy. 4 rounds per cycle does not even meet the 100 MHz board clock.

### 9.5 Power

Vivado estimates 0.111 W on chip for the whole board design (0.097 W static, 0.014 W dynamic), so about **0.11 J per 256x256 image** at 2 Mbaud. 
Most of it is the static power of the chip, paid while waiting for the UART.

## 10. How we developed it

### 10.1 Process

We worked in one-week Scrum sprints (Tuesday to Tuesday) with a GitHub Projects board, GitHub issues as the backlog, a rotating Scrum master, 
asynchronous stand-ups in the group chat and a short review and retrospective every week (notes in `scrum/Management/`). 
Every change to `main` goes through a pull request and a green CI run, and most pull requests were also reviewed by a teammate.

### 10.2 Timeline

| Dates | What happened |
|---|---|
| Sep 29 – Oct 6 | Topic, user stories and MVP chosen; repository, CI and Scrum board set up |
| Oct 6 – Oct 13 | Pass-through engine with the stream interface; Scrum management docs |
| Oct 13 – Oct 20 | Packer and unpacker; MVP scope cut to simulation only, to leave time for testing |
| Oct 20 – Oct 27 | Ascon core, byte order convention, pipeline with Verilog output. **MVP demo on Oct 27** |
| Oct 27 – Nov 3 | Ascon fixes after the MVP; plan for colour, image size and evaluation |
| Nov 3 – Nov 10 | Image size as a generator parameter; core moved to full 128-bit blocks; RGB and grayscale |
| Nov 10 – Nov 17 | Several images (one lane each); rounds per cycle; first runs on the Nexys A7 |
| Nov 17 – Nov 29 | The board in the repository step by step (UART, encryption, nonce, display, PC tools, video), evaluation, this report |

### 10.3 How the plan changed

- **MVP scope.** The first MVP was close to the whole project. 
With one week left we cut it to simulation only (fixed key and nonce, no associated data), which left time to test it properly.
- **Order of features.** Colour and image size came before the board, because the board needed a stable pipeline to be useful.
- **Decryption on the FPGA** was planned for sprint 3 and dropped: 
  the evaluation showed the link, not the logic, limits everything, and decrypting on the PC with the reference implementation is also a stronger check of the hardware.
- **The board was harder than the simulation.** Real problems only showed up there: bytes were lost at 2 Mbaud because both clocks were "the same" (fixed with the 1% faster transmitter), 
  the PC lost data when it wrote before reading (fixed with full duplex), the first nonce left before the PC listened (fixed by waiting for the first byte), and the first byte lost right after programming in some builds (fixed with the power-on reset, after finding the flip-flop that started at 0).
- **Live video** was not in the plan. Once images worked at 3 Mbaud, 64x64 frames were small enough for ~24 fps, so we added it as the demo.

### 10.4 What we would do differently

- Get a minimal design on the real board in the first weeks. Simulation hid the UART problems.
- Write issue descriptions with a clear *done when*; several issues were understood differently by different people.
- Measure early. Our first guess was that the cipher would be the slow part.

## 11. Limitations and future work

| Limitation | Possible next step |
|---|---|
| **Fixed key** built into the bitstream (`00 01 .. 0f`) | load it at run time, over the UART or from the board switches |
| **The nonce restarts after a reset** or a new bitstream, so a key-nonce pair can repeat | keep the counter in flash, or use a random nonce from a hardware random source |
| No padding: the image must be a multiple of 16 bytes | Ascon padding for the last partial block |
| No associated data | authenticate a header (size, format, frame number) without encrypting it |
| UART limits the speed to ~300 KB/s | Ethernet (the board has a port) or PCIe; then several lanes could run at once |
| Decryption runs on the PC | a decryption mode in the core: the same permutation and XOR, but the received ciphertext goes back into the state, plus a check of the received tag |
| The board uses one lane | with a faster link, `BoardTop` could feed several lanes of `Top` |
| The lane moves 1 byte per cycle | a wider interface would let unrolled cores pay off |

**Biggest remaining uncertainty:** the board only ever ran one lane at UART speed (~300 KB/s). The 90 MB/s per lane and the ~43 parallel lanes come from simulation and Vivado reports, not from measurements on the board, because the link could not feed them.

## 12. Repository layout

```
src/main/scala/engine/   Chisel hardware: Ascon, Top, PixelFormatter, Packer, UART, BoardTop
                         and the Scala programs (Main: simulation pipeline, BoardMain, RoundsSweep, LanesSweep)
src/test/scala/engine/   chiseltest specs, checked against pyascon values
fpga/                    nexys_a7.xdc (pins), clock.xdc, build.tcl, program.tcl, ooc.tcl (Vivado in batch mode)
bitstreams/              ready bitstreams for the board (images and video)
tools/                   PC side in Python: program, send_images, decrypt, video, bench, ascon.py (pyascon)
evaluation/              measured data (data/), the graphs (graphs/) and the scripts that draw them
docs/                    Ascon specification, project idea, Scrum plan, images for this README
scrum/                   sprint reviews and retrospectives
assets/                  test images
generated/, output/      written by the tools, not in git
```

## 13. Appendix: byte order

All multi-byte values are little-endian, as in Ascon-AEAD128 (SP 800-232): byte 0 is in bits 7..0. In Chisel that is what `Vec(bytes).asUInt` gives; in Python, `int.from_bytes(b, "little")`. The core has no byte-swapping logic.

| Value | Width | Format |
|---|---|---|
| Key, nonce | 128 bit | 16 bytes as one little-endian integer |
| Data block | 128 bit | 16 bytes; bytes 0..7 go into `x0`, bytes 8..15 into `x1` |
| Tag | 128 bit | `x3` (bytes 0..7) and `x4` (bytes 8..15) after finalisation, XORed with the key |

**Stream order:** pixels row by row, top-left first; for RGB, R then G then B.

**Example.** Key = nonce = bytes `00 01 .. 0f`:

```
io.key = 0x0f0e0d0c0b0a09080706050403020100
x1     = 0x0706050403020100   (key bytes 0..7)
x2     = 0x0f0e0d0c0b0a0908   (key bytes 8..15)
```

For the plaintext bytes `00 .. 1f` the tag is `a28657f6e82fe53d08b09eff9330bd2b`.

**In Python:**

```python
key_int = int.from_bytes(key_bytes, "little")
blocks  = [int.from_bytes(data[i:i + 16], "little") for i in range(0, len(data), 16)]
```

## 14. Team

| Member | GitHub | Main contributions |
|---|---|---|
| Maximilian Eberl | `LordWicked` | Ascon round function and core, byte order convention, rounds per cycle, evaluation sweeps and graphs, ready bitstreams |
| André Amorim | `andlpam` | UART receiver and transmitter, Scrum management docs, the board link and encryption in `BoardTop`, PC tools, board measurements, formal verification |
| Jorge Silva | `rusbeko` | Pass-through engine, packer, top level and Verilog output, image pipeline, image size, colour and several lanes, FPGA constraints and scripts, board display and progress bar, live video |
| Arjun Babu Anand | `ARJUN-BABS` | Image conversion scripts and golden reference (sprint 1), test video for the video demo, README sections, references |

## 15. Use of AI tools

We used AI assistants, mainly Claude (Anthropic) and Gemini (Google). What we used them for most:

- **Understanding Ascon:** how the state, the permutation and the AEAD mode work.
- **Code, especially the test benches in Scala.** The expected values in the tests come from `pyascon`, not from an assistant.
- **The Python scripts on the PC**, such as sending the images and the video window.
- **Debugging sbt errors** and other build problems.
- **The presentation and this report:** the structure and look of the slides, and drafting and editing parts of this README.

AI-assisted work went through the same process as everything else: a pull request (most of them reviewed by a teammate) and a green CI run. No result relies on an assistant's statement: expected values come from `pyascon`, area and timing from Vivado, and time measurements from the board. The design decisions are ours, and we are responsible for all code and text in this repository.

## 16. References

- NIST SP 800-232, *Ascon-Based Lightweight Cryptography Standards for Constrained Devices*, 2025 (`docs/ascon-spec.pdf`).
- C. Dobraunig, M. Eichlseder, F. Mendel, M. Schläffer, *Ascon v1.2*, specification (`docs/ascon-spec-old.pdf`).
- `pyascon`, reference implementation in Python by the Ascon designers: https://github.com/meichlseder/pyascon
- Chisel: https://www.chisel-lang.org
- Digilent, *Nexys A7 Reference Manual*.
- AMD/Xilinx, *Vivado Design Suite User Guide* (UG901 synthesis, UG904 implementation).

License: see [LICENSE](LICENSE).
