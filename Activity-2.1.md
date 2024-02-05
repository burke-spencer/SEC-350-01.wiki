One Liners I used in this lab to ping through multiple hosts using different ways of pinging.

FPing: fping -a -g 10.0.5.2/24 2>/dev/null > sweep2.txt

NMAP: nmap -sn 10.0.5.2-50 -oG - | awk '/Up/{print $2}' > sweep3.txt

for i in {2..50}; do ping -c 1 -W 1 10.0.5.$i >/dev/null && echo "10.0.5.$i is up" >> sweep.txt; done


Don't forget that Nmap and Fping only need one '>' to output the file, kept me held up for a good hour and a half.
