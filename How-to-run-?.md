This application imports the following modules.

`import csv`
`import pynetbox`
`import configparser`
`import tqdm`
`import requests`
`import datetime`
`import subprocess`
`import os`
`import concurrent.futures`

You'll need the minimum tested Python version `3.12.2`.
It can be run on Windows or Linux. (both OS tested fine)

You need as well to install nmap on you system (Windows or Linux)

It is better to run it on a server separated from Netbox, this server will need full access to your network (or minimum PING + DNS).

In the var.ini, specify your Netbox URL (ex. http(s)://x.x.x.x/ or http(s)://netbox.domain/) and your API token generated from Netbox.

If you want the scan to run regularly (or once), you'll need to run it from the bellow order:
1. netbox_retrieve.py
2. nmap_scan_multi_dns.py
3. nmap_compare.py
4. netbox_push.py

Make sure your cronjob (or equivalent) wait for the precedent script to finish before starting.

In your Netbox instance:
Create a new tag 'Disable Automatic Scanning'

![image](https://github.com/LoH-lu/netbox-nmap-scan/assets/139378145/4054d711-b701-473d-9fe0-8c11f956d85e)

Create as well the tag 'autoscan', this will allow you to quickly know which IP Addresses has been added by the script.

![image](https://github.com/LoH-lu/netbox-nmap-scan/assets/139378145/61f4842a-b2e3-4f0b-a95e-99900f2c32af)

Create a Custom Fields in Customization for the 'scantime', this way you can quickly know when was the last time your IP Address has been reachable.
![image](https://github.com/LoH-lu/netbox-nmap-scan/assets/139378145/0d37545a-9a6e-47b7-9def-8e0a94b611d1)
![image](https://github.com/LoH-lu/netbox-nmap-scan/assets/139378145/804af81f-d82b-4cb2-9e65-407e4bce6029)
![image](https://github.com/LoH-lu/netbox-nmap-scan/assets/139378145/71565431-94d6-42f3-99d6-afea252c67cb)
