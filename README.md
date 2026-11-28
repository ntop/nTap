![ntop][ntap_logo]
# nTap
This repository contains open source components and extensions for nTap available at https://www.ntop.org/products/packet-capture/ntap/

Here you can find:
* Add-on and extensions
* Code examples of applications that can interact with nTap
* Documentation

Enjoy!

[ntap_logo]: https://www.ntop.org/wp-content/uploads/2025/06/ntap-icon.png

[ntop_logo]: https://camo.githubusercontent.com/58e2a1ecfff62d8ecc9d74633bd1013f26e06cba/687474703a2f2f7777772e6e746f702e6f72672f77702d636f6e74656e742f75706c6f6164732f323031352f30352f6e746f702e706e67

### Documentation

If you want to learn more about nTap please visit the [User's Guide](https://www.ntop.org/guides/ntap/).

### Building the User's Guide

The nTap User's Guide is a [VitePress](https://vitepress.dev) project in `doc/` (Markdown pages, same
URLs as the old Sphinx guide: `/guides/ntap/<page>.html`). Requires Node 18+ and `make`.

```
cd doc
make dist                 # build the static site into doc/dist (runs npm install if needed)
make serve                # build, then serve it at http://localhost:4173/guides/ntap/   (PORT=8080 make serve)
npm run dev               # live reload while editing: http://localhost:5173/guides/ntap/
```

The pages are the `.md` files of `doc/`, the sidebar is `doc/.vitepress/nav.json`.

### Details
For more information about nTap, please visit [http://ntop.org](https://www.ntop.org/products/packet-capture/ntap/).
