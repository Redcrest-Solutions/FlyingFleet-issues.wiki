If a customer pays an invoice twice, Flying Fleet will not be able to match the second payment to an open invoice during the bank file import. Instead, the system automatically issues a Credit to the customer's account.

You can manage this credit as you see fit. To apply it to another open invoice, follow these steps:

## Step 1: Assign the Payment to an Invoice

1. Go to Finance => Bills.
2. Select the invoice you wish to pay.
3. Click the [...] menu and select Mark as paid.
4. In the dialog box, enter the Transaction Number of the duplicate payment.

> **Note:** You must extract the transactionnumber from the bank file. Located usually within one of the following tag: UETR, EndToEndId, AcctSvcrRef or InstrId. If you are unfamiliar with reading bank files, please seek assistance.

5. Assign the Creditor (e.g., Bank Account) to the Debtor (Customer).
6. Click Save to apply the payment to the selected invoice.

## Step 2: Remove the Automatic Credit

Since you have now manually assigned the payment, you must delete the automatic credit created during the import:

1. Locate and delete the entry in the Accounting Journal.
2. Go to Administrator => Members and select the customer.
3. Navigate to the Credits section, open the corresponding credit note, and delete it.

Result: The process is complete. The new invoice will appear as Paid in the Accounting Journal.