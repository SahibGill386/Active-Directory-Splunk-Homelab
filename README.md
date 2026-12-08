# Active Directory + Splunk Homelab

I set up a Windows domain and used Splunk to see if I could spot someone guessing passwords.

## What I did

1. Built a Windows Server 2022 domain controller in VirtualBox.
2. Installed Splunk Enterprise and had it read the server's local Security log.
3. Made a lot of failed logons against domain accounts, like a brute force attack would.
4. Wrote a search on Event ID 4625, which Windows logs every time a logon fails, and put it on a dashboard.

## Result

The failed logons I made showed up on the dashboard.

<img width="987" height="706" alt="Splunk dashboard 1" src="https://github.com/user-attachments/assets/e98daf04-be9d-4b3b-a1a0-4686da7b98e2" />

<img width="992" height="710" alt="Splunk dashboard 2" src="https://github.com/user-attachments/assets/853120c6-275a-4d63-b066-49fd8c35b835" />

## What I'd do next

- This only reads one server's own log. With more machines I'd use the Splunk Universal Forwarder to send logs to one place.
- Make it an alert instead of a dashboard someone has to look at.
- Add a search for password spraying, which is one password tried on a lot of accounts.
