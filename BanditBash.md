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
14. 

## 5 Solution
find . -ls | grep 1033

## 6 Solution
find / -user bandit7 2>/dev/null

## 7 Solution
grep -oE "millionth[[:space:]]+[^[:space:]]+" data.txt

## 8 Solution
sort data.txt | uniq -u

## 9 Solution
strings data.txt | grep "=="

## 10 Solution
strings data.txt | grep "=" or base64 -d data.txt

## 11 Solution
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt

## 12 Solution
WORKDIR=$(mktemp -d) && cd "$WORKDIR"  
nano decompress.sh  
xxd -r ~/data.txt > data  
bash decompress.sh  

## 13 Solution
cat sshkey.private  
Copy to notepad on host and save  
Use ssh -i C:\Users\james\Documents\BanditBash\Keys\sshkey.private bandit14@bandit.labs.overthewire.org  

## 14 Solution
