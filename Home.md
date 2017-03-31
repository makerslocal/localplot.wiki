## localplot

The shop now owns a barebones HPGL cutting program called [https://github.com/makerslocal/localplot localplot].

## Install

Compile from source with qmake or qtcreator. I haven't built any packages yet..

## Usage

* In Inkscape, click 'Save As' and save your path as a .hpgl file.
* Make sure your user has serial device privileges. 
* Connect the USB->Serial adapter from the USCutter to the computer.
* Open localplot.
* Find the serial device and click 'Connect' (the default settings should work).
* Open the hpgl file. Click 'Load'
* Check the file in 'View' and 'Read' panes.
* Click 'Plot!'