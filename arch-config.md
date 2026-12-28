# Arch Config
## Manual installation steps
#### - Disk partitioning, formatting and mounting:
- Check targeted drive name:
  ```
  lsblk
  ```
- Partition a disk into 1GB for `/boot/efi` (EFI System) and leave the rest of the storage to `/` (Linux filesystem) using cfdisk (Select GPT first)
  ```
  cfdisk /dev/(disk)
  ```
- Format created partitions into `FAT32` for EFI and `ext4` for the rest file system
  ```
  mkfs.fat -F 32 /dev/disk1
  mkfs.ext4 /dev/disk2
  ```
- Mount filesystems (the root partition first then EFI)
  ```
  mount /dev/disk2 /mnt
  mount --mkdir /dev/disk1 /mnt/boot
  ```
#### - Install base system
- Install core packages into `/mnt`
  ```
  pacstrap -K /mnt base linux linux-firmware intel-ucode networkmanager grub efibootmgr sudo nano
  ```
- Generate `fstab` to instruct Linux where to boot
  ```
  genfstab -U /mnt >> /mnt/etc/fstab
  ```
#### - System configuration
- Switch to newly created system using `chroot`
  ```
  arch-chroot /mnt
  ```
- Sync clock
  ```
  ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
  hwclock --systohc
  ```
- Set a hostname
  ```
  echo "arch" > /etc/hostname
  ```
- Set root password and create user
  - Root password
    ```
    passwd
    ```
  - Create a user and it to the wheel
    ```
    useradd -m -G wheel aehaze
    passwd aehaze
    ```
  - Enable `sudo` for the `wheel` group (remove `#` from the start of `# %wheel ALL=(ALL:ALL) ALL`)
    ```
    EDITOR=nano visudo
    ```
  - Enable network on boot
    ```
    systemctl enable NetworkManager
    ```
#### - Install and configure GRUB
- Setup a GRUB
  ```
  grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
  ```
- Generate GRUB config
  ```
  grub-mkconfig -o /boot/grub/grub.cfg
  ```
#### - Finish
- exit chroot unmount and reboot
  ```
  exit
  umount -R /mnt
  reboot
  ```

install zram tools
```
sudo apt install zram-tools
```
--------------------------------------------------------------------------  
## Desktop Environment (KDE Plasma)
| Desktop | Login Manager | File Explorer | Admin Rights | Screen Manager | Network Manager | Audio Manager for Pipewire | GTK Application Style |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 🟩 Plasma Desktop | 🟩 SDDM | 🟩 Dolphin | 🟩 Kio Admin | 🟩 KScreen | 🟩 PlasmaNM | 🟩 PlasmaPA | 🟩 KDE GTK Config |

#### - Install KDE Plasma packages:
```
sudo apt install --no-install-recommends plasma-desktop kwin-x11 sddm sddm-theme-breeze kde-config-sddm dolphin kio-admin kscreen plasma-nm plasma-pa kde-config-gtk-style breeze-gtk-theme
```

#### - Enable SDDM Login Manager:
```
sudo systemctl enable sddm
```

## System configurations
#### - Apply a custom theme to GRUB menu:
- Create a "themes" directory in /boot/grub directory
  ```
  sudo mkdir -p /boot/grub/themes/
  ```
