# CS-TASK-2
# Phishing Email Investigation Report

This repository provides a detailed analysis of a publicly available phishing email sample. The purpose is to identify common phishing indicators, assess potential risks, and offer guidance for email security awareness.

---

## Sample Email Details

- *Source:* Public phishing sample (PhishTank or other repositories)  
- *Subject Line:* "Urgent: Account Suspension Notice"  
- *Sender Address:* support@paypa1.com

> Note: Replace the above details with the phishing email you are analyzing.

---

## Key Phishing Indicators

1. *Impersonated Sender*  
   - Email Address: support@paypa1.com  
   - Red Flag: Domain imitates a legitimate service (PayPal), substituting “1” for “l”

2. *Email Header Irregularities*  
   - SPF/DKIM Check: Failed authentication  
   - Origin IP: Suspicious or unusual location (e.g., outside your region)  
   - Tool Used: MxToolbox Header Analyzer

3. *Deceptive Links*  
   - Visible Link: https://paypal.com  
   - Actual Link: http://malicious-site.ru/paypal-login  
   - Technique: Hovering over the link exposes the real destination

4. *Potentially Harmful Attachments*  
   - Attachment: AccountUpdate.docm  
   - Risk: Macro-enabled files may execute malicious scripts

5. *Urgency or Threatening Language*  
   - Example Phrases:  
     - "Your account will be suspended within 24 hours"  
     - "Immediate verification required"

6. *Grammar and Spelling Errors*  
   - Examples:  
     - "We has detected unusual activity."  
     - "Please verify you informations."

---

## Summary & Recommendations

This email exhibits multiple phishing characteristics:  

- Fake sender address  
- Mismatched hyperlinks  
- Urgent and alarming tone  
- Malware-capable attachment  

*Recommended Action:* Mark as phishing, report to your email provider, and do not interact with any links or attachments.

---

## Tools & Methods

- *MxToolbox Header Analyzer* – Analyze email headers for origin and authentication issues  
- *Hover-to-Reveal Links* – Check whether hyperlinks match the displayed text  
- *Content Review* – Manual inspection for suspicious grammar, tone, and formatting

---

## Disclaimer

This report is intended solely for educational purposes and cybersecurity awareness. *Do not click on any links or open attachments from suspicious emails.*
