```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```
Bandit Passwords
```bash
0
```

## Level-0 ##
```bash
ls
```
```bash
cat readme
```

## Level-1 ##

```bash
ls
```
```bash
cat ./-
```

## Level-2 ##

```bash
ls -la
```
```bash
cat ./'--spaces in this filename--'
 ```

## Level-3 ##

```bash
ls -la
```
```bash
cd inhere
```
```bash
cat ...Hiding-From-You
```

## Level-4 ##

```bash
ls -la
```
```bash
cd inhere
```
```bash
ls -la
```
```bash
file ./*       (it will show which file in has data ASCII text)
```
```bash
cat ./-file07
```

## Level-5 ##

```bash
ls -la
```
```bash
cd inhere
```
```bash
ls -la
```
```bash
find -readable -size 1033c ! -executable
```
```bash
cat ./maybehere07/.file2
```

## Level-6 ##

```bash
ls -la
```
```bash
find / -user bandit7 -group bandit6 -size 33c
```
```bash
cat /var/lib/dpkg/info/bandit7.password
```

## Level-7 ##

```bash
ls -la
```
```bash
cat data.txt        (its a big file so use grep certain word)
```
```bash
ctrl+c
```
```bash
cat data.txt | grep millionth
```

## Level-8 ##

```bash
ls -la
```
```bash
cat data.txt            (its also big file but you can use command sort)
```
```bash
whatis sort
```
```bash
sort data.txt | uniq -u
```

## Level-9 ##

```bash
ls -la
```
```bash
cat data.txt
```
```bash
strings data.txt
```

## Level-10 ##

```bash
ls -la
```
```bash
cat data.txt
```
(This is base64 encode you can decode by cyber chef)

```bash
echo "VGhlIHBhc3N3b3JkIGlzIHBZZk9ZNkh3VXNEajVyTDlVdnloVTdNQ212OHZONVJvCg==" | base64 -d     
```

## Level-11 ##

```bash
ls -la
```
```bash
cat data.txt
```

(This is rot13 chipper you can decode by cyber chef and also use rot13 online decoder Tool)

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m' 
```

## Level-12 ##

```bash
ls -la
```
```bash
cd /tmp
```
```bash
mkdir level12
```
```bash
cp ~/data.txt .
```
```bash
cat data.txt | head 10
```
```bash
xxd -r data.txt n1
```
```bash
ls
```
```bash
file n1
```
```bash
mv n1 n1.gz
```
```bash
gzip -d n1.gz
```
```bash
ls
```
```bash
file n1
```
```bash
mv n1 n1.bz2
```
```bash
bzip2 -d n1.bz2
```
```bash
ls
```
```bash
file n1
```
```bash
mv n1 n1.gz
```
```bash
gzip -d n1.gz
```
```bash
ls
```
```bash
file n1
```
```bash
mv n1 n1.tar
```
```bash
tar -xf n1.tar
```
```bash
ls
```
```bash
file data5.bin
```
```bash
tar -xf data5.bin
```
```bash
ls
```
```bash
file data6.bin
```
```bash
bzip2 -d data6.bin
```
```bash
ls
```
```bash
file data6.bin.out
```
```bash
tar -xf data6.bin.out
```
```bash
ls
```
```bash
file data8.bin
```
```bash
gzip -d data8.bin
```
```bash
ls
```
```bash
mv data8.bin data8.gz
```
```bash
gzip -d data8.gz
```
```bash
ls
```
```bash
cat data8
```


## Level 13 ##

```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .
```
```bash
FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn
```
```bash
chmod 600 sshkey.private
```
```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

## or ##

```bash
ls
```
```bash
cat sshkey.private
```
```bash
nano id_rsa
```
```bash
chmod 600 id_rsa
```
```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```
(last 3 command will run on local machine)


## Level-14 ##

```bash
cat /etc/bandit_pass/bandit14 | nc localhost 30000
```
One Command is Enough For This Level


## Level-15 ##

```bash
openssl s_client -connect localhost:30001
```
```bash
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7             (previous passwords)
```


## Level-16 ##

```bash
nmap -sV -T4 -p 31000-32000 localhost (This command will be execute in bandit website page.)
```

(This command will show RSA PRIVATE KEY then you will copy RSA PRIVATE KEY then you will go to nano vim or mousepad editor create a file and save the RSA PRIVATE KEY then you will permission the file.Permission and others work will be execute in your local machine terminal.)


```bash
echo 'kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx' | openssl s_client -quiet -connect localhost:31790
```
```bash
chmod 600 sshkey.txt
```
```bash
ssh -i ssh1.txt bandit17@bandit.labs.overthewire.org -p 2220
```

(When you run this command you could login bandit17)

```bash
ssh bandit17@bandit.labs.overthewire.org -p 2220 -i ssh.txt
```

When you run this command then you will get a output

