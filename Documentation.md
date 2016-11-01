# Contributing to the Documentation
All the language data are stored in [/public/data/](https://github.com/parkjs814/DuoCoder/tree/master/public/data), in the form of /public/data/[`category`](https://github.com/parkjs814/DuoCoder/tree/master/public/data/var)/[`subcategory`](https://github.com/parkjs814/DuoCoder/tree/master/public/data/var/data_structure)/[`language`](https://github.com/parkjs814/DuoCoder/tree/master/public/data/var/data_structure/cpp)/.

In each `language` directory, there are two files.

# code.`ext`
Extension `ext` is same as the name of its parent `language` directory.

It contains the source code which appears on [_ACE editor_](https://github.com/ajaxorg/ace) on the application.

For the sake of exact matching among languages, code parts should be wrapped with
`#(no){[` and `]}`.

Correspondent code parts among languages share the same `(no)` in the wrapper.

It starts from 0 and increases by 1, but does not have to be in order.

# desc.md