- [Download](https://github.com/thesoundsofasun/fedora-everything-config/tree/main/boot/grub2/themes/grub-theme) and copy a theme to /boot/grub/themes
  ```
  sudo cp -r grub-theme /boot/grub/themes/
  ```
- Edit grub configuration file
  ```
  sudo nano /etc/default/grub
  ```
- Copy and paste config from [grub](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/etc/default/grub)
- Rebuild the GRUB Configuration
  ```
  sudo update-grub
  ```
#### - Apply a custom theme to SDDM
- [Download](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/debian-configs/usr/share/sddm/themes/breeze-custom.tar.gz) tarball and extract its contents into `/usr/share/sddm/themes/`
  ```
  sudo tar -xaf /path/to/your-backup.tar.gz -C /usr/share/sddm/themes/
  ```
- To replace a wallpaper run
  ```
  sudo cp -r /path/to/wallpaper.jpg /usr/share/sddm/themes/breeze-custom/background.jpg
  ```
  
#### - Limit journald disk usage to 250 mbs
- Create and edit journald.conf file in /etc/systemd (activates after restart)
  ```
  sudo nano /etc/systemd/journald.conf
  ```
- Copy and paste config from [journald.conf](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/etc/systemd/journald.conf)
- Restart to apply changes
  ```
  sudo systemctl restart systemd-journald
  ```
--------------------------------------------------------------------------
## Package Managers
| Color | Package Manager |
| :--- | :--- |
|🟩|APT Packages|
|🟦|Flatpak Packages|
|🟪|Standalone Binaries|
#### - 🟩 APT
- Configure `apt` to not install suggested and recommended packages
```
echo 'APT::Install-Recommends "false";
APT::Install-Suggests "false";' | sudo tee /etc/apt/apt.conf.d/99norecommends
```
#### - 🟦 Flatpak
- Install Flatpak
  ```
  sudo apt install flatpak
  ```
- Enable Flathub Repository
  ```
  flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
  ```
- Enable Flathub Repository for user folder
  ```
  flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
  ```  
#### - Manage Packages
- Remove unused APT dependencies
  ```
  sudo apt autoremove
  ```
- Clean APT cache
  ```
  sudo apt clean
  ```
- Remove unused Flatpak runtimes
  ```
  flatpak uninstall --unused
  ```
- Remove Flatpak user data  
  ```
  flatpak uninstall --unused --delete-data
  ```
- Repair Flatpak installations
  ```
  flatpak repair
  ```
--------------------------------------------------------------------------
## Firewall
#### - 🟩 Firewalld ([firewalld cheatsheet](https://linuxize.com/cheatsheet/firewalld/))
```
sudo apt install firewalld
```
- Open Firewall ports (Local Send) for 53317/tcp and 53317/udp
  ```
  sudo firewall-cmd --permanent --add-port=53317/udp
  sudo firewall-cmd --permanent --add-port=53317/tcp
  sudo firewall-cmd --reload
  ```
## Compatibility
#### - 🟩 AppImage support
```
sudo apt install libfuse2t64
```
#### - 🟩 Audio server 
```
sudo apt install pipewire-audio pipewire-jack rtkit
sudo cp /usr/share/doc/pipewire/examples/ld.so.conf.d/pipewire-jack-*.conf /etc/ld.so.conf.d/
sudo ldconfig
```
#### - 🟩 GPU Drivers
- Remove legacy XORG AMD Driver
  ```
  sudo apt remove xserver-xorg-video-amdgpu
  ```
- Mesa Vulkan
  ```
  sudo apt install mesa-vulkan-drivers libvulkan1
  ```
- ROCM runtimes (for new versions of Blender)
  ```
  sudo apt update && sudo apt install -y wget gnupg
  sudo mkdir --parents --mode=0755 /etc/apt/keyrings
  wget -qO - https://repo.radeon.com/rocm/rocm.gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/rocm.gpg > /dev/null

  sudo rm -f /etc/apt/sources.list.d/rocm.list.disabled
  sudo tee /etc/apt/sources.list.d/rocm.list << EOF
  deb [arch=amd64 signed-by=/etc/apt/keyrings/rocm.gpg] https://repo.radeon.com/rocm/apt/7.2.4 noble main
  EOF

  sudo tee /etc/apt/preferences.d/rocm-pin-600 << EOF
  Package: *
  Pin: release o=repo.radeon.com
  Pin-Priority: 600
  EOF

  sudo apt update
  sudo apt install -y rocm-hip-runtime
  ```
  
#### - 🟩 HEIC/HEIF formats support
```
sudo apt install libheif-plugins-all kimageformat-plugins
```
#### - 🟩 Multimedia formats support
```
sudo apt install ffmpeg libavcodec-extra libavformat-extra gstreamer1.0-libav gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
```
#### - 🟩 Power management (CPU Performance mode settings)
```
sudo apt install powerdevil power-profiles-daemon
```
### -  🟩 Thumbnail display of multimedia (for Dolphin)
```
sudo apt install kio-extras kimageformat-plugins ffmpegthumbs kdegraphics-thumbnailers
```
--------------------------------------------------------------------------
## CLI Tools
#### - 🟩 btop++ (System Resource Monitoring)
```
sudo apt install btop
```
#### - 🟩 Fastfetch (System Information)
```
sudo apt install fastfetch
```
- Generate Fastfetch config
  ```
  fastfetch --gen-config
  ```
- Edit [Fastfetch config](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/debian-configs/fastfetch/config.jsonc) 
  ```
  nano ~/.config/fastfetch/config.jsonc
  ```
#### - 🟩 Genisoimage (ISO Imaging Software)
```
sudo apt install genisoimage
```
- Usage:
  ```
  genisoimage -o output_image.iso /path/to/directory
  ```
#### - 🟩 Pipewire Utilities (Pipewire Sample Rate and Buffer Size Manager) ([KDE UI Widget to manage it](https://github.com/magillos/Pipewire-Settings-Widget-for-Plasma-6))
  ``` 
  sudo apt install pipewire-bin
  ```
## Graphics
#### - 🟩 Blender (3D Redactor)
 - [INSTALL](https://www.blender.org/download/) latest Blender release from the official web-site
 - Extract `blender-x.x.x-linux-x64` folder from downloaded archive into `~/.opt`
 - Create a symlink to `blender-laucher` in `~/local/bin` so bash recognizes `blender`
   ```
   ln -s /home/aehaze/.opt/blender-5.3.0-linux-x64/blender-launcher /home/aehaze/.local/bin/blender
   ```
 - Move a `blender.desktop` file from `~/.opt/blender-x.x.x-linux-x64` folder to `/home/aehaze/.local/share/applications/`
   ```
   mv ~/.opt/blender-x.x.x-linux-x64/blender.desktop /home/aehaze/.local/share/applications/
   ```
 - Add user to prioritize real time video rendering:
   ```
   sudo usermod -aG render,video $USER
   ```
#### - 🟩 GIMP (Image Editor) (Will be replaced with Photocraft)
```
sudo apt install gimp
```
 - Download [GIMP config](https://github.com/thesoundsofasun/gimp-config/tree/main/.config/GIMP/3.2) and drop it in ~/.config/GIMP/3.2
 - Download [org.gimp.GIMP.desktop](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/applications/org.gimp.GIMP.desktop) and drop it in ~/.local/share/applications directory and make it executable
   ```
   chmod +x ~/.local/share/applications/org.gimp.GIMP.desktop
   ```
#### - 🟩 G'MIC (GIMP Plugin and Standalone versions) (Image Filters) (Will be removed)
```
sudo apt install gmic-gimp
```
#### - 🟩 Inkscape (Vector Graphics) (Will be replaced with Vectorcraft)
```
sudo apt install inkscape
```
## Internet
#### - 🟩 Firefox (Web Browser)
  - Install core fonts
    ```
    sudo apt install fonts-noto-core fonts-liberation2
    ```
  - Create a directory to store APT repository keys if it doesn't exist:
    ```
    sudo install -d -m 0755 /etc/apt/keyrings 
    ```
  - Import the Mozilla APT repository signing key:
    ```
    wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
    ```
  - Next, add the Mozilla APT repository to your sources.list:
    ```
    sudo tee -a /etc/apt/sources.list.d/mozilla.sources > /dev/null << EOF
    Types: deb
    URIs: https://packages.mozilla.org/apt
    Suites: mozilla
    Components: main
    Signed-By: /etc/apt/keyrings/packages.mozilla.org.asc
    EOF
    ```
  - Configure APT to prioritize packages from the Mozilla repository:
    ```
    sudo tee -a /etc/apt/preferences.d/mozilla > /dev/null << EOF
    Package: *
    Pin: origin packages.mozilla.org
    Pin-Priority: 1000
    EOF 
    ```
  - Update your package list, and install firefox (or one of firefox-esr, -beta, -nightly, -devedition):
    ```
    sudo apt-get update
    sudo apt-get install firefox 
    ```
## Multimedia
#### - 🟩 Dragon Player (Video Player)
```
sudo apt install dragonplayer
```
#### - 🟩 Elisa (Music Player)
```
sudo apt install elisa
```
#### - 🟩 Gwenview (Image Viewer)
```
sudo apt install gwenview
```

## Music Production
#### - Real-Time Kernel Audio System Configuration:
Download [rtcqs](https://codeberg.org/rtcqs/rtcqs) and launch **rtcqs.py** terminal script to check kernel configurations
 - Fix Group Limits & RT Priorities:
   ```
   sudo usermod -a -G audio $USER
   printf '@audio - rtprio 95\n@audio - memlock unlimited\n' | sudo tee /etc/security/limits.d/99-audio.conf
   ```
 - Fix Preempt RT & Spectre/Meltdown Mitigations
   ```
   echo 'GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT preempt=full mitigations=off amdgpu.dcdebugmask=0x12"' | sudo tee /etc/default/grub.d/99-performance.cfg && sudo update-grub
   ```
 - Fix Power Management (/dev/cpu_dma_latency)
   ```
   echo 'KERNEL=="cpu_dma_latency", MODE="0666"' | sudo tee /etc/udev/rules.d/99-cpu-dma-latency.rules
   ```
 - Set vm.swappiness to 10
   ```
   echo "vm.swappiness = 10" | sudo tee /etc/sysctl.d/99-swappiness.conf && sudo sysctl --system
   ```
 - Reboot to apply changes
 

#### - 🟪 Reaper (DAW)
 - [INSTALL](https://www.reaper.fm/) Reaper from the official web-site
 - Extract "REAPER" folder from downloaded archive into ~/.opt
 - Download [reaper-portable.sh](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.opt/REAPER/reaper-portable.sh) and drop it in ~/.opt/REAPER directory and make it executable
   ```
   chmod +x ~/.opt/REAPER/reaper-portable.sh
   ``` 
 - Download [REAPER.png](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/icons/REAPER.png) desktop icon and drop it in ~/.local/share/icons directory
 - Download [cockos-reaper.desktop](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/applications/cockos-reaper.desktop) and drop it in ~/.local/share/applications directory and make it executable
   ```
   chmod +x ~/.local/share/applications/cockos-reaper.desktop
   ```
#### - VST Plugin Portable Environment Setup
 - Create directories for vst plugins
   ```
   mkdir -p ~/.vst/home/plugins/.vst3<img width="1371" height="1043" alt="image" src="https://github.com/user-attachments/assets/3b140ad4-1f07-4c23-a02c-7ab55cb3f2d8" />

   ```
#### - Yabridge Portable Environment Setup (experimental)
- Install wine packages
  ```
  sudo dnf install wine wine-mono winetricks
  ```
- [Download yabridge](https://github.com/robbert-vdh/yabridge/releases/tag/5.1.1) extract archive into ~/.vst/home/plugins/.local/share and make "yabridgectl" executable
  ```
  chmod +x ~/.vst/home/plugins/.local/share/yabridge/yabridgectl
  ```
- [Download vst-shell](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/bin/vst-shell) drop it in ~/.local/bin, add it to the PATH and make it executable
  ```
  mkdir -p ~/.local/bin
  export PATH="$HOME/.local/bin:$PATH"
  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
  chmod +x ~/.local/bin/vst-shell
  ```
- Run wine with vst-shell.sh to install a plugins
  ```
  vst-shell wine ~/Downloads/installer.exe
  ```
- Add VST3 folder path to yabridge
  ```
  vst-shell yabridgectl add "$HOME/.vst/home/plugins/.wine/drive_c/Program Files/Common Files/VST3"
  ```
- Run yabridgectl with vst-shell.sh to sync plugins with the host
  ```
  vst-shell yabridgectl sync
  ```
- Run winecfg with vst-shell.sh and set Graphics to "Emulate a virtual desktop" with desktop size "1900x1060"
  ```
  vst-shell winecfg
  ```
 #### - 🟪 VCV Rack (Virtual Modular Synthesizer)
 - [INSTALL](https://vcvrack.com/Rack) VCV Rack 2 from the official web-site
 - Install Zenity package
   ```
   sudo apt install zenity
   ```
 - Extract "Rack2Free" folder from downloaded archive into ~/.opt
 - Download [rack-portable.sh](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.opt/Rack2Free/rack-portable.sh) and drop it in ~/.opt/Rack2Free directory and make it executable
     ```
     chmod +x ~/.opt/Rack2Free/rack-portable.sh
     ```
 - Download [Rack2.png](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/icons/Rack2.png) desktop icon and drop it in ~/.local/share/icons directory
 - Download [Rack2.desktop](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/applications/Rack2.desktop) and drop it in ~/.local/share/applications directory and make it executable
   ```
   chmod +x ~/.local/share/applications/Rack2.desktop
   ```
## Office
#### - 🟩 OnlyOffice (Office Suite) (Will be replaced by Artcraft Office apps)
- Add OnlyOffice repository
  ```
  sudo apt install https://download.onlyoffice.com/repo/centos/main/noarch/onlyoffice-repo.noarch.rpm
  ```
- Install OnlyOffice
  ```
  sudo apt install onlyoffice-desktopeditors -y
  ```
## Text Editors
#### - 🟩 Kate (GUI Text Editor)
```
sudo apt install kate
```
## Utilities
#### - 🟩 Ark (Archive Manager)
```
sudo apt install ark
```
#### - 🟦 Local Send (File Sharing) (Flatpak (Flathub))
```
flatpak install flathub org.localsend.localsend_app
```
- Download [LocalSend.svg](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/icons/LocalSend.svg) desktop icon and drop it in ~/.local/share/icons directory
- Download [org.localsend.localsend_app.desktop](https://github.com/thesoundsofasun/fedora-everything-config/blob/main/~/.local/share/applications/org.localsend.localsend_app.desktop) and drop it in ~/.local/share/applications directory and make it executable
   ```
   chmod +x ~/.local/share/applications/org.localsend.localsend_app.desktop
   ```
- Open Firewall ports for 53317/tcp and 53317/udp
  ```
  sudo firewall-cmd --permanent --add-port=53317/udp
  sudo firewall-cmd --permanent --add-port=53317/tcp
  sudo firewall-cmd --reload
  ```

#### - 🟩 KeePassXC - (Password manager)
```
sudo apt install keepassxc
```
#### - 🟩 Konsole (Terminal Emulator)
```
sudo apt install konsole
```
#### - 🟩 qBittorrent (Torrent Downloader)
```
sudo apt install qbittorrent
```
#### - 🟩 qpwgraph (Pipewire Graph Manager)
```
sudo apt install qpwgraph
```
#### - 🟩 Spectacle - (Screenshot Application)
```
sudo apt install kde-spectacle
```
## Virtualization
| Hypervisor Core | Daemon Controller | CLI Client | Desktop GUI Manager | VM Provisioning Tool | Spice Modules | TPM Modules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |  
| 🟩 qemu-kvm | 🟩 libvirt-daemon-kvm | 🟩 libvirt-client | 🟩 virt-manager | 🟩 virt-install | 🟩 qemu-system-modules-spice gir1.2-spiceclientgtk-3.0 | 🟩 ovmf swtpm swtpm-tools |
```
sudo apt install qemu-system-x86 libvirt-daemon-system libvirt-clients virt-manager virtinst qemu-system-modules-spice gir1.2-spiceclientgtk-3.0 ovmf swtpm swtpm-tools
```
- Start libvirt daemon (Virtualization Daemon)
  ```
  sudo systemctl enable --now libvirtd
  ```
- Set NAT Network services to start
  ```
  sudo virsh net-start default
  sudo virsh net-autostart default
  ```
- Add user to the security group
  ```
  sudo usermod -aG libvirt $USER
  ```
- Reload terminal groups to apply changes
  ```
  newgrp libvirt
  ```
- #### Windows 11
- [Download Windows 11 LTSC](https://buzzheavier.com/2gtemvaqgfm3) ISO from MAS
- Open CMD Shift + F10 and use OOBE\BYPASSNRO command to bypass Microsoft Account login.
- [Download virtio-win.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.302-1) to integrate it with the host
  - Add virtio-win.iso in the CD-ROM section of Virtual Machine Manager so it will appear in guest system and run virtio-win-gt-x64.msi installer
- [Download winfsp.msi](https://github.com/winfsp/winfsp/releases) inside of Windows VM to allow shared folders with the host
  - Configure virtual machine settings by pressing "Add Hardware" -> "Filesystem home" and copy this XML code (Modifying XML should be allowed)
    ```
    <filesystem type="mount" accessmode="passthrough">
      <driver type="virtiofs"/>
      <binary path="/usr/libexec/virtiofsd"/>
      <source dir="/home"/>
      <target dir="home"/>
      <alias name="fs0"/>
      <address type="pci" domain="0x0000" bus="0x05" slot="0x00" function="0x0"/>
    </filesystem>
    ```
- [Dowload spice-guest-tools-latest.exe](https://www.spice-space.org/download.html) (Under Windows binaries section)
  - Configure virtual machine settings by pressing "Add Hardware" -> "Channel (spice)" and copy this XML code (Modifying XML should be allowed)
    ```
    <channel type="spicevmc">
      <target type="virtio" name="com.redhat.spice.0"/>
    </channel>
    ```
- Turn on QEMU Guest Agent, Spice VDAgent and VirtIO-FS services and set them in automatic mode in services.msc menu

#### Guide to move Virtual machines to another Linux based OS.

- **Copy `.qcow2` files from old machine** into `/var/lib/libvirt/images/`.
- **Merge/flatten snapshots** into a single `.qcow2` file:
   ```
   sudo qemu-img convert -p -f qcow2 -O qcow2 "/var/lib/libvirt/images/<top-snapshot>.qcow2" /var/lib/libvirt/images/<VM_NAME>.qcow2
   ```
- **Copy NVRAM and `swtpm` state:**
  - * Copy `<VM_NAME>_VARS.qcow2` into `/var/lib/libvirt/qemu/nvram/`
  - * Copy `swtpm` UUID folder contents into `/var/lib/libvirt/swtpm/` (`sudo cp -a /old/var/lib/libvirt/swtpm/. /var/lib/libvirt/swtpm/`)

- **Edit and define the domain XML:**
  - * Copy `<VM_NAME>.xml` to `/tmp/<VM_NAME>.xml`.
  - * Inside `<disk type='file' device='disk'>`, remove the `<backingStore>...</backingStore>` block and update `<source file='...'/>` to `/var/lib/libvirt/images/<VM_NAME>.qcow2`.
  - * Define the VM (this automatically places the managed XML into `/etc/libvirt/qemu/`):
    ```
     sudo virsh define /tmp/<VM_NAME>.xml

    ```
--------------------------------------------------------------------------
## Custom bash Scripts
#### Find all files in "/" directory except system ones
```
echo "alias findr='find / -path /proc -prune -o -path /sys -prune -o -path /dev -prune -o -path /run -prune -o -print 2>/dev/null | grep -Fvxf <(rpm -qal | awk \"NF\" | sort -u) | grep -i'" >> ~/.bashrc && source ~/.bashrc
```
--------------------------------------------------------------------------

## Clean uninstalling packages
#### 1st step: Uninstallation
```
sudo dnf autoremove "package"
```
#### 2nd step: Removing orphaned dependencies
```
sudo dnf autoremove
```
#### 3rd step: Removing residual files
- Find the files with a name of the package that gets deleted:
  - Scans "/" directory and shows all files
    ```
    sudo find / -iname "*package*" 2>/dev/null
    ```
  - Scans "/" directory and shows all files excluding system files (using custom bash script)
    ```
    findr "package"
    ```
- Delete the files that were found (exluding the ones that are not part of the targeted package)
  ```
  rm -rf /path
  ```
