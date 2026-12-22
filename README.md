# port-star

Windows tray app that lets you:
- see every listening TCP port with its process name and app icon, grouped by process
- kill a process from its row, or filter by name or `:port` and **Kill matching** the lot
- kill a dev server for real: it walks up through recognised launchers (`npm`, `pnpm`, `yarn`, `bun`, `node`, `nodemon`, `tsx`, `deno`, `python`, `uvicorn`, `gunicorn`, `cargo`, `dotnet`, `java`) and kills the top one, stopping at the first process it does not recognise
- spot what needs elevation by its shield, then **Relaunch as admin** in one UAC prompt
- **Pop out** the popover into a resizable window with its own taskbar entry
- launch at startup, start elevated through Task Scheduler, stay always on top

Windows 10 or later. Reads TCP sockets in `LISTEN` state bound to `0.0.0.0`, `127.0.0.1`, `::` or `::1`, so no UDP, no outbound connections, no remote hosts.

![The port-star popover: ports grouped by process, port numbers in green, kill button on the hovered row](screenshot.png)

## Build

[Node.js](https://nodejs.org/) 18+, [pnpm](https://pnpm.io/) 8+ and [Rust](https://www.rust-lang.org/tools/install) stable.

```sh
pnpm install
pnpm tauri dev     # first Rust build runs a few minutes, rebuilds ~10s
pnpm tauri build   # msi + nsis land in src-tauri/target/release/bundle/
```

Built with [Tauri 2](https://v2.tauri.app/), [Svelte 5](https://svelte.dev/) and TypeScript. Sockets from [netstat2](https://crates.io/crates/netstat2), process data from [sysinfo](https://crates.io/crates/sysinfo).
