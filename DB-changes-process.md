~~~
### Steps to Remove a File from Payment Summary

1. Go to https://db4.shoppre.com.
2. Open the order_ecommerce_transactions table.
3. Search using the copied Order ID.
4. Find the matching record and check the object column.
5. Remove the PNG file reference from the object column.
6. Save the changes.
7. Verify that the file is no longer visible on the Payment Summary page.
~~~

# Steps to Create a Missing Payment Transaction ID

## Step 1: Check the Payment Transaction ID

1. Go to the pay_db database.
2. Open the transaction table.
3. Search using the Customer ID or Amount.
4. Verify whether the amount is correct.
5. If the amount is correct, ask the Finance Team to provide the Payment Transaction ID.

## Step 2: Update the Transaction Table

1. Copy the Payment Transaction ID provided by the Finance Team.
2. Paste it into the paymentID field in the transaction table.
3. Save the changes.

The Payment Transaction ID is now added to the transaction table.

## Step 3: Update the Shipment Table

1. Open the shipment table.
2. Copy the corresponding transaction_ID.
3. Paste it into the transactionID field in the shipment table.
4. Save the changes.
5. Check the dashboard to see whether the Payment Transaction ID is displayed.

*If the Payment Transaction ID is displayed on the dashboard, continue with the next steps.*

## Step 4: Check the Transaction State Table

1. Go to the pay database.
2. Open the transaction_state table.
3. Sort the records by id in descending order (id DESC).
4. Find the relevant transaction record.
5. Check whether the transaction status is Activated.
6. Click *Copy* on the relevant record.

## Step 5: Update the Transaction ID and User ID

1. Open the required transaction record.
2. Update the transaction_id field.
3. Update the user_id field.
4. Verify both IDs before saving.

*Important:*
- transaction_id must match the corresponding ID in the transaction table.
- user_id must match the corresponding Customer ID.

5. Save the changes.

## Step 6: Verify the Dashboard

1. Copy the required ID from the transaction_state table.
2. Paste it into the appropriate field in the corresponding transaction-related table.
3. Save the changes.
4. Open the dashboard.
5. Confirm that the Payment Transaction ID is displayed correctly.


## Procedure to Add / Update Credit Card in Personal Shopper Database

When the *Personal Shopper team requests adding or updating a credit card in the database*, follow these steps:

1. Open the database:
   *personal_shopper*

2. Go to the table:
   *ecommerce_payment_modes*

3. Check whether the requested credit card already exists in the table.

4. If the card already exists but the card number/details need to be changed:
   - Click *Edit*
   - Update the existing card number/details
   - Save the changes

5. If the old card is no longer required:
   - Remove/Delete the old card entry
   - Insert the new credit card details

6. If the requested card does not exist:
   - Click *Insert*
   - Add the new credit card details
   - Save the record

7. After updating or inserting, verify that the new card details are correctly available in:
   *personal_shopper → ecommerce_payment_modes*

### Database Reference

Database: personal_shopper  
Table: ecommerce_payment_modes

DB URL:  
https://db4.shoppre.com/index.php?route=/database/structure&db=personal_shopper

*Important:* Before deleting or editing any existing card, confirm that the old card is no longer required by the Personal Shopper team.



# Courier Payment Not Captured / Not Confirmed – Manual DB Fix

If a courier payment is not captured or not confirmed, follow the below procedure.

Step 1: Open DB4
1. Login to DB4.
2. Select shoppre database.
3. Open shoppre_pay.

Step 2: Check Transaction
1. Open the transactions table.
2. Search using the transaction ID.
3. Verify the transaction exists.
4. Copy the transaction_id.

Step 3: Open Transaction States
1. Open the transaction_states table.
2. Search using the copied transaction_id.

Step 4: Update State
1. Locate the record for the transaction_id.
2. Change state_id to 5.
3. Save the record.

Example SQL:

UPDATE transaction_states
SET state_id = 5
WHERE transaction_id = <TRANSACTION_ID>;

Verification:
1. Refresh the transaction page.
2. Verify the courier payment status is updated.
3. Confirm the payment is marked as captured/confirmed.

Navigation Path:

DB4
└── shoppre
    └── shoppre_pay
        ├── transactions
        └── transaction_states

Important:
Update state_id to 5 only after confirming that the payment was successful and the issue is only with the status not being updated.




If the Customer Locker Number Is Not Showing
Open db4 database.
Go to the shoppreparcels_parcel → lockers table.
Search for customer_id IS NULL.
Select any locker where the customer_id is empty.
Enter the correct customer_id.
Save the changes.
Refresh the page and verify that the locker number is displayed for the customer.

Note: Make sure you assign only an empty locker and verify the customer ID before saving.



# 