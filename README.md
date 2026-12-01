# Comb Code

A color code made of hexagons. Make one from text or a link, scan it with a camera or a photo, lock it with a password, and sign it so readers can check who issued it.

**Free to use**, with or without credit. See [LICENSE.md](LICENSE.md).

Site: https://getcombcode.github.io/

## Try it

- Make and scan codes: https://getcombcode.github.io/use.html
- Comb Code Secure (password lock and signing): https://getcombcode.github.io/comb-secure.html
- Docs: https://getcombcode.github.io/docs.html
- Install as an app (works offline): https://getcombcode.github.io/install.html

Everything runs in the browser. No account, no analytics, no network calls while you read or make a code. A Comb Code is not a QR code, and ordinary QR readers cannot read it.

## What it does

- Encodes text or raw bytes into a hexagonal color grid, exported as PNG.
- Reads codes from a photo or a live camera, with a step-by-step debug view.
- Comb Code Secure adds AES-256 password locking and signed codes with a verified-issuer list.
- Error correction uses Reed-Solomon blocks plus CRC checks, so a wrong payload is rejected instead of shown.

## Measured results

On a synthetic image set of 772 test images, Comb Code read 728, ZXing 633 and jsQR 491. Comb Code produced 0 wrong reads. These are synthetic tests, not real-camera guarantees.

Raw capacity is 4,561 bytes for Comb Code and 2,953 bytes for a QR code. These are different measures and not a like-for-like comparison. Details and limits are on the [progress page](https://getcombcode.github.io/progress.html).

## Use it from code

Ports of the encoder and reader live in [`ports/`](ports/): C, C++, C#, Go, Java, Kotlin, PHP, Python, Ruby, Rust, Swift and TypeScript. Each folder has its own README with build and usage steps.

To run the site locally, open `index.html`, or download `comb.html` and open it. The camera needs HTTPS or localhost; photo upload works anywhere.

## Add a verified issuer

Listing is free. Open an issue with the [issuer request](.github/ISSUE_TEMPLATE/issuer-request.md) form.

## More

- [Build notes and version history](docs/build-notes.md)
- [Test report](test-report.json)

Comb Code, Copyright (c) 2026 Avi Shor. No warranty.
