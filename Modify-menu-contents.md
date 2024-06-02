This is a quick step by step for how to modify existing pages for your needs.

## Adding own gnome setting
Navigate to `scripts/` folder and open `gnome_settings.sh` with the editor of your chocie. Inside the file you find bash functions and menu options like:
```bash
#!/bin/bash

# Individual functions for each setting
setup_recursive_search(){
    log_action "Turn on recursive search"
    gsettings set org.gnome.nautilus.preferences recursive-search 'always'
}

setup_clock_24h(){
}

apply_selected_gnome_settings() {
}

# Function to display the Gnome settings submenu
gnome_settings() {
}
```

If you want to add your own setting to the list, first create new function with a descriptive name and simply paste your gnome setting

```bash
enable_win_click_resize(){
    gsettings set org.gnome.desktop.wm.preferences resize-with-right-button true
}
```
it is also good idea to add logging for better debugging. Main script file `init_system.sh` has function called `log_action()` which stores info in a `setup_log.txt` file. So lets add it:
```bash
enable_win_click_resize(){
    log_action "Enabling resize windows with right button click"
    gsettings set org.gnome.desktop.wm.preferences resize-with-right-button true
}
```
next, we have to add an entry to the menu itself, edit `apply_selected_gnome_settings()` function to add descriptive information about this menu entry. 
Multi-choice entries are in a format `<index> "title" STATE`.
In our case I will add "Enable win+click window resize", under position #6, and set `ON` as a default state: 
```bash
gnome_settings() {
    while true; do
        local selections
        selections=$(dialog --clear \
                    --ok-label "Apply selected" --cancel-label "Back" \
                    --backtitle "$BACKTITLE" \
                    --title "GNOME settings" \
                    --checklist "Select settings to apply:" \
                    20 80 10 \
                    1 "Turn on recursive search" ON \
                    2 "Change clock to 24h format" ON \
                    3 "Enable battery percentage" ON \
                    4 "Enable window buttons" ON \
                    5 "Enable fractional scaling" ON \
                    6 "Enable win+click window resize" ON \
                    3>&1 1>&2 2>&3)
```
Lastly, we need to link our new, #6 menu option with the function we just created. We do that within `apply_selected_gnome_settings()` function:

```bash
apply_selected_gnome_settings() {
    local selections=("$@")
    for selection in "${selections[@]}"; do
        case $selection in
            1) setup_recursive_search ;;
            2) setup_clock_24h ;;
            3) enable_battery_percentage ;;
            4) enable_window_buttons ;;
            5) setup_fractional_scaling ;;
            6) enable_win_click_resize ;;
            *) log_action "Invalid selection: $selection" ;;
        esac
    done
    notify "Selected Gnome settings applied!"
}
```

## Adding own software to the list
Lets assume that I want to add my own application to the list, under the 'Install Additional Software'. Lets start by opening `additional_software.sh` file.

File consists of many functions, current structure is a function per application (but its not limiting).
I will add my own function and call it 'install_wireguard()' as WireGuard is the app i would like to add to the list.

```bash
install_wireguard() {
    clear
    log_action "Installing Wireguard"
    sudo dnf install -y wireguard &>> $LOG_FILE
    log_action "Installation fo wireguard complete"
}
```

As you can see, I have also added few more lines to my function:
`clear` - will clear screen, so that we can easily see contents of my `dnf install` command later on
`log_action` is refering to a log_action() function, declared in parent script `init_system.sh`, its meant to add verbosity to log file so we can debug in case if something is not working as expected.
`sudo dnf install -y audacity &>> $LOG_FILE`, the added ` &>> $LOG_FILE` at the end will ensure that output of this command will also be added to the log file for debugging purposes.
and again, `log_action "Installation fo wireguard complete"` for debugging purposes only, so that we know that previous command was sucessfull.

Next step is to add our `install_wireguard()` function to menu, our current menu looks like this:
```bash
install_selected_packages() {
    local selections=("$@")
    for selection in "${selections[@]}"; do
        case $selection in
            1) install_1password ;;
            2) install_sublime_text ;;
            3) install_vscode ;;
            4) install_google_chrome ;;
            5) install_audacity ;;
            6) install_vorta_borg_backup ;;
            7) install_system_tools ;;
        esac
    done
    notify "Selected software installation complete!"
}
```
I am going to insert wireguard installation right before audacity, keeping it on a #5 spot and shifting everything below accordingly:

```bash
install_selected_packages() {
    local selections=("$@")
    for selection in "${selections[@]}"; do
        case $selection in
            1) install_1password ;;
            2) install_sublime_text ;;
            3) install_vscode ;;
            4) install_google_chrome ;;
            5) install_wireguard ;;
            6) install_audacity ;;
            7) install_vorta_borg_backup ;;
            8) install_system_tools ;;
        esac
    done
    notify "Selected software installation complete!"
}
```
And the last step is to add description to our menu entry #5 and shiting other descriptions. I will also set this option to be checked with `on` flag. This is after our edit:
```bash
install_additional_software() {
    while true; do
        local selections
        selections=$(dialog --clear \
                    --ok-label "install selected" --cancel-label "Back" \
                    --backtitle "$BACKTITLE" \
                    --title "Additional software installation" \
                    --checklist "Select Software to be installed" \
                    20 80 10 \
                    1 "1Password                " on \
                    2 "Sublime Text             " on \
                    3 "Visual Studio Code       " on \
                    4 "Google Chrome            " on \
                    5 "Wireguard                " on \
                    6 "Audacity                 " on \
                    7 "Vorta Borg Backup        [UI for Borg Backup system]" on \
                    8 "System Tools             [btop, nvtop, htop, tree, gparted, conda]" on \
                    3>&1 1>&2 2>&3 3>&-)
```

And that's it, now we have sucesfully added dnf installation of Wireguard to our menu!

![Main Menu Screenshot](images/wireguard.png)