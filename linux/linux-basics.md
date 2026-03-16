# Linux Basics

## File and Directory Commands

ls        - list files and directories  
ls -l     - detailed list  
ls -a     - show hidden files  

pwd       - show current directory  

cd /path  - change directory  
cd ..     - go to parent directory  

mkdir dir_name  - create directory  
rmdir dir_name  - remove empty directory  

touch file.txt  - create new file  

cp file1 file2  - copy file  
mv file1 file2  - move or rename file  

rm file.txt     - remove file  
rm -r folder    - remove directory recursively  

---

## File Viewing

cat file.txt    - display file content  

less file.txt   - view large files  

head file.txt   - first 10 lines  

tail file.txt   - last 10 lines  

---

## Permissions

ls -l           - show file permissions  

chmod 755 file  - change permissions  

chown user file - change file owner  

---

## User Management

whoami          - show current user  

useradd name    - add new user  

passwd name     - set password  

usermod         - modify user  

---

## Networking

ip a            - show IP address  

ping google.com - check connectivity  

netstat -tuln   - show listening ports  

ss -tuln        - show socket statistics  

---

## Process Management

ps              - show running processes  

top             - real-time process monitoring  

kill PID        - terminate process  

htop            - interactive process viewer
