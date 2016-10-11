The script for starting the LDM at boot-time that's in the LDM package documentation is useless on a system that uses `systemd(8)` (e.g., CentOS 7). Here's a `systemd(8)` configuration-file for the LDM. Install it as file `/etc/systemd/system/ldm.service`.

    [Unit]
    Description=Unidata Local Data Manager
    After=network.target remote-fs.target nss-lookup.target
    [Service]
    Type=forking
    ExecStartPre=/home/ldm/bin/ldmadmin delqueue
    ExecStartPre=/home/ldm/bin/ldmadmin mkqueue
    ExecStart=/home/ldm/bin/ldmadmin start
    ExecStop=/home/ldm/bin/ldmadmin stop
    PIDFile=/home/ldm/ldmd.pid
    Restart=on-failure
    SuccessExitStatus=1
    User=ldm
    
    [Install]
    WantedBy=multi-user.target