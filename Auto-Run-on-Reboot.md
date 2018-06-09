# Installation

First, download the binary for your operating system. Next, register a new service to run `insane-torrent` on boot

### Ubuntu

Move the binary to `/usr/local/bin/insane-torrent`


**systemd**

1. Create a new service file:

    `/usr/lib/systemd/system/insane-torrent.service`

    <pre>`[Unit]
    Description=insane-torrent

    [Service]
    WorkingDirectory=/root/
    ExecStart=/usr/local/bin/insane-torrent --port 8080 --config-path /root/insane-torrent.json --title "Insane - Torrent" --log --auth "user:password"
    Restart=always
    RestartSec=3

    [Install]
    WantedBy=multi-user.target`<pre>

* Enable the service

    `systemctl enable insane-torrent`

* Start the service

    `systemctl start insane-torrent`

* Confirm the service is running

    `systemctl status insane-torrent`

## CentOS

* Run on Reboot

    `chmod +x /etc/rc.d/rc.local`

    `echo /usr/local/bin/insane-torrent --port 8080 --config-path /root/insane-torrent.json --title "Insane - Torrent" --log --auth "user:password" >>chmod +x /etc/rc.d/rc.local`

* shutdown insane-torrent(insane-torrent need running)

    `eval $(ps -ef | grep insane-torrent | grep -v grep | awk '{print "kill "}')`

* check insane-torrent status

    `ps -ef | grep 'insane-torrent' | grep -v 'grep' | awk '{print }'`

if have result ,service is running

* Debian like CentOS set

_Documentation not written - please contribute!_