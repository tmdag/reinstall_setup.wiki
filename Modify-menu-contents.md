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

setup_fractional_scaling(){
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