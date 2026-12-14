<p align="center">
  <img src="assets/icon.png" alt="SINDEN Nesting Optimizer" width="88" height="88" />
</p>

<h1 align="center">SINDEN Nesting Optimizer</h1>

<p align="center">
  <strong>Free Windows program that nests DXF parts of any shape onto sheets, for CNC laser or plasma cutting.</strong><br />
  Works offline · No accounts · No subscriptions · 6 languages (EN, ES, PT, FR, DE, IT)
</p>

<p align="center">
  <a href="https://github.com/alvaro-sandoval/sinden-nesting-optimizer/releases/latest"><strong>⬇️ Download for Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/MANUAL.md"><strong>📖 User manual</strong></a>
  &nbsp;·&nbsp;
  <a href="README.es.md"><strong>🇪🇸 Leer en español</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.sinden.com.co"><strong>🌐 www.sinden.com.co</strong></a>
</p>

---

<p align="center">
  <img src="screenshots/principal.png" alt="371 parts nested on 4 sheets" width="900" />
</p>

| Parts inside holes | Workshop PDF report | Units, language and theme |
|---|---|---|
| <img src="screenshots/huecos.png" alt="Parts inside holes" /> | <img src="screenshots/reporte-pdf.png" alt="Workshop PDF report" /> | <img src="screenshots/configuracion.png" alt="Units, language and theme" /> |

---

## Why this program exists

At **SINDEN** we have benefited for many years from free and open-source software. **SINDEN Nesting Optimizer** is our way of giving back: a shop-ready nesting program, **free for personal and commercial use**, with no sign-up and no artificial limits. It is the companion of our [SINDEN Cut Optimizer](https://github.com/alvaro-sandoval/sinden-cut-optimizer) (straight guillotine cuts).

> **About this repository:** it hosts the Windows installer and the documentation. The source code is private.

---

## ⬇️ Download and installation

From [**Releases**](https://github.com/alvaro-sandoval/sinden-nesting-optimizer/releases/latest) download:

| File | For | Size |
|---|---|---:|
| `SINDEN.Nesting.Optimizer_…_x64-setup.exe` | Most users | ~56 MB |
| `SINDEN.Nesting.Optimizer_…_x64_en-US.msi` | Company (MSI) deployments | ~57 MB |

**Requirements:** Windows 10 or 11, 64-bit. No internet needed to work.

> ⚠️ **This program has no Windows certificate** (commercial certificates are paid and the program is free). During installation the blue **“Windows protected your PC”** screen may appear: click **“More info”** and then **“Run anyway”**. Download it only from this page; each release lists **SHA-256** codes so you can check the file is the original.

Calculations run on your computer: your parts and projects are never uploaded. It only connects when you press “Check for updates” or “Donate”. What changed in each version is in [Releases](https://github.com/alvaro-sandoval/sinden-nesting-optimizer/releases).

---

## ✨ Main features

- **DXF parts of any shape**, with holes; small parts can go inside the holes of others. Quantity can be read from the file name (for example `flange_C4.dxf`).
- **Sheets** of several sizes, with trim, spacing and margins; per-part rotations (including free rotation) and mirroring.
- **Common-line cutting** (optional) and **micro-joints** so parts do not drop.
- **Locks**: keep the sheets that came out well and recalculate the rest.
- **Export** machine DXF (with exact circles and arcs), PDF report, part list, PNG/SVG images and QR labels.
- **Millimetres, centimetres and inches**, light and dark theme, built-in manual (`F1`).

> **Before a production run:** cut one test sheet first and check the dimensions, especially with common-line cutting (the kerf must match your machine) or micro-joints. Always review the DXF before sending it to the machine.

---

## ♥ Support the project

The program is free and will stay free. If it saves you material and time, you can support it with a [voluntary PayPal donation](https://www.paypal.com/donate/?hosted_button_id=9SQFTA57UALT6). Thank you!

---

## 📄 License and credits

- **SINDEN Nesting Optimizer** is **freeware**: you may download, install and use it at no cost for personal or commercial purposes. Selling the installer or passing it off as your own work is not allowed. It comes without warranty: you must check the results before cutting.
- The nesting engine uses [**PackingSolver**](https://github.com/fontanf/packingsolver) by Florian Fontan (MIT license). All third-party licenses are in [`LICENCIAS_TERCEROS.txt`](LICENCIAS_TERCEROS.txt) and inside the installer.
- Developed by SINDEN with the help of the AI assistants Claude (Anthropic) and Gemini (Google).

---

## 💬 Feedback and bugs

Open an [Issue](https://github.com/alvaro-sandoval/sinden-nesting-optimizer/issues) in this repository. **Menu → About** shows the version; the program's diagnostic log helps review any failure.
