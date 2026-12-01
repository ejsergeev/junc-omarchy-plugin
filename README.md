# JUNC for the Omarchy bar

An [Omarchy](https://omarchy.org) shell plugin for
[JUNC](https://github.com/ejsergeev/junc), the declarative audio router for
PipeWire. It puts JUNC in the bar:

- the JUNC mark with the number of Junctions that are on;
- a small red dot while an app's audio is being captured;
- a popup (left click) with a switch for every Junction and Cable, which
  of them is the default input or output, and Open JUNC;
- right click opens the JUNC window.

The plugin only talks to the `junc` command: it follows
`junc --json watch` and runs `junc enable` / `junc disable`. It works with
the daemon and CLI alone; Open JUNC needs the desktop app (`junc-gui`).

![The popup: JUNC, 2 on, Capturing: Spotify, Soundux, Firefox, a switch for Virtual Mic for Zoom (Default input) and for the Firefox → OBS Cable, and Open JUNC](design.png)

## Install

You need JUNC itself first (`junc`, and `junc-gui` for the window).

```sh
omarchy plugin add https://github.com/ejsergeev/junc-omarchy-plugin.git --enable
```

Update it with `omarchy plugin update io.github.ejsergeev.junc`, remove it
with `omarchy plugin remove io.github.ejsergeev.junc`.

## Languages

The bar speaks Omarchy's language. Catalogs are in `i18n/`, one JSON file
per Omarchy language code, keyed like `en.json`; plural strings carry CLDR
categories (`one`, `few`, `other`…). Catalogs other than English, German
and Japanese are machine-drafted; corrections are welcome.

## Development

```sh
node --test tests/          # the manifest rules, the catalogs, the model
omarchy plugin validate .   # on an Omarchy machine
```

The logic lives in `lib/Model.js` so it can be tested in Node; the QML only
shows it. Everything that comes from JUNC's config or from PipeWire is shown
as plain text.

## License

GPL-3.0-or-later, like JUNC.
