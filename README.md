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

# Installation

## Build Dependencies

- cargo
- amane

## Building

Clone the repo, build the shell and launch it:
```
git clone https://github.com/imACanOfDrPepper/inaba ~/.config/amane # Clone
amane compile # Build
amane run # Launch
```

`amane run` only starts the compiled shell, so run `amane compile` again after pulling changes. While editing the config, `amane dev` rebuilds and restarts it on every save.

Add it to your compositor's config to launch it on startup:

```
hl.on("hyprland.start", function() hl.exec_cmd("amane run") end)
```

# Extra stuff

## IPC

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

## Namespace

Inaba uses a namespace called `inaba-desktop-widget` for its desktop widgets, so you can apply blur to them like so:

```
hl.layer_rule({ match = { namespace = "inaba-desktop-widget" }, blur = true })
```

## Lock screen wallpaper

Currently, the lock screen checks the exact path `/home/drpepper/Pictures/Wallpapers/lagtrain.png` to find a wallpaper. I know this is not a good idea, please open an issue if you have a better one :)

# Notes

This is my shell that I daily-drive. Expect random features that are there because I wanted them and occasional breakage.

This is also my first shell, so it's not amazing, but hey I made it :)
