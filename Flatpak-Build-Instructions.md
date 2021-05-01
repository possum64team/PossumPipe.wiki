# Pre-Req

Run the following commands to install the build environment

### Debian/Ubuntu

`sudo apt install flatpak-builder`

### Arch/Manjaro

`sudo pacman -S flatpak-builder`

### Other

Ask google

## Next
Once Flatpak Builder is installed;

`flatpak install flathub org.kde.Platform//5.15`

`flatpak install flathub org.kde.Sdk//5.15`


# Build Commands
First Run: 

`flatpak-builder --repo=repo build-dir com.possum64.PossumPipe.yaml --force-clean`

Then Run: 

`flatpak build-bundle repo possumpipe.flatpak com.possum64.possumpipe`