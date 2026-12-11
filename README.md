# Zeus Trojan Analysis

Detection and analysis of the Zeus banking Trojan: execution in an isolated Windows 10 Enterprise virtual
machine on VirtualBox, network monitoring with Wireshark and Suricata, log correlation in Splunk, memory
forensics with Volatility 2, and a YARA rule set generated with yarGen. The work was carried out in December
2024 as a SOC diploma project, and this repository publishes the report, the rules and the configuration that
were produced during that run.

## Lab

| Component | Detail |
|---|---|
| Victim machine | Windows 10 Enterprise on Oracle VirtualBox |
| Network sensor | Suricata on 192.168.1.2, default rules plus an `emerging-all.rules` collection and one custom rule |
| Log pipeline | Splunk Universal Forwarder to a receiver at 192.168.1.9:9997, index `suricata` |
| Memory image | the class-supplied HackTheBox Proactive image, not a dump of the VirtualBox guest |
| Rule generation | yarGen 0.24.0, rule set dated 2024-12-16 |
| Other tools | Wireshark, Volatility Workbench and Volatility 2, ExifTool, Detect It Easy, VirusTotal |

The addresses above are the lab's own private addresses and are not reachable outside it. The source material
does not record the virtual machine's network adapter mode, so the report does not claim isolation evidence it
does not hold.

## Repository contents

```
docs/Zeus_Banking_Trojan_Report.pdf    the final report, 27 pages
rules/suricata/zeus.rules              the custom Suricata rule, transcribed from report page 4
rules/yara/YaraGen.yar                 five yarGen rules, generated 2024-12-16
configs/outputs.conf                   Splunk forwarder output stanza
configs/inputs.conf                    forwarder monitor for the Suricata alert log
configs/NOTES.md                       what is sanitised, and why suricata.yaml is not included
evidence/                              the source pages the report references, 15 images
README.md                              this file
```

No malware samples are published here. The five executables recovered during the run stay out of the
repository; they are described in the report and identified by hash below.

## Sample hashes

The five SHA-256 values as recorded in the report, section 8.2. They are the `hash1` metadata values that
yarGen wrote into the generated rules. Four of the five inputs to yarGen were memory-carved
ImageSectionObject images, so these values identify the carved images rather than the original dropped files.

| File | SHA-256 |
|---|---|
| ihah.exe | 3b39bfc8c57c36b359d48506f6fada498407af5fb8cc9775e9aa4bd35c064470 |
| b98679df6defbb3dc0e12463880c9dd7.exe | e1b672d536e62cf2988e1536807500a6b0ba8d0231c76f833a768375dc6aef8c |
| invoice_2318362983713_823931342io.pdf.exe | 69e966e730557fde8fd84317cdef1ece00a8bb3470c0b58f3231e170168af169 |
| vaelh.exe | a70aa9b1b476e59d41646a43ef553f671566a195ff04b5d2243fa363c562f6e0 |
| anaxu.exe | 216a3cb0d30054825e1b5decb141001c7ff20962f88e79e69c5cc7bd8324496f |

## Process chain found in memory

The `pstree` output puts three Immunity Debugger instances (PIDs 1992, 2072 and 3400) under `explorer.exe`
(PID 1752), together with the process named `b98679df6defbb3dc0e12463880c9dd7.exe` (PID 3772, created
2010-09-09 19:56:19 UTC). `ihah.exe` (PID 3276), `vaelh.exe` (PID 452), `anaxu.exe` (PID 3508) and
`nifek_locked.exe` (PID 2204) sit in the same subtree.

`connscan` recovered three connections: `svchost.exe` (PID 1084) to 65.54.81.89:80 and 207.46.21.123:80, and
`explorer.exe` (PID 1752) to 193.43.134.14:80. The first two go to Microsoft addresses with no vendor
detections; the third is the one the original analyst prioritised.

The image is the classroom-supplied HackTheBox Proactive image, a Windows 7-era 32-bit host with Parallels
Tools loaded, not the VirtualBox guest used for the network phase. The report states that rather than
presenting the two as one infection.

## Repository

https://github.com/M4l4vi/Zeus-Trojan-Analysis

