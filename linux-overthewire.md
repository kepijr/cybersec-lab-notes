-Before starting-

Manual - "man <command>" - if you know a command but don't know how to use it
    if there is no manpage (manual page), the command might be a shell built-in
    in this case, use "help (X)", e.g. "help cd"
Use Search Engine if you need
SSH URL is ALWAYS bandit.labs.overthewire.org, on port 2220

Commands

ls - List directories
cd - Change directory
cat - Used to view, create, and combine file contents directly from the terminal
file - Displays contents of a file 
        file email.py
du - Analyze and report on disk usage within directories and files
        du /home/mandeep/test
find - Search for files in a directory
exit - Disconnects you from SSH
grep - Print lines that match patterns
        grep "millionth" data.txt - Shows text next to the word "millionth"
ssh - OpenSSH remote login client
base64 - encode/decode data and print to standard output
        base64 [OPTION]... [FILE]
tr - Translate or delete characters

Bandit Level 0

ssh -p 2220 bandit0@bandit.labs.overthewire.org - Connect to SSH for Level 0

Bandit Level 0 → Level 1

1. cat readme

Bandit Level 1 → Level 2
1. cat ./-

Bandit Level 2 → Level 3
1. cat "./--spaces in this filename--"

Bandit Level 3 → Level 4
1. cd "./inhere"
2. ls -a (-a means show all files inside the folder")

Bandit Level 4 → Level 5
1. cd "./inhere"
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
1. grep "millionth" data.txt

Bandit Level 8 → Level 9
1. uniq data.txt
        Shows unique lines
2. cat data.txt | sort | uniq -u
        cat data.txt = Prints contents of file
        | = Executes command on the left and on the right
        uniq -u = Shows unique lines
   
Bandit Level 9 → Level 10
1. grep -a3 "=" data.txt
        grep -A[NumberOfLines(n)] [search] [file]

Bandit Level 10 → Level 11
1. base64 -d data.txt

Bandit Level 11 → Level 12
1. cat data.txt | tr "A-Za-z" "N-ZA-Mn-za-m"
        "A-Za-z" - The original character set
        'N-ZA-Mn-za-m' - The rotated character set "ROT13 mapping"
   
Bandit Level 12 → Level 13
1. https://mayadevbe.me/posts/overthewire/bandit/level13/

Bandit Level 13 → Level 14
1. cat sshkey.private - copy

Bandit Level 14 → Level 15
1. 
