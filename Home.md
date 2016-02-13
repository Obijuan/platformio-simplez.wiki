![](https://github.com/Obijuan/platformio-simplez/raw/master/doc/images/atom-simplez-grammar-example-1.png)

# Introduction
Support for the Simplez soft-processor in [PlatformIO](http://platformio.org)

This is a **working repo** for testing and developing building scripts, boards and platforms definition. When they are ready, they will be pull-requested to the PlatformIO main project

![](https://github.com/Obijuan/platformio-simplez/raw/master/doc/images/simplez-leds_on-asm-1.png)

# Installation

* **Install Platformio + FPGA**: [Follow these instructions](https://github.com/bqlabs/Platformio-FPGA/wiki/Platformio-FPGA-wiki-home)

* **Clone the platformio-simplez repo** and enter into the platformio-simplez folder

    ```bash
$ git clone https://github.com/Obijuan/platformio-simplez.git
$ cd platformio-simplez/
    ```

* **Install platformio-simplez**:
```bash
$ scons install
$ pio platforms install simplez
```

* **Install the simplez toolchain**:
```
$ pip3 install toolchain-simplez
```

* **Test the hello world program**:
```bash
$ cd examples/simplez/simplez-blink
$ pio run
[Sat Feb 13 09:31:10 2016] Processing icestick-simplez 
(platform: simplez, board: icestick-simplez, framework: simplez-fw)
-------------------------------------------------------------------------------
sasm src/blink.asm -o src/blink.list
Assembler for the SIMPLEZ microprocessor (Version: v1.2)
Released under the GPL license

OK! Machine code for SIMPLEZ generated

File: src/blink.list
Size:   9 words
Code: 7 words
data: 2 words
========================= [SUCCESS] Took 0.31 seconds =========================
$
```

* **Upload the bitstream into the FPGA**:
```
$ pio run --target upload
```

# Simplez syntax Highlighting in Atom

Install Atom and the package simplez-asm. [Follow these instructions](https://github.com/Obijuan/simplez-grammar)


# Authors
* Juan González (Obijuan)  


# License
![](https://github.com/Obijuan/platformio-simplez/raw/master/doc/images/bq-logo-cc-sa-small-150px.png)

Licensed under a GPL v2 and [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)
