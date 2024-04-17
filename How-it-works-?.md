This project contains multiple scripts achieving specific tasks.

![image](https://github.com/henrionlo/netbox-nmap-scan/assets/139378145/5c998cbd-b099-44bc-a6b1-262848591b18)

var.ini contains your Netbox URL and TOKEN.

netbox_connection.py is managing the connectivity with Netbox.

netbox_retrieve.py is gathering all your prefixes from Netbox. (Prefix, Status, Tags, Tenant)

nmap_scan_multi_dns.py is running a nmap command on all Active prefixes unless they have the tag 'Disable Automatic Scanning'

nmap_compare.py is comparing the latest two scan to check for any changes compared to last time.
If an IP is not reachable anymore it change it's status to Deprecated.
Result of the compare is then save in a separate file.

netbox_push.py is uploading the result of the compare script to Netbox.
If an IP exist it update it's status if needed.
If it doesn't exist it create it.