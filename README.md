# OSI Model Lab

The OSI Model Lab module from [Patch Bay](https://rafikiscyent888.github.io/Patch-Bay/), lifted out and given its own page — for handing students the OSI model on its own, without the other seven modules around it.

**Live site:** https://rafikiscyent888.github.io/OSI-Model/

## What's inside

| | |
|---|---|
| **Data Flow — Encapsulation Journey** | Type a message and watch it travel: down the seven layers on the sending host, across the wire, and back up the seven on the receiving host. It gains a header at each layer on the way down and sheds one on the way up. Step it with **Next** / **Back**, or send a new message |
| **The OSI stack** | All seven layers, bottom to top, with what each one actually does |
| **Port &amp; protocol lookup** | A searchable table of common ports — search by number or by name (`443`, `dns`, `ssh`) |

## How it's built

One self-contained HTML file — fonts embedded, no external requests, no build step, no server. It follows the system's light/dark theme with an in-page override, and prints cleanly.

Copied verbatim from Patch Bay: the markup, CSS and JavaScript for this module are unchanged, so the two stay in step. Only the page title, header text and footer differ.

## Usage

Open `index.html` in a browser, or use the GitHub Pages link above.

## Disclaimer

For educational purposes only. Not affiliated with, endorsed by, or sponsored by CompTIA®. All trademarks belong to their respective owners.
