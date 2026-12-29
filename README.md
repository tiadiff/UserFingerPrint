# PrivacyPrint Inspector: a browser fingerprint demo in React

![React and TypeScript](https://img.shields.io/badge/React-TypeScript-3178C6)
![Runs in the browser](https://img.shields.io/badge/runs-in%20the%20browser-brightgreen)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Can a website recognize you without cookies? This page shows it on your own computer. It reads what every site can read about the hardware, turns it into an ID, and lets you check that the ID is still the same after you have cleared the cookies or, in most browsers, in a private window.

It is made for developers and for people who care about privacy. Everything happens in the page: nothing is stored and nothing is sent.

[Try it](#try-it) · [When the ID stays the same](#when-the-id-stays-the-same) · [How it works](#how-it-works)

## Try it

You need [Node.js](https://nodejs.org).

```sh
git clone https://github.com/tiadiff/UserFingerPrint.git
cd UserFingerPrint
npm install
npm run dev
```

Open `http://localhost:3000`, then open it again in a private window and compare the two IDs. `npm run build` creates a static site in `dist`.

## When the ID stays the same

| What changes | Same ID? | Why |
| :--- | :---: | :--- |
| Cookies and site data are cleared | Yes | Nothing is stored in the browser |
| Private window in Chrome, Edge or Opera | Yes | The hardware looks the same |
| Private window in Firefox | No | Since version 145 it [hides the real number of processors](https://www.firefox.com/en-US/blog/fingerprinting-protections/) |
| VPN | Yes | The IP address is not used |
| Another browser | Usually no | Firefox and Safari do not tell the memory of the device, and each browser describes the graphics card in its own way |
| New monitor, graphics card or time zone | No | They are part of the ID |
| Another PC with the same hardware and settings | Yes | The ID describes a configuration, not a person |

So it is a strong signal, not a unique identity. Browsers that resist fingerprinting, such as Tor Browser, hide or change these values on purpose.

## How it works

The function `generateVisitorId` in [`utils/fingerprinting.ts`](utils/fingerprinting.ts) joins these values and computes their SHA-256:

| Signal | Source |
| :--- | :--- |
| Resolution and color depth | `screen` |
| Maker and model of the graphics card | WebGL, `WEBGL_debug_renderer_info` |
| Logical processors | `navigator.hardwareConcurrency` |
| Memory | `navigator.deviceMemory`, only in Chromium browsers |
| Platform | `navigator.platform` |
| Time zone | `Intl.DateTimeFormat` |

The name of the graphics card is cleaned of words such as ANGLE and Direct3D, which depend on the browser. Canvas, audio and fonts are left out because they change with the version of the browser.

On an address without HTTPS other than `localhost`, browsers hide the memory and the SHA-256 function. The page then uses a simpler hash, and the ID is different.

## Before you use it on a real site

In the European Union, reading the characteristics of a device to recognize it generally requires the consent of the user, as cookies do. This project is a demonstration, not a ready-made tracking library.

## License

[MIT](LICENSE)
