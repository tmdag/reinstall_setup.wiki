This guide will take you through the process of installing the script and setting it up for your own, custom needs

## Installation
Navigate to the folder where you want to download this script

```bash
cd ~/Downloads
git clone git@github.com:tmdag/reinstall_setup.git
```

## Running
Its just enough to run `./init_system.sh` but if the files got downloaded with the wrong permissions, you may need to run `chmod +x init_system.sh` first
```bash
cd ~/Downloads/reinstall_setup
./init_system.sh
```

## Creating your own submenu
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
