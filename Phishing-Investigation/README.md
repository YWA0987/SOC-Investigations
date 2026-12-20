[← SOC Investigations](../README.md)

# Tracing a phishing link from email to endpoint

**LetsDefend SOC simulation** · SOC101 – Phishing Mail Detected · Exchange event 87 · Medium severity

I found one allowed request to the link in a suspicious email and traced it to the recipient's Windows 10 workstation. I contained the host in the simulation and closed the alert as a **true positive**. Whether the workstation was compromised remained an open question.

## What made the email suspicious?

The Exchange alert showed that the email security device allowed the message. The subject promised something for the recipient's phone, but the message never clearly identified the product. It pointed to an unfamiliar HTTP address. I saw no attachment or direct request for credentials, and full authentication headers were unavailable.

![Exchange alert for event 87 showing the subject and an Allowed device action](Screenshots/exchange-alert.png)

I checked the sender's mail server IP and the link through reputation services without opening the site.

| Source | What I found | How I interpreted it |
| --- | --- | --- |
| AbuseIPDB | 1,329 historical reports from 289 reporters, with 0% abuse confidence and no reports in the preceding 60 days | Reports spanned dates before and after the simulated event. That history alone couldn't establish that this message was malicious. |
| VirusTotal | 0 of 93 vendors marked the URL malicious. Two flagged it as suspicious. | The December 2026 lookup couldn't tell me what the page served in April 2021. |

I suspected the link was malicious, with moderate confidence. The next question was whether a workstation had actually requested it.

![VirusTotal results showing zero malicious detections and two suspicious classifications](Screenshots/url-reputation.png)

## How I found the request

Searching for the domain in `Type` and `Destination Address` returned zero results. Neither field contained the URL. Searching `Raw Log` for the same domain returned one proxy event.

| April 4, 2021 | Source | Observation |
| --- | --- | --- |
| 16:00:15 | Email Security | Email Security logged the message to the recipient. |
| 16:10:10 | Proxy | The proxy allowed an HTTP GET from `chrome.exe` to the same URL over TCP port 80. |

The displayed times are **9 minutes and 55 seconds apart**. Neither view labeled its time zone, so I kept the separate alert timestamp out of this comparison.

![One proxy event showing the timestamp, Chrome process, Allowed action and GET method](Screenshots/proxy-match.png)

I matched the proxy's source IP to a Windows 10 workstation in Endpoint Security. That connected the request to the recipient's device. It didn't tell me whether the recipient deliberately clicked the link.

## What happened on the workstation?

I reviewed **16 process records**. Chrome appeared in the list, but the records lacked event times, process IDs, parent processes and command lines. I couldn't tie another process to the request or show what ran afterward.

![Excerpt of the 16 process records with Chrome listed and key process details missing](Screenshots/process-records.png)

Browser and terminal histories were empty. Filtering the endpoint's network records by destination IP also returned no matches. Those gaps left me unable to confirm a download, malware execution, credential theft or wider impact.

## Response and closure

**Actions I took in LetsDefend**

- Enabled containment on the workstation.
- Recorded five artifacts. I treated the internal IP as an identifier for the affected device. The other four were the sender address, mail server IP, URL and external destination IP.
- Submitted an analyst note and closed the alert as a true positive.

![Endpoint Security showing Host Contained in the simulation](Screenshots/host-contained.png)

**Recommendations only** · I recommended quarantining the email, restricting access to the URL, notifying the user and escalating to a Tier 2 analyst for forensic review.

LetsDefend confirmed the verdict and showed a playbook score of 20 (100%) for this case.

![Closed alert for event 87 showing True Positive and the playbook score](Screenshots/case-closure.png)

---

*Screenshots are excerpts from the simulation and reputation checks. I omitted or masked addresses, the suspicious URL and identifying details.*
