# Inaba

Inaba is a shell built in Amane.

# Demo

https://github.com/user-attachments/assets/6f5c4d70-1954-42de-815e-a1e37ffa14b7

(the Hyprland message is an Amane bug I believe)

# Included

- Bar
- App launcher
- Notification daemon
- Desktop widgets
- Lock screen with power controls
- Haha funny Activate Linux widget

This is my first shell, so it's not amazing, but hey I made it :)

# Installation

Install rustup if you haven't already:
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Install amane if you haven't already:
```
git clone https://github.com/MystiaFin/amane
cd amane
cargo install --path cli
```

If it says "unknown command", add `.cargo/bin` to your `$PATH` like so:
```
export PATH="$HOME/.cargo/bin:$PATH"
```

Clone the repo:
```
git clone https://github.com/imACanOfDrPepper/inaba ~/.config/amane
```

Build the shell and launch it:

```
amane compile
amane run
```

`amane run` only starts the compiled shell, so run `amane compile` again after pulling changes. While editing the config, `amane dev` rebuilds and restarts it on every save.

Or start it with your compositor (Hyprland here):

```
hl.on("hyprland.start", function() hl.exec_cmd("amane run") end)
```

It also uses a namespace called `inaba-desktop-widget`, so you can apply blur to widgets:

```
hl.layer_rule({ match = { namespace = "inaba-desktop-widget" }, blur = true })
```

# Dependencies

- amane
- A compositor of your choice, Hyprland for me
- JetBrains Mono Font

# IPC

Everything is driven through `amane ipc call`, so it is easy to bind:

`hl.bind(mainMod .. " + " .. "SPACE", hl.dsp.exec_cmd("amane ipc call toggle-launcher"))`

<details>
<summary>All IPC targets</summary>

```
amane ipc call toggle-launcher
amane ipc call lock-screen
amane ipc call clear-notifs
```

</details>

# Notes

This is my config that I daily-drive. Expect random features that are there because I wanted them and occasional breakage.
Also modify this to your heart's content :)
