# Lab 5 - TryHackMe Vulnerable Machine Walkthrough

*IKB21403 Vulnerability Analysis*

## 1. Target

- Room Name - Room 404 (Hacker Holidays 2026, Day 2), The Byte Lotus Hotel
- Room URL - https://tryhackme.com/room/hh-room404-804573bf
- Category - Web, Difficulty Very Easy, 30 points
- Target Machine IP - 10.48.150.135 on port 8080
- Attacker Machine - TryHackMe AttackBox, 10.48.164.5

The Byte Lotus is a fake hotel website. It has a hidden part running on port 8080 that is not linked anywhere on the normal site. My job was to find that hidden part and get the flag.

## 2. Methodology Used

I kept it simple and worked through it step by step.

First I scanned the machine to see what was open. Then I opened the website. After that I searched for hidden folders and found an exposed .git folder. I downloaded that folder, rebuilt the source code from it, and the flag was sitting inside one of the files.

Recon -> Nmap scan -> Gobuster for hidden folders -> exposed .git folder -> download with wget and rebuild with git -> read the flag

## 3. Steps by Steps

### Step 1 - Scan the target with Nmap

The machine did not reply to a normal ping, so I used -Pn to skip that check. I also used -p- to look at every port.

```
nmap -sV -Pn -p- 10.48.150.135
```

Two ports came back open. Port 22 for SSH and port 8080 for a web app. The web app runs on Python using Werkzeug. Port 8080 is the one I cared about.

![nmap](01-nmap-scan.png)

### Step 2 - Open the website

I opened http://10.48.150.135:8080 in the browser and the Byte Lotus hotel page loaded. The footer mentioned a staging build, which already hinted that the site might not be fully cleaned up.

![website](02-website.png)

### Step 3 - Look for hidden folders with Gobuster

```
gobuster dir -u http://10.48.150.135:8080 -w /usr/share/wordlists/dirb/common.txt
```

Gobuster found .git/HEAD with a Status 200. That means a Git folder was left behind on the live server, which should never happen.

![gobuster](03-gobuster.png)

### Step 4 - Check the .git folder in the browser

I went to http://10.48.150.135:8080/.git/ and the browser showed the whole folder listing. All the Git files were right there and open for anyone to grab.

![git listing](04-git-listing.png)

### Step 5 - Download the .git folder

```
mkdir byte-lotus
cd byte-lotus
wget -r -np -nH -R "index.html*" http://10.48.150.135:8080/.git/
```

This pulled down 46 files, around 32 KB, which was the full Git repository copied onto my machine.

![wget](05-wget-download.png)

### Step 6 - Rebuild the source code

```
git status
git log --all --oneline
git checkout .
```

The git log showed one commit called initial Byte Lotus guest platform. Running git checkout brought back the real source files, which were README.md, app.js and index.html.

![git log](06-git-log.png)
![git checkout](07-git-checkout.png)

### Step 7 - Find the flag

```
ls -la
cat README.md
```

The flag was hiding inside README.md. The file even labelled it as a staging flag that was meant to be removed before launch, but it was still sitting there.

![flag in file](08-flag-in-file.png)

## 4. Flag

```
THM{byt3_l0tus_n3v3r_f0rg3ts}
```

![flag correct](09-flag-correct.png)

## 5. Conclusion

The whole problem here was a .git folder left on a live web server with directory listing turned on. Once that is exposed, anyone can download the full source code and dig out private things like this flag. The fix is simple. Never deploy the .git folder to a live server, and turn off directory listing so the folders cannot be browsed.
