# Evidence images

One image per source page that the report reproduces, extracted from the report PDF
(`docs/Zeus_Banking_Trojan_Report.pdf`). The file name carries the report's evidence number and the page of the
2024 project report the image comes from; both are the same number in every case.

| File | What the page shows |
|---|---|
| evidence-image-01-source-page-01.png | Windows 10 Enterprise virtual machine in VirtualBox, pre-execution capture setup |
| evidence-image-03-source-page-03.png | suricata.yaml open in an editor; Wireshark view of the malformed DNS exchange with 85.114.128.127 |
| evidence-image-04-source-page-04.png | The custom IP alert rule and the Suricata service/logging configuration |
| evidence-image-05-source-page-05.png | Splunk forwarder outputs.conf and the monitored Suricata fast.log |
| evidence-image-06-source-page-06.png | Splunk receiving port 9997 and creation of the Suricata index |
| evidence-image-08-source-page-08.png | The alert list and the transition to endpoint auditing |
| evidence-image-09-source-page-09.png | Event ID 4663 and the reported temporary-directory file drop |
| evidence-image-11-source-page-11.png | Volatility pslist and pstree output |
| evidence-image-12-source-page-12.png | Process-tree analysis |
| evidence-image-13-source-page-13.png | The hash-named executable and its MD5 check |
| evidence-image-17-source-page-17.png | UPX/entropy observations and the anaxu.exe section |
| evidence-image-18-source-page-18.png | Volatility connscan/connections output and the process-attribution reasoning |
| evidence-image-21-source-page-21.png | The five-file yarGen input set and the rule-generation run |
| evidence-image-22-source-page-22.png | A generated rule and the YARA scan output |
| evidence-image-23-source-page-23.png | YARA -s output with the matched strings |

Source pages 2, 7, 10, 14, 15, 16, 19 and 20 are not reproduced in the report and have no image here.
