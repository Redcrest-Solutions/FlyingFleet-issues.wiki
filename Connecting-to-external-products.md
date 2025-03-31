Flying Fleet support connecting to different products

## GITHUB
You may connect to your own GITHUB issues to save errors / suggestions reported by your users. To do so:
- In the System => Settings => "New External API"
- Choose "Git Hub" as type
- Provide your own URL and Token

For the token, in your Git Hub account (small round icon top right), "Settings", "Developer Settings", "Personal access token", choose "Tokens (classic)", "Generate new token" (choose classic). Rights "repo" and "admin:repo_hook" must be selected. Set the token without expiration.

## Capzlog.aero
Capzlog.aero can be integrated allowing your pilots to automatically send their entries to Capzlog.
- In the System => Settings => "New External API"
- Choose "Capzlog" as type
- Set the URL (either https://test.capzlog.aero or https://capzlog.aero for the production)
- Provide the given server token

You must first request the integration to your instance of Flying Fleet (can be done via the auto-import add and enter your airport / flightschool name).

## Via Air
Via Air is supported.
- In the System => Settings => "New External API"
- Choose "Via Air" as type
- Set the URL (https://webdatamap.viaair.it/api)
- Provide the username and password you have from Via Air

## CleverReach
[CleverReach](https://www.cleverreach.com/) can be integrated to manage your mailing lists.
- In the System => Settings => "New External API"
- Choose "Clever Reach" as type
- Provide the username and password of your OAuth rest API credentials

To get the OAuth rest API credentials: In your CleverReach account, click the "</>" icon on the top bar, then choose "Manage OAuth Apps". Create a New OAuth2 App with the API version 3. 

## Mollie
[Mollie](https://www.mollie.com/) can be integrated for online payments.
- In the System => Settings => "New External API"
- Choose "Mollie" as type
- Provide the Mollie token as password.