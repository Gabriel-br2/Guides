# 🐧 Ultimate Linux Command Guide — From Basics to Power User

A **complete Linux command reference**, starting with **basic commands** and progressing to **advanced combinations and automation tricks**.  
Inc udes **comments for each command**, **clickable index**, and **examples with arguments**.

---

## 📜 Table of Contents
1. [📂 File System Navigation](#-1-file-system-navigation)  
2. [📄 File Manipulation](#-2-file-manipulation)  
3. [🔍 Search and Locate](#-3-search-and-locate)  
4. [🎯 Redirection and Pipes](#-4-redirection-and-pipes)  
5. [⚙️ Permissions and Users](#-5-permissions-and-users)  
6. [🖥️ System Administration](#-6-system-administration)  
7. [📦 Package Management](#-7-package-management)  
8. [📡 Networking](#-8-networking)  
9. [🌐 File Transfer](#-9-file-transfer)  
10. [🛠️ Processes](#-10-processes)  
11. [📜 Compressed Files](#-11-compressed-files)  
12. [📌 Terminal Shortcuts](#-12-terminal-shortcuts)  
13. [⚡ Part 2 — Advanced Combinations and Power Moves](#-part-2--advanced-combinations-and-power-moves)  

---

## 📂 1. File System Navigation

### `pwd` — **Print Working Directory**
```bash
pwd   # Show the full path of the current directory
```

### `ls` — **List Files**

```bash
ls              # List files in current directory
ls -l           # Detailed list with permissions, owner, size, date
ls -lh          # Same as above but human-readable sizes
ls -a           # Include hidden files
ls -la          # Detailed + hidden files
ls -lt          # Sort by modification date
```

### `cd` — **Change Directory**

```bash
cd /home/user   # Go to /home/user
cd ..           # Go up one directory
cd ~            # Go to home directory
cd -            # Go back to the previous directory
```

---

## 📄 2. File Manipulation

### `cat` — **View File Contents**

```bash
cat file.txt                     # Display file contents
cat file1.txt file2.txt          # Concatenate multiple files
```

### `less` — **View File with Pagination**

```bash
less file.txt                    # View large files page by page
```

### `touch` — **Create Empty Files**

```bash
touch new.txt                    # Create a new empty file
```

### `cp` — **Copy Files/Directories**

```bash
cp file.txt /destination/        # Copy a file
cp -r folder/ /destination/      # Copy a folder recursively
```

### `mv` — **Move/Rename**

```bash
mv file.txt /destination/        # Move file
mv file.txt new_name.txt         # Rename file
```

### `rm` — **Remove Files/Directories**

```bash
rm file.txt                      # Delete file
rm -r folder/                    # Delete folder recursively
rm -rf folder/                   # Force delete without prompt
```

---

## 🔍 3. Search and Locate

### `find` — **Search for Files**

```bash
find /path -name "file.txt"      # Search by exact name
find . -type f -name "*.log"     # Search by extension
```

### `grep` — **Search Inside Files**

```bash
grep "word" file.txt             # Search for a word in a file
grep -i "word" file.txt          # Ignore case
grep -r "word" /folder/          # Search recursively in a folder
```

### `locate` — **Search by Name in Database**

```bash
locate file.txt                  # Fast search by filename
updatedb                         # Update locate database
```

---

## 🎯 4. Redirection and Pipes

```bash
echo "test" > file.txt           # Overwrite file with new text
echo "append" >> file.txt        # Append text to file
cat file.txt | grep "word"       # Pipe output to grep for filtering
```

---

## ⚙️ 5. Permissions and Users

### `chmod` — **Change Permissions**

```bash
chmod 644 file.txt               # Owner: read/write, others: read
chmod +x script.sh               # Add execute permission
```

### `chown` — **Change File Owner**

```bash
chown user file.txt              # Change owner
chown user:group file.txt        # Change owner and group
```

### `whoami` — **Current User**

```bash
whoami                           # Show logged-in username
```

### `id` — **User and Group IDs**

```bash
id                               # Show UID, GID and groups
```

---

## 🖥️ 6. System Administration

```bash
sudo command                     # Run command as superuser
sudo adduser new_user            # Create new user
passwd user                      # Change user password
sudo shutdown now                # Shutdown immediately
sudo reboot                      # Restart system
```

---

## 📦 7. Package Management

### `apt` (Debian/Ubuntu)

```bash
sudo apt update                  # Update package list
sudo apt upgrade                 # Upgrade installed packages
sudo apt install package         # Install new package
sudo apt remove package          # Remove package
```

### `dnf` (Fedora)

```bash
sudo dnf install package         # Install package
```

---

## 📡 8. Networking

```bash
ping google.com                  # Check connectivity
ping -c 4 google.com             # Send 4 pings
ip a                             # Show network interfaces and IPs
curl https://example.com         # Download content from URL
curl -O https://example.com/file.zip  # Download file and keep name
wget https://example.com/file.zip     # Download file
wget -c https://example.com/file.zip  # Resume download
```

---

## 🌐 9. File Transfer

```bash
scp file.txt user@host:/destination/      # Copy file to remote host
scp -r folder/ user@host:/destination/    # Copy folder to remote host
rsync -avz folder/ user@host:/destination/ # Sync folder to remote
rsync -avz --delete folder/ user@host:/destination/ # Sync and delete extra files
```

---

## 🛠️ 10. Processes

```bash
ps aux                           # Show all running processes
ps -ef                           # Alternative process view
top                              # Live process monitoring
htop                             # Interactive process viewer
kill PID                         # Kill process by ID
kill -9 PID                      # Force kill process
```

---

## 📜 11. Compressed Files

```bash
tar -cvf file.tar folder/        # Create TAR archive
tar -xvf file.tar                # Extract TAR archive
tar -czvf file.tar.gz folder/    # Create compressed TAR
tar -xzvf file.tar.gz            # Extract compressed TAR
zip file.zip file.txt            # Create ZIP
unzip file.zip                   # Extract ZIP
```

---

## 📌 12. Terminal Shortcuts

| Shortcut   | Function                            |
| ---------- | ----------------------------------- |
| `Ctrl + C` | Interrupt current process           |
| `Ctrl + Z` | Suspend process                     |
| `Ctrl + D` | Logout / EOF                        |
| `Ctrl + L` | Clear terminal                      |
| `↑ / ↓`    | Navigate command history            |
| `Tab`      | Autocomplete                        |
| `!!`       | Repeat last command                 |
| `!n`       | Run command from history number `n` |

---

# ⚡ Part 2 — Advanced Combinations and Power Moves

## 🔗 1. Chaining Commands

```bash
mkdir new_folder && cd new_folder   # Create folder and enter it
ping -c 1 google.com || echo "No internet" # Ping or show error
```

---

## 🔍 2. Search & Filter with `grep`, `awk`, `sed`

```bash
ps aux | grep "python"              # Find Python processes
grep -i "error" /var/log/syslog     # Find "error" (case-insensitive)
grep -r "TODO" src/                 # Search recursively

awk '{print $1, $3}' file.txt       # Print columns 1 and 3
df -h | awk '{print $1, $5}'        # Show disk and usage %

sed 's/old/new/g' file.txt          # Replace all occurrences
sed -n '5,10p' file.txt             # Show lines 5-10
```

---

## 🎯 3. Advanced `find` Usage

```bash
find /var/log -type f -size +10M    # Files over 10MB
find /home/user -type f -mtime -7   # Modified in last 7 days
find . -name "*.log" -delete        # Delete all .log files

find . -name "*.txt" -exec wc -l {} \;  # Count lines in each .txt
find . -name "*.jpg" -exec cp {} /backup/ \; # Copy found files
```

---

## 🛠️ 4. Disk Usage Analysis

```bash
du -sh *                            # Size of each item in dir
du -ah | sort -rh | head -n 10      # Top 10 largest files
df -h                               # Disk usage by filesystem
```

---

## 📦 5. Compression + Transfer in One Step

```bash
tar -czf - folder/ | ssh user@server "tar -xzf - -C /destination/" # Compress & send
rsync -avz folder/ user@host:/destination/                         # Sync over SSH
```

---

## 🖥️ 6. Process Management Tricks

```bash
watch -n 1 "ps -C firefox -o pid,cmd,%mem,%cpu" # Monitor Firefox
pkill -f "python script.py"                     # Kill process by name
kill $(ps aux | grep 'node' | awk '{print $2}')  # Kill all node processes
```

---

## 🌐 7. Networking Power Moves

```bash
sudo netstat -tulnp                    # List listening ports
ss -tuln                                # Alternative to netstat
curl -L https://example.com/file.tar.gz | tar -xz # Download & extract in one go
```

---

## 🗜️ 8. Text Processing Pipelines

```bash
cat /var/log/syslog | grep "error" | awk '{print $1, $2, $5}' > errors.txt # Extract fields to file
cat file.txt | sort | uniq -c | sort -nr # Count and sort unique lines
```

---

## 🧰 9. Productivity Tricks

```bash
command &                              # Run in background
nohup command &                        # Run after logout
for i in {1..5}; do echo "Run $i"; done # Simple loop
```

---

## 📌 10. Advanced History & Shortcuts

| Command    | Function                           |                   |
| ---------- | ---------------------------------- | ----------------- |
| `Ctrl + R` | Search history interactively       |                   |
| \`history  | grep keyword\`                     | Search in history |
| `!$`       | Last argument of last command      |                   |
| `^old^new` | Repeat last command replacing text |                   |

---

## 💡 11. Extra Power Tips

```bash
find . -name "*.log" | xargs rm    # Delete found files
command | tee output.txt           # Show output and save to file
```

---

✍ **Author:** Gabiel Rocha de Souza
📅 **Last update:** 2025
🔗 **License:** Free use and distribution