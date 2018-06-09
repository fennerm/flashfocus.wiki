# The Flashfocus Wiki

This wiki provides explanations of some of flashfocus' more niche features, see
the README for basic usage.


## Flashing the Current Window

Flashfocus contains two options for flashing the currently active window.

- `flash_window` is implemented in python with no extra dependencies. Its
  fairly fast and should work fine for most people.

- `nc_flash_window` is ~4X faster than `flash_window`, but requires the
  OpenBSD flavor of `netcat` to be installed (`openbsd-netcat` on Arch).


## Defining Window-Specific Flash Rules in Config File


Flash rules are defined by matching the WM_CLASS property of a window. To get
the WM_CLASS property of a window use `xprop WM_CLASS` and click on a window.
The property is a tuple of the form (window-id, window-class). The window-class
is usually the name of the application, but not always.

Say I'd like to set all `termite` windows to 80% opacity but leave other
windows at full opacity:

```yaml
rules:
  - window-class: Termite
    default-opacity: 0.8
```


I also would prefer that `firefox` windows are not flashed on focus:

```yaml
rules:
  - window-class: Firefox
    flash-on-focus: False
  - window-class: Termite
    default-opacity: 0.8
```


For more complicated rules, you can use (python-style) regexes:

```yaml
rules:
  - window-id: ^(?!termite)$
    default-opacity: 0.8
```

