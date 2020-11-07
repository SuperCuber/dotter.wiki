# Setup
- If you don't have a dotfile repository yet:
  - Figure out all the applications that use dotfiles that you want to keep track of, and write down where all those files are located.
  - Create a new git repo (I suggest placing it in `~/.dotfiles`)
  - Move those dotfiles to the repo. You can also change the names to make sense to you - for example a file that was at `~/.i3/config` can be renamed to simply `i3`.
  - Commit and push, you now have a dotfiles repo!
- In your dotfiles repo, create a folder `dotter_settings` and two files: `global.toml` and `local.toml`.
- Add `local.toml` to your `.gitignore` - that file contains the machine-specific configuration, so there's no point uploading it.
  - A different approach would be to have several `local.toml`s in your git repo - then select the appropriate one using the `-l` flag.
- When installing, I recommend downloading the binaries (windows and linux) into the root of your repository.\
  That way, wherever your dotfiles are, Dotter also is.
- On Linux, make sure `dotter` has execute permissions with `chmod +x dotter`, then you can run it with `./dotter`
- **To get a starter configuration after your files are in the repository, use `dotter init`**

# Configuration

Dotter operates under a concept of "packages". This comes from the idea that you don't always want all your dotfiles to be deployed - sometimes only part of the programs are installed.

In `global.toml`, packages are defined. Which packages are deployed is configured in `local.toml`.

Here's an example `global.toml`, that showcases several features:
```toml
# Helpers are user-defined functions that can be executed inside templates.
# This section is optional.
[helpers]
color_hex2rgb = "dotter_settings/helpers/color_hex2rgb.rhai"

# A package contains two sections - "files" and "variables".
# Both of those sections are optional - you can have only one if you want.

# The 'files' section is a mapping between the path of the file relative to
# the repository root and its location in the filesystem (where the program
# expects it)
# In this case, say your repository is at `~/.dotfiles`, it will map
# `~/.dotfiles/zsh/zprofile` to `~/.zprofile`,
# and `~/.dotfiles/zshrc` to `~/.zshrc`
# To clarify, folders in the repository don't have to correspond to packages.
# On Windows, '~' is expanded to 'C:\Users\<USERNAME>\'
[zsh.files]
"zsh/zprofile" = "~/.zprofile"
zshrc = "~/.zshrc"

# The 'variables' section contains constants that the templated files
# can access. This section can contain all the types that toml supports,
# and is used by the Handlebars templating engine as the rendering context.
[zsh.variables]
prompt_color = "#00FF00"

# A package for all files relating to the i3 window manager
# I would only select it if I had i3 installed,
# so for example, I wouldn't select it on my VPS since it has no screen.

# In this package, I left comments to remind myself that it uses variables
# from the "graphics" package, and that I need to configure certain
# machine-specific variables if I want to use it.

# Note that variables from a selected package are available to all others.
[i3.files]  # requires "graphics"
Xinitrc = "~/.xinitrc"
i3 = "~/.i3/config"
polybar = "~/.config/polybar/config"
# Local variables: network_interface, screen_size, terminal

# A variables-only package, maybe it contains variables that are also
# used by my terminal so I want them to exist when I select either of
# the packages, without having to repeat them.
[graphics.variables]
font_size = 14
primary_color = "#CCCCCC"
background_color = "#333333"
```

As you can see, a `global.toml` contains a description of all the dotfiles that are *possible* to install.

But you don't always want all of them. Which packages are installed as well as machine-specific tweaks are configured in `local.toml`:
```toml
# An array of the names of all packages that are selected.
# Only the files and variables that belong to packages in this list are kept.

# When writing this line, I would consult the "requires" comments left in global.toml
# to see that I don't forget any required packages.
packages = ["i3", "graphics"]

# I need to define some machine-specific variables.
[i3.variables]
network_interface = "wlan0"
screen_size = "1920x1080"
terminal = "xfce4-terminal"

# File target locations can be overridden in local.toml
# This can be for example useful for applications which read from a diferent
#  location depending on the platform.
# Disabling files is possible by setting them to the special value "".
[i3.files]
Xinitrc = "~/.my_Xinitrc"
polybar = ""

# Actually, I want the font size on this screen to be a bit bigger.
# Any variables defined in local.toml override variables in global.toml.
# Unlike files, it's impossible to delete variables.
[graphics.variables]
font_size = 18
```

For the initial configuration, you might want to have a single `always` package that contains just a `files` section, then select it in `local.toml`.
You can always break it up into smaller packages later!

## Complex target
Dotter also supports configuring targets of files using this syntax:
```toml
[zsh.files]
zshrc = { target = "~/.zshrc", type = "symbolic" }
zprofile = { target = "~/.zshrc", type = "template" }
```
Use this to override Dotter's default detection behavior, where it checks whether the file contains `{{` to see if it's a template or a symlink.

When `type = "template"`, Dotter also supports additional arguments:
```toml
[zsh.files]
zprofile = { target = "~/.zshrc", type = "template", append = "text to append", prepend = "text to prepend" }
```
This can be useful in certain cases in `local.toml`.

An alternative syntax for this is:
```toml
[zsh.files.zprofile]
target = "~/.zshrc"
type = "template"
append = """
I can use
multiline text
here!
"""
```
TOML actually sees those two as equivalent, the difference is purely cosmetic.

# Example

For an example of a repository that uses Dotter, check out [my dotfiles](https://github.com/SuperCuber/dotfiles). The folder of interest is `dotter_settings`.

If you want your repository to be mentioned here, feel free to open an issue :)