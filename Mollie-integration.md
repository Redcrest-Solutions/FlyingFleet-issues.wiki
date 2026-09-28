Flying Fleet uses [Mollie](https://www.mollie.com/) as online payment gateway, contact us for more details (and affiliate link).

To setup your Mollie within Flying Fleet (and Flying Fleet test system), in the "Setup" => "Settings" a new API key must be added of type Mollie where the username is just a place holder for you to remember what it is, and the token is the token provided by Mollie.

This token has to be created within your Mollie account. Go to page "Browse" => "Developers" => "Your API keys". Select "Create new API Key" and check for all possible options to be selected. Make sure you select "Type of Key: Live". Enter the token in Flying Fleet as described above.

Next step: Select the payment methods you intend to use like Visa, Mastercard, Bank Transfer, TWINT, PayPal etc. within your Mollie Account. Go to "Settings" => "Products" => "Online Payments" and make your choice. Note: Some payment methods require a certain activation time. Once done, the Mollie payment is automatically available in your Flying Fleet. 

By linking your online payment to an account plan, the correct account number will be used as means of payment (and later on exported in your accounting or used in the Flying Fleet's accounting journal).

While using the test API key, use the credit cards provided in the developer documentation: https://docs.mollie.com/reference/testing

<!-- {"keywords": ["mollie","pos","online","payment"], "category": "finances" } -->