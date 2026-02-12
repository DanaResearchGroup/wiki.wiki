

## Ubuntu
```bash
sudo apt install util-linux-extra
```

## Arch
Should be already available

# Update Time Script

Save this in a `bash` script, then in the terminal run it as `bash ./{FILE_NAME}`. {FILE_NAME} is what you name the file.

```bash
#!/bin/bash

# Script: https_time_sync.sh
# Purpose: Sync system time via HTTPS (no NTP required)
# Reason: Technion blocks all access to the any time updating services through port UDP 123. T
# This can cause issues when using AnyDesk for the first time because if the PC time is not synced or close enough to the UTC time, then AnyDesk software will not be able to make a connection with AnyDesk online, thus, no address.
# This can also cause issues when connecting to websites.

log_file="/var/log/https_time_sync.log"

echo "[$(date)] Starting HTTPS-based time sync..." | sudo tee -a "$log_file"

# Fetch current UTC time from Google HTTP headers
current_utc=$(curl -s --head https://www.google.com | grep -i ^date: | cut -d' ' -f2-)

# Confirm valid time format
if [[ -z "$current_utc" ]]; then
    echo "[$(date)] ❌ Failed to retrieve date from Google." | sudo tee -a "$log_file"
    exit 1
fi

# Set system time in UTC
sudo date -u -s "$current_utc" && \
echo "[$(date)] ✅ System time set to UTC: $current_utc" | sudo tee -a "$log_file"

# Sync to hardware clock (RTC)
sudo hwclock --systohc --utc && \
echo "[$(date)] ✅ Hardware clock synced." | sudo tee -a "$log_file"
```