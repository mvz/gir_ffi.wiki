**The below is no longer relevant, as the code [has been incorporated](https://github.com/mvz/ruby-gir-ffi/issues/32) in GirFFI.**

Let the GLib/GTK systems set the idle loops for a snappy, responsive UI:

```ruby
GLib.idle_add GLib::PRIORITY_DEFAULT_IDLE, Proc.new{Thread.pass; true}, nil, nil
```

Without this line before `GTK.main`, `^C` will not halt the program, and other `Thread.new{...}` will never run.