```bash
cat /etc/bandit_pass/bandit17          
```
```bash
output
bwhen youn run ls command you could saw passwords.new and passwords.old.then if run diff command you also again you could saw two passwords.One passwords is correct for going next level.Then copy the wwrite password and go to the your local machine's terminal and type {sshandit18@bandit.labs.overthewire.org -p 2220} and then press copying passwords and you could saw as a result.
Byebye !
Connection to bandit.labs.overthewire.org closed.
And then again you will type {ssh bandit18@bandit.labs.overthewire.org -p 2220 "ls" }.Then again type copying password and as a resul you cold saw "readme" and then again type
{ssh bandit18@bandit.labs.overthewire.org -p 2220 'cat readme'}. All work will be execute in local machine terminal without  this command (diff passwords.new and passwords.old).
Within the whole work bandit level 17 and bandit level 18 will be complete.
```


## Level-19 ##

```bash
./bandit20-do cat /etc/bandit_pass/bandit20   
```
```bash
ls (suconnect)
```
```bash
netstat -tulpn
```
```bash
echo '0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO' | nc -lvnp 1234 &
```
```bash
netstat -tulpn   (When echo command is running)
```


## Level-20 ##

```bash
./suconnect 1234                         
```
```bash
ls /etc/cron.d/
```
```bash
cat /etc/cron.d/cronjob_bandit22
```
```bash
cat /usr/bin/cronjob_bandit22.sh
```
```bash
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv   
```


## Level-21 ##

```bash
ls /etc/cron.d/
```
```bash
cat /etc/cron.d/cronjob_bandit23
```
```bash
cat /usr/bin/cronjob_bandit23.sh
```
```bash
echo 'I am user bandit23' | md5sum
```
```bash
cat /tmp/.............                      
```


## Level-22 ##

```bash
ls /etc/cron.d/
```
```bash
cat /etc/cron.d/cronjob_bandit24
```
```bash
cat /usr/bin/cronjob_bandit24.sh
```
```bash
cd /var/spool/bandit24/foo
```
```bash
echo "cat /etc/bandit_pass/bandit24 > /tmp/syful_test.txt" > syful.sh
```
```bash
ls syful.sh
```
```bash
cat /tmp/syful_test.txt                   
```


## Level-23 ##

```bash
mkdir /tmp/minto004
```
```bash
cd /tmp/minto004
```
```bash
nano brute_force004.sh
```
```bash
#!/bin/bash
passwords=previous password
for pincode in {0000..9999}; do

	echo "$passwords $pincode"
done | nc localhost 30002 | grep -v "wrong"
```
```bash
chmod 777 brute_force004.sh
```
```bash
./brute_force004.sh
```


 ## Level-24 ##

```bash
scp -P 2220 bandit25@bandit.labs.overthewire.org:/home/bandit25/bandit26.sshkey ./bandit26_key_file
```
```bash
chmod 600 bandit26_key_file
```
```bash
ssh -i bandit26_key_file bandit26@bandit.labs.overthewire.org -p 2220
```
(close the terminal for --more-- command)

vi type and go to the vim editor and make shell

```bash
vim
```
```bash
:set shell=/bin/bash   (type Enter)

:shell                  (type Enter)
```
```bash
cat /etc/bandit_pass/bandit26
```


## Level-25 ##

```bash
solve the 26 here when you connect 26 collect password for 27 then connect 27 otherwise 26 is not connectable directly.
```


## Level-26 ##

```bash
./bandit27-do cat /etc/bandit_pass/bandit27   
```
```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```
```bash
previous passwords upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB
```
```bash
ls
```
```bash
find repo
```
```bash
ls
```
```bash
README
```
```bash
cat README
```


## Level-27 ##


work will be execute in local terminal in your machine  
(cat /etc/bandit_pass/bandit28) (this command use bandit websit)  if current passwords is no working then run this command and show passwords will be accepted.

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
```
```bash
previous passwords
```
```bash
ls
```
```bash
find repo
```
```bash
ls
```
```bash
README.md
```
```bash
cat README.md
```
```bash
git log
```
```bash
git show commit 3
```
```bash
git show commit 2
```
```bash
git show commit 1
```
```bash
then show passwords
```

All work will be execute in your local machine terminal 


## Level-28 ##

(cat /etc/bandit_pass/bandit29) (this command use bandit websit)  if current passwords is no working then run this command and show passwords will be accepted.

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
```
```bash
previous passwords
```
```bash
ls
```
```bash
find repo
```
```bash
ls
```
```bash
README.md
```
```bash
cat README.md
```
```bash
git branch
```
```bash
git branch -a
```
```bash
git checkout dev
```
```bash
git branch -a
```
```bash
cat README.md
```
```bash
then show passwords
```


## Level-29 ##

All work will be execute in your local machine terminal 

(cat /etc/bandit_pass/bandit29) (this command use bandit websit)  if current passwords is no working then run this command and show passwords will be accepted.

```bash
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
```
```bash
previous passwords
```
```bash
ls
```
```bash
find repo
```
```bash
ls
```
```bash
README.md
```
```bash
cat README.md
```
```bash
git tag
```
```bash
git show secret
```
```bash
then show passwords
```

## Level-30 ##

All work will be execute in your local machine terminal 
