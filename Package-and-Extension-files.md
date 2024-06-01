This is the guide for setting up and managing Package and Extension files
reinstall_setup tool has an ability to automatically fill out contents of package and extension files based on the current system setup.

## DNF package list
You can automatically fill out the contents of dnf-packages.txt file base on your system current user-installed packages. You can simply do that by navigating to 'Custom DNF packages' menu and selecting "Update DNF package list"
![dnf package list screenshot](images/dnf_packages_menu.png)

Generated file is in a format `@repo_name package_name`. This way we can verify exstance of the repo before trying to install the package. 
```bash
@rpmfusion-nonfree-steam steam
@sublime-text sublime-text
@updates darktable
@updates gimp
```
You can manually edit package to the list with any text editor of your choice, You can also use built in menu option 'Edit dnf list file', but you need to follow the format mentioned above. You can manually check information about the package by using `dnf repoquery --qf "@%{repoid} %{name}" <package_name>`

```bash
$ dnf repoquery --qf "@%{repoid} %{name}" htop
@fedora htop
```

## Flatpak package list
You can automatically fill out the contents of flatpak-packages.txt file base on your system current installed packages. You can simply do that by navigating to 'Custom Flatpak packages' menu and selecting "Update Flatpak package list"
![flatpak package list screenshot](images/flatpak_packages_menu.png)

You can also manually edit contents of the flatpak-packages.txt with text editor of your choice as well.
Generated file is in a typical flatpak unique identifier format `org.example.app`.
To check identifier of flatpak package, you can also use [Flathub.org](https://flathub.org)
Simply seach for package in question and check provided link:

Example:
Spotiy app: `https://flathub.org/apps/com.spotify.Client` would be `com.spotify.Client`

## Gnome extension package list
Navigate to 'Gnome extensions' section
![gnome extensions screenshot](images/gnome_extensions_menu.png)

