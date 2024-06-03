# HTB Photon Lockdown Write-up

## Overview

* Creator: 41fr3d0
* Category: Hardware
* Difficaulty: Very Easy
* Challenge Description:
> We've located the adversary's location and must now secure access to their Optical Network Terminal to disable their internet connection. Fortunately, we've obtained a copy of the device's firmware, which is suspected to contain hardcoded credentials. Can you extract the password from it?
* Tools Used: bash

## Walk Through

1) Download the associated files
2) Extract to a known location, I used /tmp/ONT/
3) There are 3 files, fwu_ver, hw_ver, and rootfs.
4) I ran file [filename] to verify the type of files we are working with.
5) Note that *_ver are just plain ASCII text files with both Hardware and Firmware versions. Nothing major to note here.
6) The third file however is not a file, it is a file system image.
7) This fs image can be mounted in a tempoarry directory where it can be reviewed.
8) Once it is mounted, we can start peaking in at it using 'ls -al -R' to recursevly list all files (hidden and otherwise).  
```
    .:
    total 0
    drwxrwxr-x 14 root root  257 Aug  9  2022 .
    drwxrwxrwt  1 root root 1428 Jun  3 11:13 ..
    drwxrwxr-x  3 root root 3225 Aug  9  2022 bin
    lrwxrwxrwx  1 root root   13 Aug  9  2022 config -> ./var/config/
    drwxrwxr-x  2 root root 3091 Aug  9  2022 dev
    drwxrwxr-x  7 root root  926 Oct  1  2023 etc
    drwxrwxr-x  3 root root   31 Oct  1  2023 home
    drwxrwxr-x  2 root root    3 Oct  1  2023 image
    drwxrwxr-x  6 root root 2580 Aug  9  2022 lib
    -rw-rw-r--  1 root root    0 Aug  9  2022 .lstripped
    lrwxrwxrwx  1 root root    8 Aug  9  2022 mnt -> /var/mnt
    drwxrwxr-x  2 root root    3 Aug  9  2022 overlay
    drwxrwxr-x  2 root root    3 Aug  9  2022 proc
    drwxrwxr-x  2 root root    3 Aug  9  2022 run
    lrwxrwxrwx  1 root root    4 Aug  9  2022 sbin -> /bin
    drwxrwxr-x  2 root root    3 Aug  9  2022 sys
    lrwxrwxrwx  1 root root    8 Aug  9  2022 tmp -> /var/tmp
    drwxrwxr-x  3 root root   28 Aug  9  2022 usr
    drwxrwxr-x  2 root root    3 Aug  9  2022 var

    ./bin:
    total 19198
    drwxrwxr-x  3 root root    3225 Aug  9  2022 .
    drwxrwxr-x 14 root root     257 Aug  9  2022 ..
    -rwxrwxr-x  1 root root   12120 Aug  9  2022 11N_UDPserver
    lrwxrwxrwx  1 root root       7 Aug  9  2022 adduser -> busybox
    -rwxrwxr-x  1 root root   13896 Aug  9  2022 aipc_util
    lrwxrwxrwx  1 root root       7 Aug  9  2022 app -> Upgrade
    -rwxrwxr-x  1 root root     565 Aug  9  2022 app_wait
    lrwxrwxrwx  1 root root       7 Aug  9  2022 ar -> busybox
    -rwxrwxr-x  1 root root   21512 Aug  9  2022 arp
    lrwxrwxrwx  1 root root       7 Aug  9  2022 ash -> busybox
    -rwxrwxr-x  1 root root  124648 Aug  9  2022 auth
    lrwxrwxrwx  1 root root       7 Aug  9  2022 awk -> busybox
    -rwxrwxr-x  1 root root   55328 Aug  9  2022 axel
    drwxrwxr-x  2 root root      53 Aug  9  2022 backend
    lrwxrwxrwx  1 root root       7 Aug  9  2022 basename -> busybox
    lrwxrwxrwx  1 root root       7 Aug  9  2022 bash -> busybox
    lrwxrwxrwx  1 root root       7 Aug  9  2022 blkid -> busybox
    -rwxrwxr-x  1 root root   92248 Aug  9  2022 blkid2
    -rwxrwxr-x  1 root root  594832 Aug  9  2022 boa
    lrwxrwxrwx  1 root root       7 Aug  9  2022 boot -> Upgrade
    -rwxrwxr-x  1 root root   22540 Aug  9  2022 brctl
    -rwxrwxr-x  1 root root   66292 Aug  9  2022 bridge
    -rwxrwxr-x  1 root root  507180 Aug  9  2022 busybox
    lrwxrwxrwx  1 root root       7 Aug  9  2022 bzip2 -> busybox
    lrwxrwxrwx  1 root root       7 Aug  9  2022 cat -> busybox
    lrwxrwxrwx  1 root root       7 Aug  9  2022 cfgc -> Upgrade
    lrwxrwxrwx  1 root root       7 Aug  9  2022 checkcfgc -> Upgrade
    lrwxrwxrwx  1 root root       7 Aug  9  2022 checklogo -> Upgrade
   
   ...truncated...
```
9) Note that we have a number of files, symbolic links (which are broken of course).
10) Now is the work of digging through the files looking for credentials that are to be 'hard coded'.  So many files, so little time.
11) We could go file by file and open each one then read line by line, but wait...there is a better way.
12) There are other tools at our disposal to help this process, bash scripting, python, etc...
13) Using a simple command and pipe from the root of the mounted image...
```
    $cat * */* | grep <keyword>
```
14) This will read each file, and search it for lines with the keyword selected. But it will also hang on the symbolic links, and files that are not grepable...
15) So in an effort to find it I am going to run this a bit different.
16) Runing the same command above for each directory...
17) Reviewing the recurseive list of files for each direcotry, '/etc' looks to be interesting.
18) Now using the following command returned some interesting output, but not what were looking for:
```
    $cat * | grep "password"
    cat: config: No such file or directory
    cat: cups: Is a directory
    cat: default: Is a directory
    <Value Name="CWMP_ACS_PASSWORD" Value="password"/>
    cat: group: No such file or directory
    cat: init.d: Is a directory
    cat: modules-load.d: Is a directory
    cat: passwd: No such file or directory
    cat: ppp: No such file or directory
    cat: resolv.conf: No such file or directory
    cat: samba: No such file or directory
    cat: scripts: Is a directory
    cat: TZ: No such file or directory
    grep: (standard input): binary file matches
```
19) Lets try all caps, we know how some configurations can be all caps:
```
    $cat * | grep "PASSWORD"
    cat: config: No such file or directory
    cat: cups: Is a directory
    cat: default: Is a directory
    <Value Name="USER_PASSWORD" Value="user"/>
    <Value Name="RS_PASSWORD" Value=""/>
    <Value Name="ACCOUNT_RS_PASSWORD" Value=""/>
    <Value Name="WLAN1_RS_PASSWORD" Value=""/>
    <Value Name="WLAN1_ACCOUNT_RS_PASSWORD" Value=""/>
    <Value Name="SUSER_PASSWORD" Value="HTB{REDACTED}"/>
    <Value Name="CWMP_ACS_PASSWORD" Value="password"/>
    <Value Name="CWMP_CONREQ_PASSWORD" Value=""/>
    <Value Name="CWMP_CERT_PASSWORD" Value="client"/>
    cat: group: No such file or directory
    cat: init.d: Is a directory
    cat: modules-load.d: Is a directory
    cat: passwd: No such file or directory
    cat: ppp: No such file or directory
    cat: resolv.conf: No such file or directory
    cat: samba: No such file or directory
    cat: scripts: Is a directory
    cat: TZ: No such file or directory
```
20) And there we have it, redacted none the lesss:
```
    <Value Name="SUSER_PASSWORD" Value="HTB{REDACTED}"/>
```