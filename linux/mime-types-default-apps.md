# Set default applications

Default applications are usually managed per MIME type with `xdg-mime` from the `xdg-utils` package.

```fish
sudo pacman -S --needed xdg-utils
```

Find the `.desktop` file of the application you want:

```fish
ls /usr/share/applications ~/.local/share/applications
```

Then set it and verify, for example for Zathura and PDFs:

```fish
xdg-mime default org.pwmt.zathura.desktop application/pdf
xdg-mime query default application/pdf
```

To find a file’s MIME type:

```fish
xdg-mime query filetype document.pdf
```

To set many types at once, such as all images to imv (use whichever viewer you have installed):

```fish
for type in image/png image/jpeg image/gif image/webp
    xdg-mime default imv.desktop $type
end
```

The default web browser has its own command:

```fish
xdg-settings set default-web-browser firefox.desktop
```

Your choices are saved in `~/.config/mimeapps.list`, which you can also edit directly:

```ini
[Default Applications]
application/pdf=org.pwmt.zathura.desktop
text/plain=nvim.desktop
image/png=imv.desktop
```

`nvim.desktop` needs a terminal, and some launchers don’t handle that well. If text files don’t open, check how your desktop environment or window manager launches terminal applications.
