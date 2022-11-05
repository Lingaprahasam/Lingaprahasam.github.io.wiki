Welcome to the Lingaprahasam.github.io wiki!

# WSL2 with VNC VIEWER

To know local linux host port
In linux terminal type command `ifconfig`  

`eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet **172.18.49.234**  netmask 255.255.240.0  broadcast 172.18.63.255
        inet6 fe80::215:5dff:feb9:a550  prefixlen 64  scopeid 0x20<link>
        ether 00:15:5d:b9:a5:50  txqueuelen 1000  (Ethernet)
        RX packets 134349  bytes 131329137 (131.3 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 13425  bytes 2365642 (2.3 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 738446  bytes 662227918 (662.2 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 738446  bytes 662227918 (662.2 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0`


and then type command `netstat -lntp`  

`rosadmin@SE-L-7335821:~$ netstat -lntp
(Not all processes could be identified, non-owned process info
 will not be shown, you would have to be root to see it all.)
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 127.0.0.1:**5909**          0.0.0.0:*               LISTEN      28914/Xtigervnc
tcp        0      0 127.0.0.1:5910          0.0.0.0:*               LISTEN      30496/Xtigervnc
tcp        0      0 127.0.0.1:5911          0.0.0.0:*               LISTEN      31019/Xtigervnc
tcp        0      0 127.0.0.1:36023         0.0.0.0:*               LISTEN      24460/node
tcp        0      0 127.0.0.1:34593         0.0.0.0:*               LISTEN      24277/node
tcp6       0      0 ::1:5909                :::*                    LISTEN      28914/Xtigervnc
tcp6       0      0 ::1:5910                :::*                    LISTEN      30496/Xtigervnc
tcp6       0      0 ::1:5911                :::*                    LISTEN      31019/Xtigervnc`

The IP address from the above and the first port number highlighted can be used. But this is not working.

Sometime with VNC viewer `127.0.0.1:5910` works well.