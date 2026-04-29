# pi-head

A small [Pi](https://pi.dev) package that adds `/head`: a keyboard-scrollable viewer for the latest assistant response, opened from the first line.

This is useful when an assistant response is long and you want to jump back to its beginning without using tmux history mode.

## Install

From GitHub:

```bash
pi install git:github.com/<user>/pi-head
```

Or with an HTTPS URL:

```bash
pi install https://github.com/<user>/pi-head
```

After installing, reload Pi:

```text
/reload
```

## Usage

Inside Pi:

```text
/head
```

The viewer opens on the latest assistant text response, starting at line 1.

### Keys

| Key | Action |
| --- | --- |
| `j`, `↓` | Scroll down one line |
| `k`, `↑` | Scroll up one line |
| `space`, `f`, `PageDown` | Page down |
| `b`, `PageUp` | Page up |
| `g` | Jump to top |
| `G` | Jump to bottom |
| `q`, `Esc` | Close |

## Package layout

```text
pi-head/
  package.json
  extensions/
    head.ts
```

The `package.json` contains a Pi manifest:

```json
{
  "pi": {
    "extensions": ["./extensions"]
  }
}
```

## Development

Install from a local checkout while testing:

```bash
pi install /absolute/path/to/pi-head
```

Or load for a single run:

```bash
pi -e /absolute/path/to/pi-head
```

## License

MIT
