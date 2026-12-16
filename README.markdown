# Findcoms: Find COM and tty serial ports #

Find virtual serial (COM) port names for connected Arduinos and Pololu
AVR programmers. Write a file with the discovered name so that you can
use it in a makefile.

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Findcoms: Find COM and tty serial ports](#findcoms-find-com-and-tty-serial-ports)
  - [Installing](#installing)
    - [Linux (Ubuntu)](#linux-ubuntu)
      - [Install Tcl](#install-tcl)
      - [Install Tcllib](#install-tcllib)
    - [Windows](#windows)
      - [Install Tcl/Tk and Tcllib](#install-tcltk-and-tcllib)
  - [What devices does it detect?](#what-devices-does-it-detect)
  - [Detecting a device (Windows)](#detecting-a-device-windows)
  - [Using the detected device in a makefile](#using-the-detected-device-in-a-makefile)

<!-- markdown-toc end -->

## Installing ##

### Linux (Ubuntu) ###

#### Install Tcl ####

```
sudo apt install tcl
```

#### Install Tcllib ####

Findcoms needs [Tcllib](https://www.tcl-lang.org/software/tcllib/) for
the [cmdline](https://wiki.tcl-lang.org/page/cmdline) package.

```
sudo apt install tcllib
```

### Windows ###

#### Install Tcl/Tk and Tcllib ####

The [Magicsplat](https://www.magicsplat.com/tcl-installer/index.html)
Tcl/Tk distribution includes Tcllib.

## What devices does it detect? ##

Starting Findcoms with the `-d?` flag will tell you which devices it
can detect.  The screenshot below shows this along with the `TCLLIB`
environment variable you'll need.

![List d params shot](/images/list_d_params_shot.png)

## Detecting a device (Windows) ##

The screenshot below shows Findcoms looking for a connected [Pololu USB AVR
Programmer v2](https://www.pololu.com/product/3170).  This is a
composite USB device -- it shows up as two COM ports.  One is a
USB/UART interface, and the other is an AVR ISP programmer.  Findcoms
writes the COM port for the ISP programmer to `vcp.txt` -- the default filename.

![Pololu isp detection shot](/images/pololu_isp_detection_shot.png)

## Using the detected device in a makefile ##

You can use the contents of `vcp.txt` in a makefile with a shell
command:

isp_vcp = $(shell cat vcp.txt)

You can add `vcp.txt` as a prerequisite for something like a
`burn_flash` target to make sure the file is updated before the recipe
is executed.

