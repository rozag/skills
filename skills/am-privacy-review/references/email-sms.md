# Email, SMS and push

- **Leaks:** wrong recipient (address from the wrong user, a stale loop variable, a list in `To` or `Cc` instead of separate sends or `Bcc`); personal or sensitive data in subject, SMS or push text (lock screens, provider logs); template data beyond what the message shows (providers store it); click tracking passes personal data in links through the provider.
- **Control:** recipient from the record; one send per recipient or `Bcc`; minimal subject and push text ("You have a new message"); picked template fields; no personal data in links, or click tracking off.
- **Grep:** `send_mail\|EmailMessage\|sendgrid\|mailgun\|postmark\|ses\.send\|SendEmail\|resend\|twilio\|messages\.create\|vonage\|fcm\|apns\|notification\|to=\|cc=\|bcc=`
