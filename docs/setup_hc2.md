# connect with default password
```bash
ssh root@odroid
```
password: odroid

# update system
```bash
apt-get update
apt-get upgrade
```

# enable ssh connection, disable password connection
```bash
wget https://github.com/maddinpsy.keys -O- >> ~/.ssh/authorized_keys
sed -i 's/^#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart ssh
```

# Mount main HDD
```bash
# Step 1: Identify the HDD (Modify this if needed)
DEVICE="/dev/sda1"  # Change this if your HDD is on a different device
MOUNT_POINT="/mnt/nfs_share"

# Step 2: Get the UUID of the HDD
UUID=$(blkid -s UUID -o value "$DEVICE")

# Check if UUID was found
if [ -z "$UUID" ]; then
    echo "Error: UUID not found for $DEVICE! Make sure the device exists."
    exit 1
fi

echo "Detected UUID: $UUID"

# Step 3: Formating Drive
echo "Formating Drive..."
sudo mkfs.ext4 /dev/sda1 -U $UUID

# Step 4: Create the mount point if it doesn't exist
if [ ! -d "$MOUNT_POINT" ]; then
    echo "Creating mount point at $MOUNT_POINT..."
    sudo mkdir -p "$MOUNT_POINT"
fi

# Step 5: Mount the HDD manually (for immediate use)
echo "Mounting HDD..."
sudo mount "$DEVICE" "$MOUNT_POINT"

# Step 6: Add the HDD to /etc/fstab for auto-mounting
FSTAB_ENTRY="UUID=$UUID $MOUNT_POINT ext4 defaults,nofail 0 2"

# Check if it's already in /etc/fstab
if ! grep -q "$UUID" /etc/fstab; then
    echo "Adding entry to /etc/fstab..."
    echo "$FSTAB_ENTRY" | sudo tee -a /etc/fstab
else
    echo "Entry already exists in /etc/fstab. Skipping."
fi

# Step 7: Reload fstab and verify
echo "Applying mount changes..."
sudo mount -a

echo "HDD setup complete! Mounted at $MOUNT_POINT and set to auto-mount on boot."
```

# install nfs server
```bash
apt install -y nfs-kernel-server
chmod 777 /mnt/nfs_share
tee /etc/exports.d/nfs_share.exports > /dev/null <<EOF
/mnt/nfs_share 192.168.0.0/16(rw,sync,no_subtree_check,no_root_squash)
EOF
exportfs -ra
systemctl restart nfs-kernel-server
```
mount with
`sudo mount -o rw 192.168.0.238:/mnt/nfs_share /mnt/nfs_client`

# spin down hdd
```bash
sudo apt install -y hdparm
# test with
sudo hdparm -y /dev/sda
# set spindown after 5min
sudo hdparm -S 60 /dev/sda
```

# setup sync job
Mount second drive
```bash
# install rustic (not in apt, take the armv7 binary from the github release)
RUSTIC_VERSION=v0.12.1
wget -O- https://github.com/rustic-rs/rustic/releases/download/$RUSTIC_VERSION/rustic-$RUSTIC_VERSION-armv7-unknown-linux-gnueabihf.tar.gz \
  | sudo tar -xz -C /usr/local/bin rustic
rustic --version
# install ntfs driver if needed
sudo apt install ntfs-3g -y
mkdir /mnt/backup
mount /dev/sdb1 /mnt/backup
# rustic config: repo on the backup disk, source is the plain nfs_share directory
sudo mkdir -p /etc/rustic
sudo tee /etc/rustic/rustic.toml > /dev/null <<'EOF'
[repository]
repository = "/mnt/backup/Backup/2026-NAS"
password = "password"

[[backup.snapshots]]
sources = ["/mnt/nfs_share"]
EOF
sudo chmod 600 /etc/rustic/rustic.toml
# create the repo on the backup disk (only once)
rustic init
# first backup
rustic backup
```
This lets the usb disk running all the time. and i could not switch it off because of the limited usb scic driver.

The second approch is to have a service that activated the backup script, every time the disk is plugged in.
```bash
sudo tee /usr/local/bin/backup_rsync.sh > /dev/null <<EOF
#!/bin/bash
echo none >/sys/class/leds/blue\:heartbeat/trigger
echo 255 > /sys/class/leds/blue\:heartbeat/brightness
rustic backup
umount /mnt/backup
echo heartbeat > /sys/class/leds/blue\:heartbeat/trigger
EOF

sudo chmod +x /usr/local/bin/backup_rsync.sh
```
Add backup device to fstab
```bash
DEVICE=/dev/sdb1

# Ensure mount point exists
mkdir -p  /mnt/backup

UUID=$(blkid -s UUID -o value "$DEVICE")
FSTAB_ENTRY="UUID=$UUID /mnt/backup auto defaults,nofail 0 2"
# Check if it's already in /etc/fstab
if ! grep -q "$UUID" /etc/fstab; then
    echo "$FSTAB_ENTRY" | sudo tee -a /etc/fstab
else
    echo "Entry already exists in /etc/fstab. Skipping."
fi
sudo mount -a
```

Now add the systemd service, that is called when the drive is mounted.
```bash
sudo tee /etc/systemd/system/auto-usb-backup.service > /dev/null <<EOF

[Unit]
Description=My flashdrive script trigger
Requires=mnt-backup.mount
After=mnt-backup.mount

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup_rsync.sh

[Install]
WantedBy=mnt-backup.mount
EOF

sudo systemctl enable auto-usb-backup.service
sudo systemctl start auto-usb-backup.service
```
Repository and password come from `/etc/rustic/rustic.toml` (see above), no env file needed.

