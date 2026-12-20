[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-ACL) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# Access rules and first transfer

![Access rules and first transfer](https://raw.githubusercontent.com/wiki/Erdnuss3003/helenatrix/images/en-acl.png)

**First match wins. No match means deny.** In Files, create rules from specific to general. Drag the handle to change priority. Save and reopen the page to confirm the order.

- Give each rule a purpose and enable it. Enter the source address seen by the server, not necessarily the address before NAT. A CIDR prefix covers a network.
- Choose storage, protocol and actions: download, upload, list or modify/delete. Allow or deny applies to the selected actions. An unchecked action may match a later rule.
- TFTP uses the matching rule to choose storage. Select a concrete target. For FTP, FTPS and SFTP the account root, account permissions and storage restrictions still apply.
## Acceptance test

1. Upload hello.txt to **Firmware**. Add the enabled rules shown above: **Block one device** for 192.0.2.25 first, then **Allow firmware** for 192.0.2.0/24. Select only TFTP download on both rules. Save and test from 192.0.2.26. Substitute your isolated test network for the example addresses; 192.0.2.10 is the server.

~~~bash
curl --fail --max-time 30 tftp://192.0.2.10/hello.txt -o received.txt
sha256sum hello.txt received.txt
~~~

2. Use a curl build with TFTP support. Compare the original with the downloaded file and check Transfers. Repeat from a non-matching test device: it must not receive the file. If it does, inspect broader rules and NAT.


## Exception before a subnet rule

Deny TFTP downloads from 192.0.2.25 first. Below it allow downloads from 192.0.2.0/24 on the same storage. Save and check the order. In the test network .25 must fail while .26 receives the same file. Substitute actual source addresses.

---

[File manager and storage](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Files) · [TFTP, FTP, FTPS and SFTP](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Protocols)
