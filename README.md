<div align="center">

# Cheip Servo

[Servo](https://servo.org) as the page engine of the browser in [Cheip OS](https://github.com/cheipstudio-cmyk/cheip-os), on a phone from 2016.

<table><tr>
<td><img src="docs/start.jpg" width="220" alt="The start page: a search field and the sites opened most"></td>
<td><img src="docs/wikipedia.jpg" width="220" alt="An article on Wikipedia, with the bar of the browser below it"></td>
<td><img src="docs/cheip-os.jpg" width="220" alt="The site of Cheip OS"></td>
</tr></table>

</div>

The browser of Cheip OS is drawn by the shell, in Rust and Slint: the bar, the tabs, the menu. The page itself comes from a program of its own that the shell talks to over a socket. In Cheip OS that is Cheip Web, with WebKit. This is another one, with Servo, and it is a single process.

It is not a fork of Servo. It is a small program ([`src/`](src)) on top of a release of Servo ([0.9.0](https://github.com/servo/servo/releases/tag/v0.9.0)), with the changes in [`patches/`](patches).

**It is a beta.** It runs on a Redmi 4A (Snapdragon 425, Adreno 308, 2 GB). WebKit stays the engine that opens by default, and shows more of the web.

## Servo or WebKit

A page loaded on one of GitHub's ARM machines, without a GPU. Memory is what the engine has for itself, CPU is all the time that it worked, up to eight seconds after the page was there.

| Page | Servo | WebKit |
|---|---|---|
| Nothing open | 62 MB | 68 MB |
| [An article on Wikipedia](https://id.m.wikipedia.org/wiki/Indonesia) | 232 MB, 5.5 s | 211 MB, 5.2 s |
| [BBC News Indonesia](https://www.bbc.com/indonesia) | 253 MB, 4.2 s | 228 MB, 3.9 s |
| [detik.com](https://www.detik.com/) | 314 MB, 8.8 s | 218 MB, 14.6 s |
| [github.com](https://github.com/) | 348 MB, 6.4 s | 668 MB, 8.6 s |

A page that never stops moving gets a third of one core at most, until you touch it.

## Install

The shell has to know that there is a second engine. Cheip OS does not have that yet: it is [a patch](https://github.com/Ydnerr/pmos-build/tree/servo/patches/shell) that is being tried out.

1. Open the newest green run of [Build](https://github.com/Ydnerr/cheip-servo/actions/workflows/build.yml), signed in to GitHub, and download `cheip-servo-apk`.

2. Unpack it on the phone:

   ```sh
   unzip cheip-servo-apk.zip
   ```

3. Install it. The key it is signed with is made for that one build, so apk has to be told to take it:

   ```sh
   sudo apk add --allow-untrusted ./cheip-servo-*.apk
   ```

4. In the browser: ⋮, Settings, Page engine, Servo.

The same setting goes back to WebKit, and this takes Servo off the phone:

```sh
sudo apk del cheip-servo
```

Is it slow, or does it eat memory? Open the page, run this over SSH and scroll when it says so. It only reads, and does not write down what you had open:

```sh
wget -qO- https://raw.githubusercontent.com/Ydnerr/cheip-servo/main/tools/servo-hp.sh | sudo sh
```

## Build

Fork this, open Actions and run Build. It needs no computer of your own: SpiderMonkey, Servo, the tests and the package are all made on GitHub, which costs nothing for a public repository. The first time takes half an hour. After that it goes on from there: a change in `src/` takes a few minutes.

| | |
|---|---|
| [`src/`](src) | The program: the window, the line to the shell, tabs, downloads, fingers |
| [`patches/`](patches), [`patches-stylo/`](patches-stylo) | What is changed in Servo, and in Stylo, its style engine |
| [`mozjs/`](mozjs) | Builds SpiderMonkey for Alpine, which Servo has no ready one for |
| [`alpine/`](alpine) | The package |
| [`tools/`](tools) | The build, and the test with a make-believe shell |

To change something in Servo, take its source with the patches in it:

```sh
git clone --depth 1 --branch v0.9.0 https://github.com/servo/servo.git
```

```sh
cd servo && git am ../patches/*.patch
```

Commit what you change, then write the patches again:

```sh
git format-patch -N --zero-commit --no-signature -o ../patches v0.9.0
```

## The patches

Why each one is there is written at the top of it.

| | | From |
|---|---|---|
| 0001 | Pictures load when they come into view | Servo [#50809](https://github.com/servo/servo/pull/50809) |
| 0002 | Scrolling begins as in Chromium | Servo [#50557](https://github.com/servo/servo/pull/50557) |
| 0003 | Fonts are not copied on the way to the renderer | Servo [#50452](https://github.com/servo/servo/pull/50452) |
| 0004 | The name of a chosen file shows | Servo [#50912](https://github.com/servo/servo/pull/50912) |
| 0005, 0006 | Cookies that were refused, or ended the browser | Servo [#49279](https://github.com/servo/servo/pull/49279), [#50855](https://github.com/servo/servo/pull/50855) |
| 0007 | Typing in fields | Servo [#50292](https://github.com/servo/servo/pull/50292) |
| 0008 | The numbers of lists | Servo [#48194](https://github.com/servo/servo/pull/48194), open |
| 0009 | Icons made with `mask-image` | here |
| 0010 | Dark pages have a dark canvas | here |
| 0011 | A list closes when you tap beside it | here |
| 0012 | The colors of an SVG in the page come from the page | Servo [#50891](https://github.com/servo/servo/pull/50891), open |
| 0013 | Large pictures do not widen the page | Servo [#50964](https://github.com/servo/servo/pull/50964), open |
| 0014 | Nor do those with a width in percent | here |
| 0015 | Text on Adreno 3xx: Mesa's driver loses it when it is drawn in batches | here |
| 0016 | Why a page did not open | here |
| 0017 | A site without its scripts | here |
| 0018 | What is drawn is kept while a page scrolls | here |
| 0019 | The keyboard opens for the text field of a chat | here |
| 0020, 0021 | Video costs nothing until you play it | here |
| 0022, 0027 | More of an SVG has its colors: `var()`, gradients, groups | here |
| 0023 | Container queries: `@container`, `cqw` | here |
| 0024 | A video plays without laying out the page again | here |
| 0025 | One frame at a time: a slow phone does not run behind | here |
| 0026 | A page that is never done leaves time for the rest | here |
| Stylo 0001 | Pages that know nothing of dark mode stay light | here |
| Stylo 0002 | Reads `@container` | here |

## What does not work

- Videos do not start by themselves, and nothing of them is loaded before you tap: where a page has one without a button, there is an empty spot.
- Media Source Extensions. YouTube falls back to a plain 360p file, streaming sites have nothing to play.
- `:has()`, subgrid, `backdrop-filter`, `text-overflow: ellipsis`, `line-clamp` and `background-clip: text`.
- An SVG in the page is a picture that stands still.
- Downloads that a script makes or a form asks for, color pickers, passwords asked for by the server.
- There is no cache on the disk, so a page is downloaded again after the browser was closed.

## License

[MPL-2.0](LICENSE), like Servo. The lists of ad networks in [`src/lite.rs`](src/lite.rs) are Cheip Web's, under [GPL-3.0-or-later](LICENSE-GPL-3.0), and so is the program that is built with them.

Not an official part of Servo or of Cheip OS.

This was made with the help of an AI, Claude. [Servo takes no contributions of that kind](https://book.servo.org/contributing.html), so please do not send the patches marked "here" there.
