# find-and-cast-tv

     ~$ ip route | grep default
     ~$ nmap -sn 192.168.3.1/24 
     ~$ tv=192.168.3.126
     ~$ cp ~/ピクチャ/スクリーンショット/lol.png /tmp/lol.png
     
     ~$ sudo ufw allow from $tv to any port 45000:47000 proto tcp
     Rule added
     
     ~$ uvx catt -d $tv cast /tmp/lol.png
     Casting local file /tmp/lol.png...
     Showing "lol" on "Smart TV Pro"...
     Serving local file(s).
     192.000.0.000 - - [28/Dec/2026 01:37:10] "GET /?loaded_from_catt HTTP/1.1" 200 - image/png - 175.97 KB
     
     ~$ sudo ufw status numbered

     ~$ sudo ufw delete 1
