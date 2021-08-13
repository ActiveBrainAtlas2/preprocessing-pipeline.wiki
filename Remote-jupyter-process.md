# Using ssh to start a remote jupyter notebook session    
1. Connect to the VPN with the VPN client
1. `ssh -L 8001:localhost:8888 myusername@hostname.here.com`
1. That will put you on muralis, then source that virtualenv
1. `source /usr/local/share/pipeline/bin/activate`
1. `jupyter notebook`
1. Take note of the token in the stdout that command gives you
1. Open up your macs browser to http://localhost:8001
1. It will ask you for that token, paste it in and you should be in the jupyter notebook that is accessing the workstation.