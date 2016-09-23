Welcome to the cl-fm wiki!

As of 22 Sept 2016,

Highly experimental code.  Should not really be published.

Works:

* Directory navigation by double-clicking directories;
* Also, left arrow goes up to parent - as well as ^.

Does not work
* dragging to other apps, as cl-cffi-gtk is broken. See [this issue](https://github.com/crategus/cl-cffi-gtk/issues/44) - basically, there is no way to set selection data when someone requests it.
* Drag and drop are close, just reporting for now.

Stupid
* double-clicking files starts vlc, for now - will dispatch on type soon.
* drag and drop are a little clunky with selections.