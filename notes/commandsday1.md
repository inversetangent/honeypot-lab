on host machine:



```bash
ssh-keygen -t ed25519 -C "cowrie-vps" -f ~/.ssh/cowrie_vps #passphrase: <redacted>
cat ~/.ssh/cowrie_vps.pub
#copy pub key
```

configuration settings for DigitalOcean Droplet:
OS: Ubuntu 24.04 (LTS) x64
Droplet Plan: Basic Shared CPU
$6.00 month option 1 vCPU - 1GB RAM - 25 GB SSD - 1000 GB Transfer 
Added pub ssh key
Networking: Public IPv4 & IPv6 
Monitoring: improved metrics and monitoring its free
Quantity 1 
droplet name cowrie-sensor 
project: Honeypot 

on host machine:
```bash
ssh -i ~/.ssh/cowrie_vps root@<droplet-ip>
apt update && apt upgrade -y
add user <user>
usermod -aG sudo <user>

rsync --archive --chown=<user>:<user> ~/.ssh /home/<user>

#open second terminal to check if user works now
ssh -i ~/.ssh/cowrie_vps <user>@<droplet-ip>
#now run whoami 
whoami #should return <user>
sudo whoami #should return root

#edit ssh config 
sudo vim /etc/ssh/ssh_config
#change port 22
#permit root login no
#password authentication
#pubkey authentication
Port 2222
PermitRootLogin no
PasswordAuthentication no 
PubKeyAuthentication yes

#firewall config 
sudo ufw allow 2222/tcp
sudo ufw allow 22/tcp
sudo uwf enable
sudo ufw status

sudo systemctl daemon-reload 
sudo systemctl restart ssh.socket
#verify socket picked up port 
sudo ss -tlnp | grep ssh
#now check to see if works
ssh -i ~/.ssh/cowrie_vps -p 2222 <user>@<droplet-ip>
sudo reboot 
sudo passwd root 
sudo ufw delete allow 22/tcp 
sudo ufw status 
#should show 2222/tcp for ipv4 and ipv6
#set root passwd
```
Could not get web console to work on digital ocean website its bricked most likely because I changed the rule permit root login and the web console is trying to login as root

Phase 1:
- non-root sudo user created 
- root login disabled 
- password authentication disabled, key-only enforced 
- SSH moved to 2222 (socket activation issue fixed)
- firewall is active, only 2222 is open
- system updated and rebooted 


```bash
sudo adduser --disabled-password --gecos "" cowrie
#make sure not sudo user 
id cowrie 
groups cowrie
sudo apt update 
sudo apt install -y git python3-venv python3-dev python3-pip libssl-dev libffi-dev build-essential libpython3-dev python3-minimal authbind
python3 --version #to satisfy cowrie requirement 
sudo su - cowrie

cd ~
git clone https://github.com/cowrie/cowrie honeypot
cd honeypot
python3 -m venv venv 
source venv/bin/activate
pip install --upgrade pip 
pip install --upgrade -r requirements.txt
pip install --upgrade -e .
#verfiy install
which cowrie
cowrie --help 
cowrie init

ls etc/ #should create cowrie.cfg
ls var/ #should create dirs lib log run 
vim etc/cowrie.cfg
#changed hostname ubuntu-app03
#under ssh changed listen_endpoints = tcp:2223:interface=0.0.0.0
#[telnet]
#enabled = true 
#listen_endpoints = tcp:2224:interface=0.0.0.0
```

next step is starting cowrie service 
```bash
cowrie start 
cowrie status 
ss -tlnp | grep -E '2223|2224'
#shows both ports and cowrie up and running 
```

open second terminal ssh into user then try to login to honeypot with this 
```bash
ssh -p 2223 root@localhost
#gave test123 password and worked 
whoami 
ls 
cat /etc/passwd 
exit
```

now back to venv terminal as cowrie check if json logging 
```bash
tail -20 var/log/cowrie/cowrie.json
#should see gross json it worked 
```
host machine
```bash
ssh -p 22 root@<droplet_ip>
#fix since it hangs

sudo ufw allow 2223/tcp
sudo ufw allow 2224/tcp
sudo ufw status 
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2223
sudo iptables -t nat -A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2224 
sudo iptables -t nat -L PREROUTING -n --line-numbers 
```

host machine 
```bash 
ssh -p 22 root@142.93.112.14
#going to say something about malicious activity 
#afterwards get rid of this 
ssh-keygen -f '$HOME/.ssh/known_hosts' -R 'droplet-ip'
#reconnect
ssh -p 22 root@<droplet-ip>
```

Dropped into shell 
```bash
whoami 
cat etc/passwd 
exit
```

Then in cowrie terminal 
```bash
tail -30 /home/cowrie/honeypot/var/log/cowrie/cowrie.json
```

