**NOTE:** This is a preliminary document. Everything in here is subject to change without notice.

## Version 1.0 (initial release)

### Expected delivery date

Mid 2014

### System requirements

The initial release of Final Term will officially support (i.e. work on, and ideally ship in the repositories of) **the latest versions** of the following distributions:

* [Fedora](http://fedoraproject.org/)
* [Ubuntu](http://www.ubuntu.com/)
* [Mint](http://www.linuxmint.com/)

The required versions of the dependencies will be:

* [GTK+](http://www.gtk.org) 3.10 (because of [GtkHeaderBar](https://developer.gnome.org/gtk3/stable/GtkHeaderBar.html))
* [Clutter](http://blogs.gnome.org/clutter/) 1.12 (because of [relevant deprecations](https://developer.gnome.org/clutter/stable/ClutterBoxLayout.html#clutter-box-layout-set-alignment))
* [Mx](https://github.com/clutter-project/mx) 2.0 (_if released in time_; because of [the ability to disable shading](https://github.com/clutter-project/mx/pull/88))

The only shell supported by this release will be [bash](http://www.gnu.org/software/bash/).

### Features

**NOTE:** For issues associated with this release, see [the initial release milestone](https://github.com/p-e-w/finalterm/issues?milestone=1&state=open).

The following currently unimplemented features are expected to be delivered with this release:

* Fully working terminal emulation
* Tabbed terminals
* Split terminals
* Terminal output selection / copy and paste


## Version 2.0

### Expected delivery date

TBA

### System requirements

TBA

### Features

The following features are expected to be delivered with this release:

* Support for shells other than bash (at least [zsh](http://www.zsh.org/))
* [Python](http://www.python.org/)-based plugin system
* [Mac OS X](http://www.apple.com/osx/) support