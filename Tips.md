Tips on how to get things done with GirFFI.

## Gdk::Color

Gdk::Color has no constructor taking color values, so you have to set each value separately, like so:

    clr = Gdk::Color.new
    clr.red = 0xffff
    clr.green = 0x8888
    clr.blue = 0x0

## Multi-threaded applications
Let the GLib/GTK systems set the idle loops for a snappy, responsive UI:

   ``GLib.idle_add GLib::PRIORITY_DEFAULT_IDLE, Proc.new{Thread.pass; true}, nil, nil``

Without this line before `GTK.main`, `^C` will not halt the program, and other `Thread.new{...}` will never run.
