![ntap_logo]
# nTap
This repository contains open source components and extensions for nTap available at https://www.ntop.org/products/packet-capture/ntap/

Here you can find:
* Add-on and extensions
* Code examples of applications that can interact with nTap
* Documentation

Enjoy!

[ntap_logo]: https://www.ntop.org/images/2025/06/ntap-icon.webp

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
