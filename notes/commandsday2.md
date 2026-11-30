
```bash
#cowrie-sensor ssh
ssh -i ~/.ssh/cowrie_vps -p 2222 martymcfly@142.93.112.14
#wazuh-manager ssh
ssh -i ~/.ssh/cowrie_vps -p 2222 martymcfly2@<wazuh-manager-ip>
#dashboard tunnel 
ssh -i ~/.ssh/cowrie_vps -p 2222 martymcfly2@<wazuh-manager-ip> -L 8443:localhost:443
#search https://localhost:8443

#rule debugging
# Check for rule-load errors
sudo tail -n 100 /var/ossec/logs/ossec.log | grep -i -E "rule|error|local_rules"
sudo grep -i "local_rules\|1226\|1225\|rules_config" /var/ossec/logs/ossec.log

# Confirm manager restart / rule reload status
sudo systemctl status wazuh-manager --no-pager
sudo grep "Started" /var/ossec/logs/ossec.log | tail -5

# Check rule file edit time vs last restart
sudo ls -la --time-style=full-iso /var/ossec/etc/rules/local_rules.xml

# Dry-run validate rules/config
sudo /var/ossec/bin/wazuh-analysisd -t

# Confirm alerts pipeline is healthy at all
sudo tail -n 20 /var/ossec/logs/alerts/alerts.json

# Confirm Cowrie events are actually in the archive
sudo grep -c '"sensor":"cowrie' /var/ossec/logs/archives/archives.json

# Pull one real Cowrie event, pretty-printed, to inspect field structure
sudo grep '"sensor":"cowrie' /var/ossec/logs/archives/archives.json | tail -n 1 | python3 -m json.tool

# Confirm rule includes are wired into ossec.conf
sudo grep -n "rules" /var/ossec/etc/ossec.conf
sudo sed -n '258,275p' /var/ossec/etc/ossec.conf

# Confirm no duplicate/conflicting rule file elsewhere
sudo find /var/ossec -iname "local_rules.xml" 2>/dev/null

# Test a rule against a specific raw event
sudo /var/ossec/bin/wazuh-logtest
# (paste raw JSON event when prompted)
# View the rule file
sudo cat /var/ossec/etc/rules/local_rules.xml

# THE FIX: rules used data.eventid / data.sensor, but the json decoder
# exposes Cowrie fields flat (eventid, sensor) — not nested under data.
sudo sed -i 's/data\.sensor/sensor/g; s/data\.eventid/eventid/g' /var/ossec/etc/rules/local_rules.xml

# Confirm the fix applied correctly
sudo cat /var/ossec/etc/rules/local_rules.xml | grep field

# Re-validate and restart
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
# Watch for custom rule IDs (100100-100119) firing in real time
sudo tail -f /var/ossec/logs/alerts/alerts.json | grep -E '"id":"1001(0[0-9]|1[0-9])"'
```

Then go to your wazuh dashboard check alerts make sure they are firing go to visulations create them and boom you have a dashboard. 
Dashboard field gotcha: after custom fields start indexing, you may need to manually refresh the index pattern's field list (Stack Management → Index Patterns → refresh icon) before they show up as selectable options in Visualize.

