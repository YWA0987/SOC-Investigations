# SOC Investigations

I use simulated security operations center (SOC) cases to practice investigating alerts. Each write-up follows the evidence from the first alert to my decision, including the questions I couldn't resolve.

## [Phishing investigation · LetsDefend SOC101](Phishing-Investigation/)

**Did a workstation request the link in a suspicious email?**

My first two searches returned no matches. When I searched the raw proxy log, I found one allowed HTTP request and traced it to the Windows workstation associated with the recipient.

![Redacted proxy search showing one match for the email link and an allowed GET request from Chrome](Phishing-Investigation/Screenshots/proxy-match.png)

**Outcome** · LetsDefend confirmed the phishing alert as a true positive. The logs showed a request to the URL, but they couldn't establish who initiated it or whether the workstation was compromised.

[Read the investigation and review the evidence →](Phishing-Investigation/README.md)
