# OVER_THE_WIRE_BANDIT

## LEVEL 0
LEVEL 0

Objective

Connect to the Bandit server using SSH.

Commands Used

ssh bandit0@bandit.labs.overthewire.org -p 2220

Explanation

SSH is used to connect securely to a remote Linux server.
Bandit provides the username, host, and port.

Outcome

Successfully logged into Bandit Level 0.
## LEVEL 0 --> LEVEL 1
Objective

Find the password stored in a file named readme.

Commands Used

ls
cat readme

Explanation

ls lists files in the directory.
cat displays the contents of a file.

Outcome

Password obtained:

ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

## LEVEL 1 --> LEVEL 2
Objective

Read a file named -.

Commands Used

cat ./-

Explanation

Files starting with - are treated as options.
Using ./ tells Linux it is a file in the current directory.

Outcome

Password obtained:

263JGJPfgU6LtdEvgfWU1XP5yac29mFx
## LEVEL 2 --> LEVEL 3
Objective

Read a file that contains spaces in its name.

Commands Used

cat ./--spaces\ in\ this\ filename--

Explanation

Spaces in filenames must be escaped using \.

Outcome

Password obtained:

MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx

## LEVEL 3 --> LEVEL 4
Objective

Find a hidden file inside the inhere directory.

Commands Used

cd inhere
ls -la
cat .hidden

Explanation

Hidden files start with a dot (.).
ls -la shows all files including hidden ones.

Outcome

Password obtained:

2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ

## LEVEL 4 --> LEVEL 5
Objective

Find the only human-readable file.

Commands Used

