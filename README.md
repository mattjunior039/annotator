# Private Annotator

Label images in your browser without uploading them. Draw boxes, polygons, masks, lines and keypoints, then export to YOLO, COCO, Pascal VOC or CSV.

**[Open the app](https://mattjunior039.github.io/annotator/)**. There's nothing to install. It's tested in desktop Chrome.

![The editor with a lily stem cross-section. Vascular bundles are outlined in green and cells in red.](docs/editor.jpg)

*A lily stem with 90 outlines loaded from a COCO file. Image by Genevieve Buckley (CC0).*

## What it does

- Opens YOLO, COCO and Pascal VOC datasets with their labels, and exports the same formats plus CSV and JSON.
- Keeps images on your device. Each workspace is encrypted in browser storage, with an optional password and encrypted backups.
- Can be saved in Chrome for offline use.
- Suggests labels if you want help: from a detector that runs on your device, your own vision API key, or an AI editor such as VS Code Copilot. Suggestions wait for your review unless you turn on auto-apply.
- Lets someone else label a copy and send back changes for you to approve, or join you live.

Images leave your device only when you share, export or approve an AI request.

## Status

It's a working prototype with more than 200 unit tests, plus browser tests in Chromium that use synthetic images. Nobody has independently reviewed the encryption, so don't use it for medical or other sensitive images yet. A workspace holds up to 10,000 images of up to 4 megapixels and 8 MiB each, though speed at that size hasn't been certified. The guide lists the [other limits](docs/guide.md#known-limitations).

## Run it yourself

You need Node.js 22.12 or newer.

```sh
npm ci
npm run dev
```

`npm test` runs the unit tests and `npm run test:browser` runs the browser tests.

## How it's built

TypeScript and React. Images and labels are encrypted with AES-256-GCM and stored in the browser's private file system, with SQLite (WebAssembly) for the records. The on-device detector is RT-DETR.

- [Guide](docs/guide.md): every feature, shortcut and export format
- [Architecture](docs/architecture.md)
- [Privacy and threat model](docs/privacy.md)
- [Storage format](docs/storage-format.md)
- [How it's tested](docs/verification.md)
- [Hosting your own copy](deploy/README.md)

[MIT License](LICENSE)
