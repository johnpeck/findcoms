# Findcoms #

Find virtual serial (COM) port names for connected Arduinos and Pololu
AVR programmers. Write a file with the discovered name so that Make
can access it.

## Prerequisites ##

Findcoms is written in Tcl, and thus needs Tcl to
run. [ActiveState](https://www.activestate.com/products/tcl/) has nice
installers for Windows and Linux. The ActiveTcl distribution comes
with the
[textutil](http://docs.activestate.com/activetcl/8.5/tcl/tcllib/textutil/textutil.html)
package, part of Tcllib, which you'll also need.

If you're using Windows, you'll need the
[TWAPI](https://twapi.magicsplat.com/) package. The ActiveState
distribution includes this, as does [Magicsplat Tcl/Tk for
Windows](https://www.magicsplat.com/tcl-installer/index.html).

## What devices does it detect? ##

![List d params shot](/images/list_d_params_shot.png)