persistent IP tables now in user 
```bash
sudo apt install -y iptables-persistent
#verify 
sudo cat /etc/iptables/rules.v4 
#should see REDIRECT for ports 22 and 23 
sudo vim /etc/systemd/system/cowrie.service 
[Unit]
Description=Cowrie SSH/Telnet Honeypot
After=network.target

[Service]
Type=forking
User=cowrie
Group=cowrie
WorkingDirectory=/home/cowrie/honeypot
Environment=PATH=/home/cowrie/honeypot/venv/bin
ExecStart=/home/cowrie/honeypot/venv/bin/cowrie start
ExecStop=/home/cowrie/honeypot/venv/bin/cowrie stop
PIDFile=/home/cowrie/honeypot/var/run/cowrie.pid
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
#save and exit 
sudo systemctl daemon-reload
sudo systemctl enable cowrie 
sudo systemctl status cowrie 
sudo -u cowrie bash -c 'cd /home/cowrie/honeypot && venv/bin/cowrie stop'

sudo systemctl start cowrie 
sudo systemctl status cowrie 
#check to make sure running 
ss -tlnp | grep -E '2223|2224' #quick port check 
sudo reboot 
#wait to boot in 

ssh -i ~/.ssh/cowrie_vps -p 2222 <user>@<droplet-ip>

#once in check to see if everything is working correctly 
sudo systemctl status cowrie 
sudo iptables -t nat -L PREROUTING -n --line-numbers
ss -tlnp | grep -E '2223|2224'
```

Phase 2: finished cowrie up with correct settings and can be attacked 

phase 3 creating wazuh instance 
config 
make another droplet inside of digital ocean name wazuh-manager 
2 vcpus and 4gb ram option 

```bash
ssh -i ~/.ssh/cowrie_vps/ root@<wazuh_ip>
adduser <username>
usermod -aG sudo <username>
rsync --archive --chown=<user>:<user> ~/.ssh /home/<user>
```


```bash
ssh -i ~/.ssh/cowrie_vps <username>@<wazuh_ip>

sudo apt update && sudo apt upgrade -y
sudo vim /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no 
Port 2222
PubKeyAuthentication yes 

#save and exit 
sudo systemctl daemon-reload 
sudo systemctl restart ssh.socket 

#check 
ssh -i ~/.ssh/cowrie_vps -p 2222 martymcfly2@159.132.191
sudo reboot 
```


next 
```bash
sudo ufw default deny incoming 
sudo ufw default allow outgoing 
sudo ufw allow 2222/tcp
sudo ufw enable 
sudo ufw status verbose 
ping -c 4 <10.116.0.2> #private ip they can talk to one another 

curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
sudo bash ./wazuh-install.sh -a 
#saved pw I need <redacted>
#keep pw 
#check if running 
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager 
```

next new terminal:
```bash
ssh -i ~/.ssh/cowrie_vps -p 2222 -L 8443:localhost:443 <username>@<wazuh_ip>
```

on host machine web browser go to 
https://localhost:8443 

grap wazuh ip 
```bash
ip addr show eth1
```
ssh into cowrie sensor 
```bash
ssh -i ~/.ssh/cowrie_vps -p 2222 <user>@<cowrieip>
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee -a /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo WAZUH_MANAGER='<WAZUH_MANAGER_PRIVATE_IP>' apt-get install wazuh-agent -y

#ran into issues here 
```

troubleshooting
```bash
#ufw was uninstalled due to persistent ip tables 
sudo apt update 
sudo apt install ufw -y 
sudo ufw default deny incoming 
sudo ufw default allow outgoing 
sudo ufw allow 22/tcp
sudo ufw allow 23/tcp
sudo ufw allow 2223/tcp
sudo ufw allow 2224/tcp
sudo ufw allow 2222/tcp
sudo ufw enable
sudo ufw status verbose
sudo vim /etc/ufw/before.rules
*nat
:PREROUTING ACCEPT [0:0]
-A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2223
-A PREROUTING -p tcp --dport 23 -j REDIRECT --to-port 2224
COMMIT

sudo iptable -t nat -F PREROUTING

sudo ufw disable 
sudo ufw enable 
sudo iptables -t nat -L -n -v 
sudo remove iptables-persistent netfilter-persistent -y 
sudo reboot 
#verify it all worked 

sudo ufw status verbose 
#should show all rules we just made 
sudo iptables -t nat -L -n -v 
#shows the redirects 
sudo systemctl status cowrie --no-pager 
#shows cowrie up and running 
```