# install node exporter
get me an older version 1.7 vs 1.9 but it comes with all the dependencies to access the hardware and with a service that is started by default.

apt-get -y install prometheus-node-exporter

# install smb server and allow public passwordless access
```bash
apt install -y samba

chmod 777 /mnt/nfs_share

# replace marked sections in smb.conf (idempotent)
sed -i '/# BEGIN myhomelab smb global/,/# END myhomelab smb global/d' /etc/samba/smb.conf
sed -i '/# BEGIN myhomelab smb nfs_share/,/# END myhomelab smb nfs_share/d' /etc/samba/smb.conf

sed -i '/^\[global\]/r /dev/stdin' /etc/samba/smb.conf <<'EOF'
# BEGIN myhomelab smb global
   map to guest = Bad User
# END myhomelab smb global
EOF

cat >> /etc/samba/smb.conf <<'EOF'

# BEGIN myhomelab smb nfs_share
[nfs_share]
   path = /mnt/nfs_share
   browseable = yes
   read only = no
   guest ok = yes
   force user = root
   create mask = 0666
   directory mask = 0777
# END myhomelab smb nfs_share
EOF

testparm -s
systemctl restart smbd
systemctl enable smbd
```
mount with
`sudo mount -t cifs //192.168.0.238/nfs_share /mnt/smb_client -o guest,vers=3.0`

Windows blocks guest SMB by default (Win10/11) — you get a user/password prompt even though the server allows guests.

**Windows 11 24H2:** may show *Systemfehler 3227320323* / *unautorisierter Gastzugang blockiert* — 24H2 requires SMB signing and blocks guest logons by default ([Microsoft](https://techcommunity.microsoft.com/blog/filecab/accessing-a-third-party-nas-with-smb-in-windows-11-24h2-may-fail/4154300)).

Fix on Windows (Admin PowerShell — both settings are often needed on 24H2):
```powershell
Set-SmbClientConfiguration -RequireSecuritySignature $false
Set-SmbClientConfiguration -EnableInsecureGuestLogons $true
```
Verify: `Get-SmbClientConfiguration | Select-Object RequireSecuritySignature, EnableInsecureGuestLogons` → both should be `False` / `True`. Reboot if it still fails.

Or via Group Policy (`gpedit.msc`):
- Computer Configuration → Administrative Templates → Network → Lanman Workstation → **Enable insecure guest logins** = Enabled
- Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options → **Microsoft network client: Digitally sign communications (always)** = Disabled

Registry only (if PowerShell unavailable): `AllowInsecureGuestAuth` = 1 and `RequireSecuritySignature` = 0 under `HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters`

Then connect to `\\192.168.0.238\nfs_share` (or try user `guest` with empty password).

Clear cached credentials if it still fails: `net use * /delete`

**Recommended for 24H2** — use a real Samba user instead of guest (no insecure client settings needed):
```bash
useradd -M -s /usr/sbin/nologin smbuser
smbpasswd -a smbuser
```
Replace the nfs_share section with:
```ini
# BEGIN myhomelab smb nfs_share
[nfs_share]
   path = /mnt/nfs_share
   browseable = yes
   read only = no
   valid users = smbuser
   force user = root
   create mask = 0666
   directory mask = 0777
# END myhomelab smb nfs_share
```
Connect from Windows with `smbuser` and the password set via `smbpasswd`.


# setup syncthing and share folder, print device ID on terminal
apt install -y apt-transport-https ca-certificates curl

# official syncthing repo (stable-v2 channel — v2.x; ubuntu package is v1.x)
mkdir -p /etc/apt/keyrings
curl -L -o /etc/apt/keyrings/syncthing-archive-keyring.gpg https://syncthing.net/release-key.gpg
tee /etc/apt/sources.list.d/syncthing.list > /dev/null <<EOF
deb [signed-by=/etc/apt/keyrings/syncthing-archive-keyring.gpg] https://apt.syncthing.net/ syncthing stable-v2
EOF
# prefer syncthing repo over ubuntu's older package
tee /etc/apt/preferences.d/syncthing.pref > /dev/null <<EOF
Package: *
Pin: origin apt.syncthing.net
Pin-Priority: 990
EOF

apt update
apt install -y syncthing

systemctl enable --now syncthing@root

# wait until syncthing creates config and the API is up
for i in $(seq 1 30); do
  syncthing cli show system >/dev/null 2>&1 && break
  sleep 1
done

syncthing cli config gui raw-address set 0.0.0.0:8384
syncthing cli config gui raw-use-tls set true
SYNCTHING_GUI_PASSWORD=$(openssl rand -base64 24)
syncthing cli config gui user set admin
syncthing cli config gui password set "$SYNCTHING_GUI_PASSWORD"
echo "Syncthing GUI user: admin"
echo "Syncthing GUI password: $SYNCTHING_GUI_PASSWORD"
syncthing cli config folders default delete 2>/dev/null || true
syncthing cli config folders add --id nfs-share --path /mnt/nfs_share --label nfs_share

echo "Syncthing device ID:"
syncthing --device-id

systemctl restart syncthing@root
```
web UI at `https://192.168.0.238:8384` (user `admin`, password printed above) — add remote devices there, or share the device ID below when pairing from another machine.
