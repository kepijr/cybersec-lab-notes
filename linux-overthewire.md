-Before starting-

Manual - "man <command>" - if you know a command but don't know how to use it
    if there is no manpage (manual page), the command might be a shell built-in
    in this case, use "help (X)", e.g. "help cd"
Use Search Engine if you need
SSH URL is ALWAYS bandit.labs.overthewire.org, on port 2220

Bandit Level 0

ssh - OpenSSH remote login client

ssh -p 2220 bandit0@bandit.labs.overthewire.org - Connect to SSH for Level 0

Bandit Level 0 → Level 1

ls - List directories
cd - Change directory
cat - Used to view, create, and combine file contents directly from the terminal
file - Displays contents of a file, e.g. "file email.py"
du - Analyze and report on disk usage within directories and files, e.g. "du /home/mandeep/test"
find - Search for files in a directory
exit - Disconnects you from SSH

1. Connect to SSH --- ssh -p 2220 bandit0@bandit.labs.overthewire.org and enter password
2. List the directory --- ls
3. View file content of readme --- cat readme
4. Get password from file

Bandit Level 1 → Level 2
1. Connect to SSH --- ssh -p 2220 bandit1@bandit.labs.overthewire.org and enter password
2. List the directory --- ls
3. View file content of readme --- cat ./-
4. Get password from file

Bandit Level 2 → Level 3
1. Connect to SSH --- ssh -p 2220 bandit2@bandit.labs.overthewire.org and enter password
2. List the directory --- ls
3. View file content of readme --- cat "./--spaces in this filename--"
4. Get password from file

Bandit Level 3 → Level 4
1. Connect to SSH --- ssh -p 2220 bandit3@bandit.labs.overthewire.org and enter password
2. List the directory --- ls
3. Execute command cd "./inhere"
4. Execute command ls -a (-a means show all files inside the folder"

Bandit Level 4 → Level 5
1. Connect to SSH --- ssh -p 2220 bandit4@bandit.labs.overthewire.org and enter password
2. List the directory --- ls
3. Execute command cd "./inhere"
4. Try cat each file with command "cat -- -f "-file0X"" until it works?? idk, this is how I found out :D

Bandit Level 5 → Level 6
1. Connect to SSH --- ssh -p 2220 bandit5@bandit.labs.overthewire.org and enter password
2. List the directory --- ls
3. Execute command cd "./inhere"
4. Execute command ls -la
