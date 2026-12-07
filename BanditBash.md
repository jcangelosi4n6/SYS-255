1. 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
2. PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
3. 7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
4. xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
5. 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
6. pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
7. Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
8. VR1ljMayciFxbnUokuQmJFw6QC9VKtub
9. EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
10. B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
11. pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
12. GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
13. qQYQiHOBPR8zR61qxYqX45quvihF2uzk
14. aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
15. pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
16. kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
17. Use key
18. OQxXZjELndr90zuhOTDYBEomI0SZITXI
19. KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI
20. 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA

## 0 Solution
ssh -p 2220 bandit0@bandit.labs.overthewire.org  
Password is bandit  

## 0-1 Solution
Once in bandit0:  
cat readme  

## 1-2 Solution
cat ./-  

## 2-3 Solution
cat "./--spaces in this filename--"  

## 3-4 Solution
cd inhere && cat ...Hiding-From-You

## 4-5
cd inhere && file ./*  
cat ./-file07

## 5-6 Solution
find . -ls | grep 1033  
cat ./inhere/maybehere07/.file2

## 6-7 Solution
find / -user bandit7 2>/dev/null  
cat /var/lib/dpkg/info/bandit7.password

## 7-8 Solution
grep -oE "millionth[[:space:]]+[^[:space:]]+" data.txt

## 8-9 Solution
sort data.txt | uniq -u

## 9-10 Solution
strings data.txt | grep "=="

## 10-11 Solution
strings data.txt | grep "=" or base64 -d data.txt

## 11-12 Solution
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt

## 12-13 Solution
WORKDIR=$(mktemp -d) && cd "$WORKDIR"  
nano decompress.sh  
xxd -r ~/data.txt > data  
bash decompress.sh  

## 13-14 Solution
scp -O -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .

## 14-15 Solution
icacls .\sshkey.private /inheritance:r
icacls .\sshkey.private /remove "Authenticated Users"
icacls .\sshkey.private /grant:r "$($env:USERNAME):(R)"
ssh -i .\sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
cat /etc/bandit_pass/bandit14

## 15-16 Solution
While on bandit14:
cat /etc/bandit_pass/bandit14 | nc localhost 30000

## 16-17 Solution
While on bandit15:
openssl s_client -connect localhost:30001 -ign_eof  
Paste bandit15 password

## 17-18 Solution
While on bandit16:
nmap -sV -p 31000-32000 localhost *Look for ssl/unknown and use that port*
cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:<PORT> -ign_eof
icacls .\bandit17.key /inheritance:r
icacls .\bandit17.key /remove "Authenticated Users"
icacls .\bandit17.key /grant:r "$($env:USERNAME):(R)"
ssh -i .\bandit17.key -p 2220 bandit17@bandit.labs.overthewire.org

## 18-19 Solution
Once on bandit17:
diff passwords.old passwords.new

## 19-20 Solution
ssh -p 2220 bandit18@bandit.labs.overthewire.org "cat readme"

## 20-21 Solution
ls -la
./bandit20-do cat /etc/bandit_pass/bandit20
