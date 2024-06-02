Check file "/scripts/submenu_template.sh", copy it and name it as you wish. 
First, add your own command into separate functions with _unique names_

Example:
```bash
menu_option_A(){
    clear
    log_action "menu option A triggered"

    # Action for menu optionA

    # capture log using "&>> $LOG_FILE"
    # sudo dnf install -y myapp &>> $LOG_FILE

    notify  "menu option A finished"
}
```

Add your function name to menu, numbers at the beginning are important so make sure they are in order:
```bash
GNOME_SETTINGS_OPTIONS=(
    1 "Menu A selection              [ Some amazing things to happen A ]"
    2 "Menu B selection              [ Some amazing things to happen B ]"
    3 "Back to Main Menu"
)
```
Link menu option with function call:
```bash
case $CORE_CHOICE in
    1) menu_option_A ;;
    2) menu_option_B ;;
    3) break ;;
    *) log_action "Invalid option selected: $CORE_CHOICE";;
```
Finally, go to main menu, located in the main script init_system.sh, 
source your newly created submenu with name of your choice:
```bash
# Source external scripts
source ./scripts/my_new_awesome_submenu.sh
```
Add your new, custom menu to the main menu, make sure you keep ordered numbering at the beginning, in this Example I have added it under #10 and pushed rest of the menu elements to keep them in order.
```bash
# Options for the main menu
MAIN_OPTIONS=(
    1 "Core System                  [ Nvidia, CUDA drivers            ]"
    2 "Install GFX Software         [ Gimp, Blender etc               ]"
    3 "Install Additional Software  [ VS Code, Sublime, Chrome etc.   ]"
    4 "Gnome settings               [ window buttons, dpi etc.        ]"
    5 "Gnome Extensions             [ Install Gnome Extensions        ]"
    6 "Misc settings                [ MPlay desktop                   ]"
    7 "Custom DNF Packages          [ from `dnf-packages.txt`           ]"
    8 "Custom Flatpack packages     [ from `flatpak-packages.txt`       ]"
    9 "Personal setups              [ Specific for my configuration   ]"
    10 "My Awesome new subpage      [ This is my new subpage!!        ]"
    11 "Utilities                   [ Check log file, browse mc       ]"
    12 "Quit"
)
```
Finally, link your submenu function to the menu, making sure that the name of the function is matching to the name in step one (in our case "menu_option_A", as well menu number is matching with menu description from the previous step (in out case #10)
```bash
        case $CHOICE in
            1) core_system_menu ;;
            2) install_gfx_software;;
            3) install_additional_software ;;
            4) gnome_settings ;;
            5) gnome_extensions_menu ;;
            6) misc_settings ;;
            7) custom_dnf_packages ;;
            8) custom_flatpack_packages ;;
            9) personal_setups ;;
            10) menu_option_A;;
            11) utilitiy_tools ;;
            12) log_action "User chose to quit the script."; exit 0 ;;
            *) log_action "Invalid option selected: $CHOICE";;
```

That's it! Now you have sucesfully linked your own sub-menu to the main menu.