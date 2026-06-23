# Phishing Alert Investigation - SOC Analyst Practice (LetsDefend)

I wanted hands-on practice with the actual SOC analyst workflow for triaging a phishing alert, so I worked through a simulated incident on LetsDefend's SOC Practice platform.

## What this covers

- Investigating a phishing alert end-to-end, from initial detection to written analysis
- Identifying social engineering and typosquatting indicators in a malicious email
- Using log analysis to determine if a malicious payload was actually executed
- Documenting artifacts and writing an analyst note, the way a real incident would be closed out

## Tools

- LetsDefend SOC Practice Platform (Monitoring, Log Management, Case Management, Email Security)

## The incident

**Alert:** SOC282 - Phishing Alert - Deceptive Mail Detected (EventID 257)

- **From:** free@coffeeshooop.com (note the extra "o" — typosquatting a legitimate-looking coffee brand)
- **To:** Felix@letsdefend.io
- **Subject:** "Free Coffee Voucher"
- **Device Action:** Allowed (email reached the inbox)

## How I investigated it

**1. Reviewed the alert details**

Pulled the alert from the Main Channel and moved it into the Investigation Channel. The sender domain immediately stood out as suspicious — it's a near-identical copy of a real domain, a classic typosquatting technique used to build false trust.

**2. Checked the email body**

Found a "Redeem Now" button in the email linking to a `free-coffee.zip` file hosted on an AWS S3 bucket (`files-ld.s3.us-east-2.amazonaws.com`). A zip file delivered through a fake reward is a common way to get a victim to download and run malware without realizing it.

**3. Checked whether anyone actually opened it**

Instead of assuming the worst, I searched Log Management for any network connections to that S3 domain to see if the malicious file was actually downloaded or executed by any host on the network. The search came back empty — no host had reached out to that domain.

**4. Documented artifacts**

Logged both indicators as artifacts in the case:
- `free@coffeeshooop.com` — phishing sender domain
- `files-ld.s3.us-east-2.amazonaws.com` — malicious file hosting domain

**5. Wrote up the analysis**

Summarized the incident, what I checked, what I found (or didn't find), and what I'd recommend: blocking the sender domain and malicious URL at the gateway, notifying the recipient, and watching for similar typosquatted domains going forward.

## What I learned

- How to spot typosquatting and urgency-based social engineering in a phishing email
- Why checking the logs matters more than just guessing whether a link was clicked — you confirm impact with evidence, not assumptions
- How to document artifacts and write a clear analyst note that another team member (or an interviewer) could follow
- The basic SOC triage loop: detect, investigate, verify impact, document, recommend remediation

## References

- [LetsDefend SOC Practice](https://letsdefend.io)