next step figure out if cowrie is connected to wazuh server 
```bash
sudo tail -n 30 /var/ossec/logs/ossec.log
#looking for connected to server had issues here is troubleshooting]
#first port 1515/1514 traffic was being blocked that needs to be fixed 
#this is in wazuh manager 
ssh -i ~/.ssh/cowrie_vps -p 2222 <martymcfly2>@wazuh-manager-ip
sudo ufw allow from 10.116.0.0/20 to any port 1515 proto tcp
sudo ufw allow from 10.116.0.0/20 to any port 1514 proto tcp 
sudo ufw status verbose 

#switched back to cowrie terminal 
sudo tail -f /var/ossec/logs/ossec.log
#again more troubleshooting had agent/version mismatch 
#on cowrie-sensor 
sudo systemctl stop wazuh-agent
sudo apt-remove --purge wazuh-agent -y
sudo apt update 
sudo apt-cache madison wazuh-agent #shows version pick the correct one for no mismatch 
sudo WAZUH_MANAGER='10.116.0.3' apt-get install wazuh-agent=4.9.2-1 -y
#hold package so does not auto update and have version mismatch problem again 
sudo apt-mark hold wazuh-agent
#fix it reload 
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent 
sudo tail -f /var/ossec/logs/ossec.log 
#now we are connected 
ssh -i ~/.ssh/cowrie_vps -p 2222 -L 8443:localhost:443 <username>@<wazuh_manager_ip>
#open up https://localhost:8443
#now we done for troubleshooting now and we want to mess with agent config
sudo vim /var/ossec/etc/ossec.conf
```


Next inside ossec.conf 

```xml
<localfile>
    <log_format>json</log_format>
    <location>/home/cowrie/honeypot/var/log/cowrie/cowrie.json</location>
</localfile>
```

Now we keep going 
```bash
sudo systemctl restart wazuh-agent
#attempt ssh connection to public ip 
ssh test@142.93.112.14
#confirm in json it worked 
sudo tail -n 5 /home/cowrie/honeypot/var/log/cowrie/cowrie.json
```

Now we have some troubleshooting with wazuh interface. Our config and logcollecter was fine. We did not have archives enabled 
```bash 
sudo vim /var/ossec/etc/ossec.conf
#we want to change some xml stuff this is what specific lines should be 
```
```xml
<logall_json>yes</logall_json>
<logall>yes</logall_json>
```

```bash
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager --no-pager
#check for archives json 
sudo ls -la /var/ossec/logs/archives/
sudo grep -c "cowrie" /var/pssec/logs/archives/archives.json 
#now we need to check filebeats config to get archives shipped into opensearch 
sudo grep -A 8 "archives" /etc/filebeat/filebeat.yml
sudo vim /etc/filebeatr/filebeat.yml
```

```yaml
archives:
    enabled: true 
```

now reset 
```bash 
sudo systemctl restart filebeat 
sudo systemctl status filebeat --no-pager 
```

Now go to discover should have new index pattern wazuh archives which is what we will be looking at so far 
search in search bar data.eventid cowrie should have some hits 
now we are going to add more local rules for dashboard visualizations 
```bash 
sudo vim /var/ossec/etc/rules/local_rules.xml
```

full rule block: 
```xml
<group name="local,syslog,sshd.">
    <rule id="100100" level="3">
        <decoded_as>json</decoded_as>
        <field name="data.sensor">cowrie-sensor</field>
        <description>Cowrie honeypot event</description>
    </rule>

    <rule id="100101" level="5">
        <if_sid>100100</if_sid>
        <field name="data.eventid">cowrie.session.connect</field>
        <description>Cowrie: New connection from $(data.src_ip)</description>
    </rule>

    <rule id="100102" level="10">
        <if_sid>100100</if_sid>
        <field name="data.eventid">cowrie.login.success</field>
        <description>Cowrie: Successful honeypot login from $(data.src_ip)</description>
    </rule>

    <rule id="100103" level="5">
        <if_sid>100100</if_sid>
        <field name="data.eventid">cowrie.login.failed</field>
        <description>Cowrie: Failed login attempt from $(data.src_ip)</description>
    </rule>

    <rule id="100104" level="12">
        <if_sid>100100</if_sid>
        <field name="data.eventid">cowrie.command.input</field>
        <description>Cowrie: Command executed by attacker: $(data.input)</description>
    </rule>

    <rule id="100105" level="7">
        <if_sid>100100</if_sid>
        <field name="data.eventid">cowrie.session.file_download</field>
        <description>Cowrie: File download attempt from $(data.src_ip)</description>
    </rule>

    <rule id="100106" level="3">
        <if_sid>100100</if_sid>
        <field name="data.eventid">cowrie.session.closed</field>
        <description>Cowrie: Session closed for $(data.src_ip)</description>
    </rule>
</group>
```
Above was a broken draft of local rules. Using 'data.' causes the rules not to fire. Once removed 'data.' the rules work. 
now we run logtest 
```bash
sudo /var/ossec/bin/wazuh-logtest
#grab command we saw from attacker
sudo grep "cowrie.command.input" /var/ossec/logs/archives/archives.json | tail -1 
#paste into logtest 
#should be good now 
sudo systemctl restart wazuh-manager 

