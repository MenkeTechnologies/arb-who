```
██╗    ██╗██╗  ██╗ ██████╗ 
██║    ██║██║  ██║██╔═══██╗
██║ █╗ ██║███████║██║   ██║
██║███╗██║██╔══██║██║   ██║
╚███╔███╔╝██║  ██║╚██████╔╝
 ╚══╝╚══╝ ╚═╝  ╚═╝ ╚═════╝
```

[![arb](https://img.shields.io/badge/arb-package-05d9e8?style=flat-square)](https://github.com/MenkeTechnologies/arb)
![type](https://img.shields.io/badge/self--sourcing-dashboard-9b5de5?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-ff2a6d?style=flat-square)

### `WHO IS ON THIS BOX, AT WHICH TTY, SINCE WHEN`

> *"Every session on the machine, laid out in a live table that refreshes itself."*

`who` is a self-sourcing `arb` dashboard that monitors the logged-in users on the host — each one's name, controlling tty, and login time — rendered as a live table. It is **self-sourcing**: it runs the `who` command on its own 10-second timer, so nothing needs to be piped into it. It is an `arb` package — a dashboard for [`arb`](https://github.com/MenkeTechnologies/arb), the pipeline-to-TUI language on the fusevm bytecode VM.

### [`arb`](https://github.com/MenkeTechnologies/arb) &middot; [`arb-registry`](https://github.com/MenkeTechnologies/arb-registry)

---

## Table of Contents

- [\[0x00\] Overview](#0x00-overview)
- [\[0x01\] Install](#0x01-install)
- [\[0x02\] Usage](#0x02-usage)
- [\[0x03\] The Spec](#0x03-the-spec)
- [\[0x04\] How It Works](#0x04-how-it-works)
- [\[0xFF\] License](#0xff-license)

## [0x00] OVERVIEW

`who` gives you a continuously-updating view of who is logged into the machine and where. It wraps the system `who` command in an `arb` dashboard so its output is parsed into a table and re-drawn on a timer, instead of being a one-shot snapshot you re-run by hand.

## [0x01] INSTALL

```sh
arb install who
arb search who
```

## [0x02] USAGE

```sh
arb who              # run the dashboard (self-sourcing, refreshes itself)
arb who --serve      # serve it as a live browser dashboard
arb who --html > who.html   # render a static HTML snapshot
```

## [0x03] THE SPEC

```arb
# who — Logged-in users, their tty, and login time, self-sourced from `who`.
! who every 10s
table .who
source .who { in }
grid .who -row 0 -col 0
```

- `! who every 10s` — the self-source: it runs the `who` command every 10 seconds and feeds that command's stdout into the `.who` stream, so the dashboard supplies its own data.
- `table .who` — declares a `table` widget bound to the `.who` stream, rendering each row of `who` output as a table row.
- `source .who { in }` — the query pipeline for the stream; `in` takes the incoming stdout lines and passes them into the stream that the table consumes.
- `grid .who -row 0 -col 0` — places the `.who` table in the dashboard grid at row 0, column 0.

## [0x04] HOW IT WORKS

The `!` self-source fires the `who` command on its 10-second timer and pipes its stdout into the `.who` stream. The `source .who { in }` pipeline shapes that stdout, and the `table` widget renders the result, placed by `grid` at row 0, column 0. `arb` lowers the pipeline's compute to the fusevm bytecode VM with Cranelift JIT, so parsing and refresh stay cheap on every tick.

## [0xFF] LICENSE

MIT.
