# Configuration notes

## What is here

- `outputs.conf` - the forwarder output stanza, transcribed from page 5 of the 2024 report.
- `inputs.conf` - the file monitor for the Suricata alert log, transcribed from page 5.

Both were read off the report page character for character. They are published as the
report records them, not as they were exported from the machine.

## What was removed before publishing

Nothing had to be stripped from these two files: they contain only the lab's own private
addresses (192.168.1.9) and the local Suricata install path. No API keys, no passwords, no
Splunk tokens, no public hostnames or addresses.

## What is not here

`suricata.yaml` is missing on purpose. The 2024 report shows the file open in an editor on
page 3, but the rule path, HOME_NET value and logging block are not legible at the
resolution of the supplied PDF, so no snippet could be transcribed from it. Publishing a
plausible-looking configuration would be inventing a value that was never recorded.

What the report does establish about the sensor, from page 4:

- the configuration file used was `suricata.yaml`
- the capture interface address was 192.168.1.2
- the log directory was `log`
- Suricata was installed as a Windows service
- the default rule files were uncommented and an `emerging-all.rules` collection was added
  (page 3)

The start-up command, transcribed from page 4:

```
\suricata.exe -c suricata.yaml -i 192.168.1.2 -l log --service-install
```

To add a real `suricata.yaml` example, paste the sensor's own file with the rule path,
HOME_NET and logging sections intact.
