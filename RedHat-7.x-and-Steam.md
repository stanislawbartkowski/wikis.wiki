## Introduction
**steam** video game platform is available also for RedHat/CentOs although the officially supported distribution is Ubuntu. The *steam* can be installed using *nux-desktop* repository. More details: https://developpaper.com/how-to-install-nux-dextop-repository-on-centos/<br>
Also, Linux games should work on RedHat/Centos, particularly games supported on older, 16.04 Ubuntu distribution.
## Problem
Unfortunately, sometimes Linux games cannot launch. Unpleasent message comes up.

> cd /home/sbartkowski/.steam/steam/steamapps/common/Crusader Kings II<br>
>./ck2
```
./ck2: /lib64/libstdc++.so.6: version `GLIBCXX_3.4.20' not found (required by ./ck2)
./ck2: /lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found (required by ./ck2)
```
The reason is an old version of *libstdc++.so.6* library, perhaps the game was compiled using more current *c++* compiler. <br>

> ll /usr/lib64/libstdc++.so.6
```
lrwxrwxrwx. 1 root root 19 10-29 00:48 /usr/lib64/libstdc++.so.6 -> libstdc++.so.6.0.19
```
