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
grep - Print lines that match patterns, e.g. grep "millionth" data.txt
        Shows text next to the word "millionth"

1. View file content of readme --- cat readme
2. Get password from file

Bandit Level 1 → Level 2
1. View file content of readme --- cat ./-
2. Get password from file

Bandit Level 2 → Level 3
1. View file content of readme --- cat "./--spaces in this filename--"
2. Get password from file

Bandit Level 3 → Level 4
1. Execute command cd "./inhere"
2. Execute command ls -a (-a means show all files inside the folder"

Bandit Level 4 → Level 5
1. Execute command cd "./inhere"
2. cd inhere
3. file ./* # find the one labeled "ASCII text", then read it:
4. cat ./-file07

Bandit Level 5 → Level 6
1. cd ./inhere
2. ls -la
3. find -type f -readable -size 1033c
        -type f = regular file, -readable = human-readable, -size 1033c = "c" meaning size in bytes

Bandit Level 6 → Level 7
1. find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
        / = meaning root folder, -user = owned by user, -group = owned by group, -size 33c = "c" meaning size in bytes, 2>/dev/null = hide ALL errors, including "Permission denied"

Bandit Level 7 → Level 8
