# termux-dotfiles

my Termux setup, built around zsh, tmux, and neovim. the repo contains the shell config, editor settings, terminal appearance, and a few scripts I use from the command line.

## preview

![main terminal](Screenshot_2026-04-25-20-50-34-473-edit_com.termux.jpg)
![file manager](Screenshot_2026-04-25-13-18-07-766-edit_com.termux.jpg)
![tmux and music status](Screenshot_2026-05-01-00-20-43-504-edit_com.termux.jpg)

## what's included

| component | setup |
|---|---|
| shell | zsh with Oh My Zsh and Powerlevel10k |
| zsh plugins | autosuggestions, syntax highlighting, and fzf-tab |
| history and navigation | Atuin, fzf, and zoxide |
| editor | Neovim with a Lua config managed by lazy.nvim |
| multiplexer | tmux with Oh My Tmux and a Tokyo Night theme |
| file managers | Yazi and ranger |
| system info | Fastfetch with a custom logo |
| media | mpv, PulseAudio, and a small Python music player |
| Termux | custom colors and extra key settings |

## features

- command suggestions and interactive completion in zsh.
- searchable shell history with Atuin (`Ctrl-r`).
- a Neovim setup with LSP, completion, Treesitter, Telescope, and a startup dashboard.
- a tmux status bar with battery, CPU, memory, temperature, hostname, and user info.
- a second tmux status row for the current track, with a progress bar and playback timer.
- cached system metrics so the tmux status bar doesn't have to query Termux APIs on every refresh.
- `setname` to change the displayed name in the shell, Fastfetch, and tmux.
- `y` to open Yazi and change the shell directory to the last location when it exits.
- a custom `cls` command that clears the terminal and shows a greeting with Fastfetch.

## installation

this setup is intended for Termux on Android.

clone the repository to `~/termux-dotfiles`. the shell config uses that path when setting up its environment:

~~~bash
pkg install git
git clone https://github.com/deitzu/termux-dotfiles.git ~/termux-dotfiles
cd ~/termux-dotfiles
bash install.sh
~~~

the installer updates Termux packages, installs the tools used by this setup, downloads Oh My Zsh and its plugins, and applies the repository configs. it also changes the login shell to zsh.

> **before installing:** back up your existing configs. the installer removes and replaces several targets, including `~/.zshrc`, `~/.tmux.conf`, `~/.tmux.conf.local`, `~/.config/nvim`, `~/.config/mpv`, Fastfetch configs, and Termux properties. it does not merge them with your current setup.

restart Termux after installation, or start zsh manually:

~~~bash
zsh
~~~

a Nerd Font is recommended for the icons used in the prompt, Fastfetch, Neovim, and tmux. set it in Termux's font settings.

## commands and aliases

some aliases are only defined when their corresponding command is installed.

| command | description |
|---|---|
| `ls` | uses `eza`. |
| `ll` | detailed `eza` listing, including hidden files. |
| `la` | lists all files with `eza`. |
| `lt` | directory tree using `eza`. |
| `cat` | uses `bat` or `batcat` when available. |
| `fm` | opens ranger. |
| `y` | opens Yazi and changes to its last visited directory on exit. |
| `ff` | runs Fastfetch. |
| `mux` | runs tmux. |
| `matrix` | runs cmatrix. |
| `weather` | gets a short forecast from wttr.in using curl. |
| `findf` | runs fzf. |
| `fdown` | runs fzf with a file preview for paths piped into it. |
| `setname <name>` | changes the displayed username. |
| `zrc` | reloads `~/.zshrc`. |
| `ezrc` | opens `~/.zshrc` in nano. |
| `cls`, `clear` | clears the screen and shows the greeting and Fastfetch. |
| `m`, `p` | starts the music player. |

## music player

`bin/music.py` is a small command-line player that controls mpv through its IPC socket. it uses Python's standard library; playback and search are handled by external commands.

- mpv handles playback.
- PulseAudio is started when available; the mpv profile is configured to use PulseAudio.
- socat is used for mpv IPC commands and playback status.
- ffprobe (from ffmpeg) is used to read a track title from local files.
- yt-dlp is needed for YouTube URLs and search. it is not installed by `install.sh`.

PulseAudio is started when available, and the mpv profile is configured to use it. the player stores its state under `~/.cache`:

| path | purpose |
|---|---|
| `mpv_socket` | mpv IPC socket. |
| `music_current` | current track title, used by the tmux status bar. |
| `music_history` | playback history. |

### usage

~~~bash
# play a local file or URL
m ~/Music/song.mp3
m https://youtu.be/...

# search and play the first result
m never gonna give you up

# search and choose a result
m search <query>

# playback history
m history
m replay
m replay 3

# playback controls
m pause
m stop
m info
m watch

# seek
m seek 30
m seek -10
m forward
m forward 30
m backward
m backward 20
~~~

`m <query>` searches and plays the first result. `m search` lets you choose a result with fzf when available, or a numbered list otherwise.

shortcuts:

| command | equivalent |
|---|---|
| `p` | `m` |
| `mpause` | `m pause` |
| `mstop` | `m stop` |
| `minfo` | `m info` |

for YouTube playback and search, install `yt-dlp` separately. the installer already installs mpv, Python, socat, ffmpeg, and PulseAudio.

## repository layout

| path | contents |
|---|---|
| `zsh/.zshrc` | shell setup, plugins, aliases, and functions. |
| `tmux/.tmux.conf.local` | Oh My Tmux overrides, theme, status bar, and helper scripts. |
| `config/nvim/` | Neovim configuration and plugin definitions. |
| `config/fastfetch/` | Fastfetch config and custom logo. |
| `config/mpv/` | mpv music profile and IPC socket settings. |
| `termux/` | Termux colors and key settings. |
| `bin/music.py` | Python music player. |

## development workflow

there are two ways to work on the configs.

### install copies

~~~bash
bash install.sh
~~~

the installer copies configs into their usual locations. changes made to the repository won't affect the installed files until you run it again.

### symlink for development

~~~bash
bash symlink.sh
~~~

this asks which configs to link. changes to a linked file are reflected in the repository immediately. the script removes the existing target before creating each symlink, so back up anything you want to keep.

don't symlink configs that contain tokens, private keys, or other local secrets.

### sync local changes back

~~~bash
bash sync.sh
~~~

this asks which local configs to copy back into the repository. review the result before committing:

~~~bash
git status
git diff
~~~

the sync script does not check every file for secrets. review your changes before pushing them.

## troubleshooting

run the debug installer to print Termux and device information before running the installer again:

~~~bash
bash debug-install.sh
~~~

for shell startup issues, you can also start zsh manually and check the output:

~~~bash
zsh
~~~

## notes

- the repository is configured for Termux paths and package management. `install.sh` is not a general Linux installer.
- the music player accepts a folder path, but currently selects one matching audio file from that folder rather than creating a playlist.
- YouTube search and playback need `yt-dlp`, which is not installed by the main installer.
- `~/.user_name` stores the custom display name locally and is not part of the repository.