file ./*
cat ./-file07

Explanation

file identifies file types.
ASCII text files are human-readable.

Outcome

Password obtained:

4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw
## LEVEL 5 --> LEVEL 6
Objective

Find a file that is:

Human readable

1033 bytes

Not executable


Commands Used

find . -type f -size 1033c -readable ! -executable
cat ./maybehere07/.file2

Explanation

find filters files based on size, permissions, and type.

Outcome

Password obtained:

HWasnPhtq9AVKe0dmk45nxy20cvUa6EG
## LEVEL 6 --> LEVEL 7
Objective

Find a file owned by specific user and group.

Commands Used

find / -size 33c -user bandit7 -group bandit6 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password

Explanation

Ownership filters help locate files across the system.
Errors are hidden using 2>/dev/null.

Outcome

Password obtained:

morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj
## LEVEL 7 --> LEVEL 8
Objective

Find the password next to the word millionth.

Commands Used

grep millionth data.txt

Explanation

grep searches for a specific word in a file.

Outcome

Password obtained:

dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc

## LEVEL 8 --> LEVEL 9
Objective

Find the line that occurs only once.

Commands Used

sort data.txt | uniq -u

Explanation

sort groups identical lines.
uniq -u shows unique lines.

Outcome

Password obtained:

4CKMh1JI91bUIZZPXDqGanal4xvAg0JM

## LEVEL 9 --> LEVEL 10
Objective

Extract readable strings preceded by =.

Commands Used

strings data.txt | grep "="

Explanation

strings extracts readable text from binary files.

Outcome

Password obtained:

FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey

## LEVEL 10 --> LEVEL 11
Objective

Decode Base64 encoded data.

Commands Used

base64 -d data.txt

Explanation

Base64 is an encoding format, decoded using base64 -d.

Outcome

Password obtained:

dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr

## LEVEL 11 --> LEVEL 12
Objective

Decode ROT13 encrypted text.

Commands Used

tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt

Explanation

ROT13 rotates letters by 13 positions.

Outcome

Password obtained:

7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4

## LEVEL 12 --> LEVEL 13
Objective

Extract a repeatedly compressed file.

Commands Used

xxd -r data.txt > data.bin
file data.bin
gunzip / bunzip2 / tar -xf

Explanation

The file was compressed multiple times using different formats.

Outcome

Password obtained:

FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn

## LEVEL 13 --> LEVEL 14
Objective

Login using an SSH private key.

Commands Used

ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
cat /etc/bandit_pass/bandit14

Explanation

SSH keys allow password-less authentication.

Outcome

Password obtained:

MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS

## LEVEL 14 --> LEVEL 15
Objective

Send password through Telnet.

Commands Used

telnet localhost 30000

Explanation

Telnet sends plain text over a network connection.

Outcome

Password obtained:

8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo

## LEVEL 15 --> LEVEL 16
Objective

Send password using SSL encryption.

Commands Used

openssl s_client -connect localhost:30001 -ign_eof

Explanation

SSL encrypts communication between client and server.

Outcome

Password obtained:

kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx
## LEVEL 16 --> LEVEL 17
Objective

Find correct SSL port and retrieve SSH key.

Commands Used

nmap -p 31000-32000 localhost
openssl s_client -connect localhost:31790

Explanation

Port scanning identifies active services.

Outcome

RSA key obtained for next login.

## LEVEL 17 --> LEVEL 18
Objective

Find modified password using file comparison.

Commands Used

diff passwords.old passwords.new

Explanation

diff highlights differences between files.

Outcome

Password obtained:

x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO
## LEVEL 18 --> LEVEL 19
Objective

Bypass auto-logout SSH configuration.

Commands Used

ssh -T bandit18@bandit.labs.overthewire.org -p 2220
cat readme

Explanation

-T disables interactive shell, bypassing .bashrc.

Outcome

Password obtained:

cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8
## LEVEL 19 --> LEVEL 20
Objective

Use SUID binary to read protected file.

Commands Used

./bandit20-do cat /etc/bandit_pass/bandit20

Explanation

SUID binaries run with owner privileges.

Outcome

Password obtained:

0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO

## LEVEL 20 --> LEVEL 21
Objective

Pass password through a listening port.

Commands Used

nc -lvnp 12345
./suconnect 12345

Explanation

Netcat listens for incoming connections.

Outcome

Password obtained:

EeoULMCra2q0dSkYj561DX7s1CpBuOBt

## LEVEL 21 --> LEVEL 22
Objective

Read password written by a cron job.

Commands Used

cat /etc/cron.d/cronjob_bandit22
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv

Explanation

Cron runs automated tasks at fixed intervals.

Outcome

Password obtained:

tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q

## LEVEL 22 --> LEVEL 23
Objective

Understand cron script logic.

Commands Used

cat /usr/bin/cronjob_bandit23.sh

Explanation

Script hashes username to create temp filename.

Outcome

Password obtained:

OZf11i0IjMVN551jX3CmStKLYqjk54Ga
## LEVEL 23 --> LEVEL 24
Objective

Inject script executed by cron.

Commands Used

echo "cat /etc/bandit_pass/bandit24 > /tmp/pass" > script.sh
chmod 777 script.sh

Explanation

Cron executes scripts placed in monitored directory.

Outcome

Password obtained:

gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8
## LEVEL 24 --> LEVEL 25
Objective

Brute-force 4-digit PIN.

Commands Used

python3 script.py | nc localhost 30002

Explanation

All PIN combinations from 0000–9999 are tried.

Outcome

Password obtained:

iCi86ttT4KSNe1armKiwbQNmB3YJP3q4

## LEVEL 25 --> LEVEL 26
Objective

Escape restricted shell.

Commands Used

ssh -i bandit26.sshkey bandit26@localhost

Explanation

more command allows escape into vi editor.

Outcome

Password obtained:

s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ
## LEVEL 26 --> LEVEL 27
Objective

Use SUID executable to read password.

Commands Used

./bandit27-do cat /etc/bandit_pass/bandit27

Outcome

Password obtained:

upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB

## LEVEL 27 --> LEVEL 28
Objective

Extract password from Git repository.

Commands Used

git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cat README

Outcome

Password obtained:

Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN

## LEVEL 28 --> LEVEL 29
Objective

Find password in previous Git commit.

Commands Used

git log
git checkout <commit>

Outcome

Password obtained:

4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7

## LEVEL 29 --> LEVEL 30
Objective

Check different Git branches.

Commands Used

git branch -r
git checkout dev

Outcome

Password obtained:

qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL

## LEVEL 30 --> LEVEL 31
Objective

Find password hidden in Git tags.

Commands Used

git tag
git show secret

Outcome

Password obtained:

OoffzGDlzhAlerFJ2cAiz1D41JW1Mhmt

## LEVEL 31 --> LEVEL 32
Objective

Push file to Git repository.

Commands Used

git add key.txt
git commit -m "key"
git push

Outcome

Password obtained:

rmCBvG56y58BXzv98yZGd07ATVL5dW8y

## LEVEL 32 --> LEVEL 33
Objective

Escape uppercase shell.

Commands Used

$0
cat /etc/bandit_pass/bandit33

Explanation

$0 spawns a normal shell.

Outcome

Password obtained:

odHo63fHiFqcWWJG9rLiLDtPm45KzUKy

## LEVEL 33 --> LEVEL 34
Objective

Completion notice.

Explanation

Level 34 does not exist yet.

Outcome

🎉 Bandit Wargame Completed Successfully
