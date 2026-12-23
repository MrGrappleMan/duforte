# DuForte

[![AI Disclosure: ai-assisted](https://img.shields.io/badge/AI_Disclosure-ai--assisted-6B7280?style=flat-square&labelColor=20232a)](https://github.com/dcondrey/ai-disclosure-badges/blob/main/docs/ai-assisted.md)

A TF2 config for improving performance, responsiveness and stability

## ⚙️ Install

Backup and move away conflicting configs, huds or other mod files

1. [Download](https://github.com/MrGrappleMan/duforte/archive/refs/heads/main.zip) and extract the file
2. Put the "tf" folder in the repo alongside the "tf" game folder and merge

Linux path

```txt
~/.local/share/Steam/steamapps/common/Team Fortress 2/
```

## Launch options

```sh
%command% -novid -nostartupsound -nohltv -particles 1 -precachefontchars -noipx -softparticlesdefaultoff -full -noquicktime +mat_queue_mode 2 -nojoy -nosteamcontroller -vulkan +fps_max 60
```

### Unwanted launch options

`-high` is for short lived bursty tasks, windows only, causes lag
`-threads X` Valve does not recommened using it, and the engine has no concept \
of it.

## Considerations

1. Set +fps_max to screen refresh rate. Reduces heat and more stable frame rate.
2. Remove `-nojoy -nosteamcontroller` for Steam Remote Play or controllers as \
  removal by default on PC reduces input lag
3. Remove `-vulkan` if legacy incompatibility issues occur
4. Do not force any compatibility layer. VAC breaks, and native is well supported.
5. Avoid nested wayland compositors for reducing input lag
  remains

``` sh
  scb -f -F fsr -w 1920 -h 1080 -W 1920 -H 1080 --force-grab-cursor --
```

## Assets, resources and credits

[mastercomfig - MIT](https://comfig.app/)
[Flat Textures, revised - MIT](https://gamebanana.com/mods/749068/)

Valve, Team Fortress 2, and Source branding remain Valve's trademarks.
This project isn't affiliated with or endorsed by Valve.

## Suggested mods

[No Bodygroups](https://gamebanana.com/mods/634558)
