Welcome to the ops-201d10-code-challenges wiki!

# For the Ops challenge, to find a firewall rule, or any for that matter run the following code.
- Get-NetFirewallRule | Where-Object { "*$_.DisplayName -like "File and Printer Sharing*" } | Select-Object Name, DisplayName