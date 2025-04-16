Flying Fleet per design doesn't use its own mail server, and instead relies on a mail account provided by the customer. This allows the customer to directly check which email has been sent (in the sent email folder for example).

Flying Fleet requires at least 1 email configuration **WITHOUT MFA**, and can use a different email configuration for each VAT Accounts.

To configure an email:
System => Settings => "New Email"

The first and main email must be set as "Is Primary". Once configured the system will try to send an email via the newly setup configuration.

** Ensure that the server is in the white list of senders specially for the billing, otherwise it risks to be flagged as spammer and all emails are blocked. **

If you don't manage yourself the email account, check out with your IT responsible for this.