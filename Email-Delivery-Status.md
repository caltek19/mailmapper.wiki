**SMTP Delivery Tracking**

As of this writing, the Supreme Court's current e-filing rules state that “[p]roof of service shall consist of the metadata in the email header showing the date of sending and receipt of the email in digital filing” (Sec. 15, A.M. No.19-10-20-SC). The judiciary uses Microsoft SMTP, and I am not sure if their metadata even shows the date of receipt. With Gmail/Google Workspace Business Starter Edition, the date of receipt is not indicated in the sender’s metadata regardless of which SMTP server the recipient is using. So what proof of receipt is actually available to the sender?

Using Google Workspace’s Email Log Search, you can download email logs in comma-separated (.csv) format. The log will show the stages of delivery (e.g., acceptance by sender’s SMTP, handshake with recipient’s SMTP, delivery to or rejection by recipient’s SMTP). Below is an example Gmail log entry --

> "<CAPKv17i1s8m3Zm2SG4iahq=aWFZrRpvbPZ0mWGjA7hs=zyKUKw@mail.gmail.com>","2025/12/19 09:59:07 UTC","2025/12/19 09:59:15 UTC","sender@domain.com","3326555","email subject","Mixed","3","recipient@domain.com","SMTP_OUT","2025/12/19 09:59:09 UTC","DELIVERED","2a01:111:f403:cc1a::8","Encrypted","250","","",""

The "DELIVERED ... 250" status code means that the recipient's server accepted the email. You can read more about RFC 5321 status codes [here](https://www.rfc-editor.org/rfc/rfc5321.txt).

If you send the log to **mailMAPPER**’s inbox, **mailMAPPER** will match the log with existing documents in Paperless-ngx and add custom fields DEL_STATnn (delivery status) and DEL_IPnn (IP address of recipient) for each email recipient. The status “DELIVERED” in DEL_STATnn means that the recipient’s SMTP server accepted the message. If the email is “DELIVERED” to all recipients’ respective servers, mailMAPPER will tag the document as “delivered”.

DELIVERED in this sense only means that the recipient’s SMTP server accepted the message for queuing, not actual delivery to the recipient’s inbox.


**Bounce Mapping**

Per email protocols (SMTP), the recipient’s server may initially accept a message for queuing,  but if it later turns out that address doesn't exist, the inbox is full, or if the server rejects the message for some other reason, it will send a DSN (Delivery Status Notification) commonly known as a "Bounce Message" within minutes. If days pass without a bounce message, that in the usual course means that the message was delivered to the recipient’s inbox. Google Support has a detailed explanation on what can cause a bounce in [this page](https://support.google.com/mail/answer/6596?visit_id=639035248385376113-1573145358&p=NoSuchUser&rd=1#email_noexist).

Google Workspace has a Compliance feature that can add an additional recipient to incoming emails. Rather than dual-deliver all incoming messages, you can filter for common indicators of a bounce message, such as —

* "Content-Type: multipart/report"
* "report-type=delivery-status"
* "message/delivery-status"
* "Final-Recipient:"
* "Action:"
* "Status:"
* "Diagnostic-Code:"
* "Return-Path: <>" (common on bounces)
* "Auto-Submitted: auto-generated" (common on bounces)
* "From: ... postmaster" / "From: ... mailer-daemon"

Using the regex expression below on RAW data will catch those strings —

> (?im)(^content-type:\s*multipart/report\b|report-type\s*=\s*"?delivery-status"?|^content-type:\s*message/delivery-status\b|^(final-recipient|action|status|diagnostic-code):\s*|^return-path:\s*<>|^auto-submitted:\s*auto-(generated|replied)|^from:.*\b(postmaster|mailer-daemon)\b)


Also, these phrases on the message subject —

* "Undeliverable:"
* "Delivery Status Notification"
* "Mail Delivery Failed"
* "Returned mail"
* "Failure Notice"
* "Undelivered Mail Returned to Sender"

will be captured by this regex expression —

> (?i)^(Undeliverable:|Delivery Status Notification|Mail delivery failed|Undelivered Mail Returned to Sender|Returned mail|Failure Notice|Delivery failure|Message not delivered)

Matching emails will be dual-delivered to **mailMAPPER**’s inbox. **mailMAPPER** will do a similar regex matching to catch the bounce messages and map them to the original emails in Paperless-ngx. The messages will be tagged as bnc_jud if it’s the email to judiciary.gov.ph that bounced, or bnc_oth in case of bounced email to other recipients. 

The actual delivery to the recipient’s SMTP server plus the absence of a bounce message are indicators that the email was delivered to the recipient’s inbox. Whether that can prevail over the addressee’s denial is an open question.