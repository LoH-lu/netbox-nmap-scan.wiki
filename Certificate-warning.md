If you get such kind of error, they can be safely ignore.
`InsecureRequestWarning: Unverified HTTPS request is being made to host 'xxxxx'. Adding certificate verification is strongly advised. See: https://urllib3.readthedocs.io/en/latest/advanced-usage.html#tls-warnings`
  `warnings.warn(`

Maybe you don't have a certificate configured on your Netbox server.
You can bypass it by adding following to netbox_retrieve.py and netbox_push.py:

`import urllib3`

`urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)`