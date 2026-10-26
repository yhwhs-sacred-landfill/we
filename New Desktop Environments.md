
## Goal

To get out of the headspace you've been in since life collapse, give yourself a change of the work environment you spend your time in every day.

It's time for some new desktop environments.

## Todo

Merge this with the existing cinnamon setup.

```
## Complete KDE Plasma 6 desktop
services.desktopManager.plasma6.enable =
  true;

## Login screen: Plasma / Hyprland / Cinnamon
services.displayManager.sddm = {
  enable = true;
  wayland.enable = true;
};

## Hyprland with systemd
programs.hyprland = {
  enable = true;
  withUWSM = true;
  xwayland.enable = true;
};

## Screen lock with auth
programs.hyprlock.enable = true;

environment.systemPackages =
  with pkgs; [

    ## Text editor
    kdePackages.kate

    ## Archives
    kdePackages.ark

    ## PDFs
    kdePackages.okular

    ## Images
    kdePackages.gwenview

    ## Disk usage
    kdePackages.filelight

    ## Terminal
    ghostty

    ## Panel / status bar
    waybar

    ## Application launcher
    fuzzel

    ## Notifications
    mako

    ## Wallpaper
    hyprpaper

    ## Idle / locking daemon
    hypridle

    ## Admin-password prompts
    hyprpolkitagent

    ## Clipboard command-line
    wl-clipboard

    ## Screenshots
    grim

    ## Screenshot region select
    slurp

    ## Brightness control
    brightnessctl

    ## Audio controls
    pavucontrol

    ## Network connections
    networkmanagerapplet
  ];
```