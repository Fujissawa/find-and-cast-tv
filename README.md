# find-and-cast-tv

<p align="center">
<img src=/assets/nmap.jpg alt="Centered image" width="500">
</p>

> If you want to display a Youtube video or a random image in a TV, you can try this repo.

-----

### Prerequisites

- Linux
- Nmap
- A TV with Google Cast built in, or a Chromecast
- uvx
-----

Use this command to display your network IP:

     ~$ ip route | grep default

When you use nmap, you'll see different IP addresses. Probably there are some interesting tools that will help you to find the TV address easier, but I tested each one.

     ~$ nmap -sn 000.000.00.0/24 

"ufx" means uncomplicated firewall. This prompt is allowing your TV to access my image file.
 
                               1. PC → TV:   
                               2. TV → PC:  

     ~$ tv=000.000.0.000
     ~$ cp ~/ピクチャ/スクリーンショット/lol.png /tmp/lol.png
     ~$ sudo ufw allow from $tv to any port 45000:47000 proto tcp
        Rule added

This prompt will display the image on your TV.

     ~$ uvx catt -d $tv cast /tmp/image.png
     Casting local file /tmp/image.png...
     Showing "image" on "Smart TV Pro"...
     Serving local file(s).
     000.000.0.000 - - [28/Dec/2026 01:37:10] "GET /?loaded_from_catt HTTP/1.1" 200 - image/png - 175.97 KB

Don't forget to delete the ufw rule.

     ~$ sudo ufw status numbered
     ~$ sudo ufw delete 1
