# WSL + Kali Linux Setup with Cron Jobs

## Installing WSL 
```bash
wsl --install
```

## Changing Default Linux Distribution
```bash
wsl.exe --install [Distro]
# Example:
wsl.exe --install kali-linux
```

## List All Available Linux Distributions
```bash
wsl.exe --list --online
```

## Check WSL Version
```bash
wsl.exe --list --verbose
```

## Launching Kali Linux
```bash
wsl -d kali-linux
```
Or open Windows start menu and type **kali**

---

## Setting Up a Cron Job in Kali Linux

### Start cron service
```bash
sudo service cron start
```

### Open crontab editor
```bash
crontab -e
```
(Choose `nano` or `vim`)

### Add cron job (runs every minute and appends date to log file)
```bash
* * * * * date >> /home/admin/date.log
```

### Restart cron service
```bash
sudo service cron restart
```

### Check log file
```bash
cat ~/date.log
```
