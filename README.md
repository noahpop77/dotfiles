# My Configs
I really hate setting things up more than once so its time to do things properly and version control my config files


# Custom Scripts

### pretty.sh

Script I wrote to deploy 3 aesthetic windows on workspace 5 of my Hyprland Desktop
so that I can take pretty screenshots.

# INSANELY Useful Tools

### awww-daemon + matuwall
> Wallpaper daemon and wallpaper convenient switching UI

awww-daemon from the package `awww` is a wallpaper daemon kinda like hyprpaper. However unlike hyprpaper, it plays well with matuwall. `awww` stores what wallpaper it will load in `/home/sawa/.cache/awww/0.12.1/{display}`. If the cache is empty it will show a black screen. Just set a wallpaper and you should be good.

`matuwall` is a wallpaper switcher that looks at a pre determined folder and uses it as a gallery for swapping wallpapers super conveniently!

> Repo: https://github.com/naurissteins/Matuwall

### mangadex-dl
> Manda downloading tool

A tool to download a single chapter or an entire manga from Mangadex. Saves the downloaded files to your home directory by default.

The repo for this tool is at: https://github.com/mansuf/mangadex-downloader

```
~/.local/bin/mangadex-dl <URL>
```

### openrgb
> RGB PC controll

Lets me controll the RGB lighting options on all of my hardware with NO HASSLE and is a very nice rool

### whosthere
> Simple network scanning tool

Lets me see what devices are on my network really nicely and cleanly

```
Install: yay -S whosthere-bin

Usage: whosthere 
```

### mpv
> Free media player (built for the cli), good VLC replacement (https://github.com/mpv-player/mpv)

VLC on arch and some linux systems complains about codecs and has a ui scaling problem. `mpv` works out of the box

# VIM Keybinds

### CTRL + p
> Telescope

Opens telescope for fuzzy file search

### CTRL + l
> Live Grep

Opens fuzzy text searching across project

### CTRL + n
> Toggle Neotree

Toggles Neotree folder tree on the left of the screen

### gg=G
> Fix Indentation

If in normal mode you type this it will reindent everything correctly. IT IS GOD TIER

### CA
> Code Action

If you use `shift -> c -> a` so basically `CA` while hovering over a block of code that has an error it will suggesst possible fixes and depending on the LSP maybe even perform the fix

### K
> Documentation Block

While hovering over a code piece if you press `K` or `shift + k` it will offer you a documentation block or signature for the code piece.

### gd 
> Go To Definition

While hovering over a code piece gd is "go to definition"

### GF
Using `shift + g + f` you can apply formatting using none-ls (prev/historically null-ls) which is a language server wrapper almost for linters and formatters

### gc
> Great comments (Mass comment and uncomment)

This keybind basically lets you toggle comments on a block of code selected in visual mode all at once

# VIM Behavior

### Neo Tree

Due to Neotree some files in the tree will show up as an alt color (red, orange, whatever). This is because they were not pushed via git yet. It will track unpushed changes in files and show you what needs to be pushed in the tree itself which is cool

### Linters/Formatters

You will need to install the linter/formatter itself using the `:Mason` menu and then include it in the `nvim/lua/plugins/none-ls.lua` like the rest

### Appearance

All theme related things are in `bamboo.lua`
- The grey column denoting character count per line
- General color themes and schemes

### Project Structure

This is what the basic structure of the neovim configs look like. The `nvim` folder should be placed inside of the users `.config/` directory

```
 (D) ~/dotfiles
   (D) nvim             <- Main neovim config folder
   │ (D) lua            <- Place where all you lua configs go
   │ │ (D) plugins      <- Place where all your individual plugins go
   │ │ └ (F) pluginname.lua     <- Actual plugin file containing plugin config
   │ └ (F) vim-options.lua      <- Contains general nvim options
   └  (F) init.lua              <- Entry point for nvim configs

(D) = Directory
(F) = File
```

# ZIG Notepad

```zig
zig build-exe testFiles/colorBox.zig -framework OpenGL -lglfw
```
This builds the openGL based test project that opens up a colored box window on
the screen.

```zig
zig run main.zig
```

# Useful Tools

```bash
btop
```
MAD PRETTY and useful resource monitor.

# References

Typecraft made some amazing videos and this is what I followed to create my base configuration:
https://www.youtube.com/playlist?list=PLsz00TDipIffreIaUNk64KxTIkQaGguqn

### Future?

If I ever need functionality for a debugger in my environment I can follow this video:
https://youtu.be/oYzZxi3SSnM

Otherwise I think its time to freestyle from here

# Tha-tha-tha-tha. Thats All Folks

