
# AutoVirt

src
https://github.com/Scrut1ny/AutoVirt


## edk2 build
DISTRO=Debian CPU_MANUFACTURER=AMD ./modules/edk2.sh
y
1
y
n

ls /opt/AutoVirt/firmware/ -lh



## qemu 10.2.0 build
DISTRO=Debian CPU_MANUFACTURER=AMD ./modules/qemu.sh
y
y
n

ls /opt/AutoVirt/emulator



# virsh
sudo apt install -y libvirt-daemon-system

sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER

# AppArmor
sudo install -d -m 755 /etc/apparmor.d/local/abstractions

sudo tee /etc/apparmor.d/local/usr.sbin.libvirtd >/dev/null <<'EOF'
/opt/AutoVirt/emulator/bin/qemu-system-x86_64 rmix,
/opt/AutoVirt/emulator/bin/** rmix,
/opt/AutoVirt/emulator/libexec/** rmix,
/opt/AutoVirt/emulator/lib/** mr,
/opt/AutoVirt/emulator/share/** r,
/opt/AutoVirt/firmware/** r,
/mnt/d/** r,
/mnt/e/** rwk,
/mnt/e/** r,
EOF

sudo tee /etc/apparmor.d/local/abstractions/libvirt-qemu >/dev/null <<'EOF'
/opt/AutoVirt/emulator/bin/qemu-system-x86_64 rmix,
/opt/AutoVirt/emulator/bin/** rmix,
/opt/AutoVirt/emulator/libexec/** rmix,
/opt/AutoVirt/emulator/lib/** mr,
/opt/AutoVirt/emulator/share/** r,
/opt/AutoVirt/firmware/** r,
/mnt/d/** r,
/mnt/e/** rwk,
/mnt/e/** r,
EOF

sudo systemctl reload apparmor
sudo systemctl restart libvirtd






# iso
sudo mkdir -p /mnt/d


# ext4
sudo mkdir -p /mnt/e/vm


# define
sudo apt install -y virtinst

INSTALL_ISO=/mnt/d/OS/Windows11/Win11_25H2_Japanese_x64.iso \
DOMAIN_NAME=win11-0 \
VM_BASE_DIR=/mnt/e/vm \
DISK_SIZE_GIB=60 \
DISTRO=Debian \
CPU_MANUFACTURER=AMD \
CPU_VIRTUALIZATION=svm \
./modules/deploy.sh

virsh start win11-0

# spice://c0:5900