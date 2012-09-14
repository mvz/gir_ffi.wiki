GirFFI is a Ruby-FFI-based binding to the GObjectIntrospection API. Using GObjectIntrospection makes it possible to always have up-to-date Ruby bindings for Gtk+ and related libraries.

Given up to date introspection information, GirFFI generates bindings for any GObject based library automatically.

* [[Tips]]
* [[Debian Package]]

### Multi-threaded applications
Let the GLib/GTK systems set the idle loops for a snappy, responsive UI:

   ``GLib.idle_add GLib::PRIORITY_DEFAULT_IDLE, Proc.new{Thread.pass; true}, nil, nil``

Without this line before `GTK.main`, `^C` will not halt the program, and other `Thread.new{...}` will never run.
