### Theme Compatibility
Twenty Twenty-Four

---
### Can activate the plugin without any error
The plugin should be installed and activated without any error or trouble.

**Pre-requisites**
Download and Install the [Woocommerce extension](https://woo.com/download/)

**Test Steps**
1. Download the Plugin zip from Woo account or [Github](https://github.com/woocommerce/woocommerce-square/releases) 
1. Install the plugin zip in the Plugin Uploader screen of the store

**Expected Result**
1. Square requires WooCommerce to be installed and active. You can download [WooCommerce](https://woocommerce.com/) here.
2. Without WooCommerce, the Square extension cannot be activated. It throws an error Like: "This plugin cannot be activated because required plugins are missing or inactive."
3. The thank you screen will appear 
4. The Square onboarding menu appears under Woocommerce > Square onboarding

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/7cfc5bf1-6435-4291-8ad5-dcdb3c95c90a)

</details>

---

### Verify WooCommerce Square Integration for SSL Compliance

**Test Steps**
1. Download the Plugin zip from Woo account or GitHub
2. Install the plugin zip in Plugin Uploader screen
3. Access the website without using SSL by entering the URL starting with ""http://"" instead of ""https://""."

**Expected Result**
Without SSL should give notice in the admin area.
WooCommerce Square: WooCommerce is not being forced over SSL; your customers' payment data may be at risk. Verify your site URLs here

---
### Check Square extension related tabs and settings should appear.

After activating the Square extension, the "Square" tabs should appear in Dashboard.

**Test Steps**
1. Goto wp-admin dashboard
2. Goto Woocommerce > Setting
3. Click on Square tab
4. Goto Woocommerce > Setting > Payments
5. Square Credit Card

**Expected Result**
Square setting tabs and square credit cards should appear as expected. 

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/a396adcb-3c73-4ce6-82e8-5980cdb7094a)
![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/1c9c1f93-0f90-47ff-a689-901cbab8cdc9)

</details>

---

### Connect a Square account - Onboarding

To verify the successful connection between WordPress and Square Live/Sandbox account for payment processing.

**Test Steps**

1. After installing there is one button "Connect with Square"
2. Redirect to the square site
3. Enter your credential 
4. Confirm your site and click on "redirect me"
5. Select business location
6. Enable payment methods like (Credit & Debit Cards, Digital Wallets, Cash App Pay (US-only), Gift card)
7. Click on "Next" button
8. Navigate and Click on "Go to sandbox Settings"
9. Configure Sandbox Settings > Enable Sandbox Mode toggle button 
10. Enter "Access ID and Application token"
11. Apply changes  
12. Goto Woocommerce > Settings > Navigate to Connection 
13. Click on "Connect to Square"


**Expected Result**

1. Square Settings, update tab should be visible
2. Successful connection with Square Live/Sandbox account using the provided credentials.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/0b790356-b70c-4a2c-8420-f52bb9d7fffe)

</details>

---
### Enable/Disable Payment Gateway in WooCommerce Settings while Onboarding

**Test steps:**
1. Connect to site to square ([step-1](https://github.com/woocommerce/woocommerce-square/wiki/Testing-instructions-for-critical-flows-WooCommerce-Square#connect-a-square-account---onboarding))
2. Enable/Disable toggle payment method like ( credit card, Digital wallet, Cash app, Giftcard)
3. Click on the "Next" button

**Expected result:**
1. The enabled payment gateway should appear on the next screen under the "Manage Payments" section.
2. The enabled payment gateway should also be listed in the WooCommerce>Settings>Payment tab of the WooCommerce settings. 
3. During the checkout process, the enabled payment gateway should be available for customers to select and use for payment.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/222b4cc9-4e90-4c4e-bc40-6467502a1f9b)
![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/ebe754f7-09e7-4d57-8835-479868f48206)

</details>

---

### Enable/Disable Payment Gateway in WooCommerce Settings
To verify the functionality of enabling or disabling a payment gateway in the WooCommerce settings.

**Test Steps**
1. Log in to the WordPress admin dashboard.
2. Navigate to the WooCommerce settings by clicking on "WooCommerce" in the left-hand menu and selecting "Settings"
3. Click on the "Payments" tab in the settings menu.
4. Locate the "Square – Square Credit Card" payment gateway that needs to be enabled or disabled.
5. Click on the "Save changes" button

**Expected Result**
1. The payment gateway can be enabled or disabled from the WooCommerce settings.
2. The "Manage" button appears if the payment gateway is enabled.
3. The "Finish Set-up" button appears if the payment gateway is disabled.

---

### Payment Gateway > Transaction Type > Authorization
Verify the functionality of the "Authorization" transaction type.

**Test Steps**
1. Navigate the WooCommerce setting > Payment 
2. Select Square
3. Select transaction type > Authorization

**Expected Result**
1. If the transaction Type setting is set to “Authorization”, you can manually capture these payments from the WooCommerce > Orders page.
2. An authorized transaction can be captured for up to 6 days; after 6 days, you must ask the customer to re-authorize the transaction to capture payment.
3. A captured amount cannot differ from the authorized amount.

---

### Payment Gateway > Transaction Type > Charge Virtual-Only Orders

Verify the functionality of the "Authorization" transaction type with options to charge virtual-only orders.

**Test Steps**
1. Navigate the WooCommerce setting > Payment 
2. Select Square
3. Select transaction type > Authorization
4. Checkmark  > Charge Virtual-Only Orders

**Expected Result**
Should automatically capture charges for orders with only Virtual products. 

---

### Payment Gateway > Transaction Type > Capture Paid Orders

Verify the functionality of the "Authorization" transaction type with options to charge Capture Paid orders.

**Test Steps**
1. Navigate the WooCommerce setting > Payment 
2. Select Square
3. Select transaction type > Authorization
4. Checkmark  > Capture Paid Orders

**Expected Result**
Should automatically capture orders when they are changed to Processing or Completed.

---



### Payment Gateway - Accepted Card Logos

Verify the function "Accepted card logos" 

**Test Steps**
1. Navigate the WooCommerce setting > Payment 
2. Select Square
3. Accepted Card Logos
4. Select the card.

**Expected Result**
1. This doesn’t determine which cards are accepted, only which card logos are shown during checkout.
2. The checkout page should display the added card.

---

### Payment Gateway - Customer Profiles

Verify Customers can save their payment methods for future use at checkout. This is required for Subscriptions and Pre-Orders products.

**Test Steps**
1. Navigate the WooCommerce setting > Payment 
2. Select Square 
3. Customer Profiles
4. Checked the checkbox

**Expected Result**
The payment method should be saved for further checkout

---

### Digital Wallet

Take payments on your store with Apple Pay and Google Pay.

**Test Steps**
1. Navigate the WooCommerce setting > Payment 
2. Select Square 
3. Navigate the Manage Digital wallet setting
4. Enable digital wallet setting

**Expected Result**
1. When digital wallets are enabled, Apple Pay and Google Pay buttons will be displayed on the Product, Cart, and Checkout pages, depending on which is available to the customer.

2. If Apple Pay is not supported in a particular country, a WordPress dashboard message will be displayed.

**Note:**

1. The digital wallet button is disabled on the single product page, cart page if any custom checkout field is added.

2. Apple Pay is not available with Square - there was a problem with registering your store domain with Square/Apple Pay. View the Square logs to find out what caused the registration to fail.

---

### Verify the Digital Wallet Button type and color settings


**Test Steps**
1. Navigate the WooCommerce setting > Payment 
2. Select Square 
3. Navigate the Digital wallet setting
4. Select button type 
    a. Buy now
    b. Donate
    c. No text
5. Select the button color for apple pay and google pay

**Expected Result**
The Button type and Button color should match the settings.

---

### Import Products
Verify the successful import of products from Square to WooCommerce


**Test Steps**
1. Navigate the WooCommerce Setting > Square > Settings
2. Click on "Import all products from square"
3. Popup opened and click on Import products
4. If you want to update current products during import, click on "Update existing products during import."

**Expected Result**
1. The imported products from Square are correctly displayed in the WooCommerce product list.
2. All existing products should be updated if the option to update existing products during import is selected.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/5d99de7c-b622-4380-ad6d-eaf9756676ab)

</details>

The following fields should be imported if Update existing products during import is enabled.

|             | update? |
|-------------|-------|
| Name        | ✅      |
| Description | ✅     |
| Price       | ✅     |
| Category    | ✅     |
| Inventory   | ✅     |
| Image   | ✅     |

---

### Sync Setting

Verify the Sync With "Square" and "WooCommerce" SOR

**Test Steps**
1. Navigate the WooCommerce Setting > Square > Update
2. Click on "Sync"


**Expected Result**
1. The merchant site should sync products with Square.
2. Any sync errors should be visible in the Sync records.

**SoR: WooCommerce**
The following data from WooCommerce will overwrite Square data for synced products

|             | update? |
|-------------|-------|
| Name        | ✅     |
| Description |  ❌     |
| Price       | ✅     |
| Category    | ✅     |
| Inventory   | ✅     |
| Image   | ✅     |

**SoR: Square**
The following data from Square will overwrite WooCommerce data for synced products

|             | update? |
|-------------|-------|
| Name        | ✅     |
| Description | ✅     |
| Price       | ✅     |
| Category    | ✅     |
| Inventory   | ✅     |
| Image   | ✅     |

**SOR - Square Other Settings**
--
**Sync inventory** - Inventory is fetched from Square periodically and updated in WooCommerce

**Override product images** - Product images that have been updated in Square will also be updated within WooCommerce during a sync.

**Handle missing products** - Products not found in Square will be hidden in the WooCommerce product catalog.


**Note:**
We can force polling by going to WooCommerce > Status > Scheduled Actions > pending and run the wc_square_sync action manually to initiate the polling process.


### Automatic Sync
Frequency for how regularly WooCommerce will sync products with Square.

### Test Steps
1. Navigate the WooCommerce Setting > Square > Settings > Sync interval
2. Select interval time for example - 15 minutes, 30 minutes

### Expected Result
Synch should be run as per Interval time and reflect changes.

---

### Sync setting Woocommerce SOR
Inventory tracking when SOR is Woocommerce

**Test Steps**
1. Navigate the WooCommerce Setting > Square > Settings > Sync settings > WooCommerce
2. Crete a new product / Existing Product
3. Enable Sync with Square - Send product data to Square, under Products > General tab
4. Enable / Disable Inventory tracking on the Square dashboard.

**Expected Result**
1. Verify the Inventory tab there is two option available **Synced with Square** / **Sync inventory**
2. Synch Inventory Tranking Enabled Fetch stock from Square under stock Qty field
3. Square Dashboard > Inventory Tranking Disabled, Sync inventory beside in Manage stock checkbox label.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/0472c196-24ff-4371-8eba-3f99f48cffc2)
![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/7ca0c301-fa7d-4708-89b2-772cc3828093)

</details>

---

### Sync setting Square SOR

Inventory tracking when SOR is Square


**Test Steps**
1. Navigate the WooCommerce Setting > Square > Settings > Sync settings > Square
2. Crete a new product / Existing Product
3. Enable Sync with Square - Send product data to Square, under Products > General tab
4. Enable / Disable Inventory tracking on the Square dashboard.

**Expected Result**
1. Verify the Inventory tab there is two option available **Sync stock from Square**
2. Square Dashboard > Inventory Tranking Enabled, Sync stock from Square under stock Qty field
3. Square Dashboard > Inventory Tranking Disabled, Sync inventory besides in Manage stock checkbox label.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/e7978839-9f1a-43f5-9ad6-8cdfd12f339a)

</details>

---

### Sync Inventory stock from Square - (SOR Square)

**Test steps:**

1. Goto Woocommerce > Settings > Square
2. Navigate to Configure Sync Settings and set "Square" as the SOR.
3. Enable Sync Inventory "Enable to fetch inventory changes from Square" setting
3. Goto Products > Edit any product that is Sync with Square
4. Go to the "Inventory" tab of product data and click the "Sync stock from Square" link.

**Expected result:**

1. The product's stock quantity in WooCommerce should be updated to match the stock quantity in Square.
1. The updated stock quantity should be reflected on the product's Inventory tab in the WooCommerce admin.
1. The Shop page on the front-end should show the correct updated stock quantity.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/1c73a9e4-8992-4ee4-8ff5-b830ba611231)

</details>

---

### Sync Inventory stock from Square - (SOR WooCommerce)

**Test steps:**

1. Goto Woocommerce > Settings > Square
2. Navigate to Configure Sync Settings and set "WooCommerce" as the SOR.
3. Enable Sync Inventory "Enable to push inventory changes to Square" setting
3. Goto Products > Edit any product that is Sync with Square
4. Go to the "Inventory" tab of product data and click the "Fetch Stock from square" link.

**Expected result:**

1. The product's stock quantity in WooCommerce should be updated to match the stock quantity 
1. The updated stock quantity should be reflected on the product's Inventory tab in the WooCommerce admin.
1. The Shop page on the front-end should show the correct updated stock quantity.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/fcff528f-dc58-471f-8fbf-32d39c5cbf2f)

</details>

---

### Sync Stock management unchecked 

1. Goto Woocommerce > Settings > Square
2. Navigate to Configure Sync Settings and set "Square" or "WooCommerce" as the SOR.
3. Create a new product
4. Navigate Product data > General
5. Enable Sync with Square
6. Goto Product data > Inventory tab
7. Make sure Stock management is unchecked
8. Publish product

**Expected result:**

1. The "Synced with Square (sync inventory)" link should be there in Stock management
2. "Synced with Square" redirects to square setting tab
3. "(sync inventory)" to check quickly sync inventory and enable manage stock with updated stock. Once you click, Only if we have square side tracking stock enabled will this enable stock management. Otherwise, clicking will result in nothing happening.


<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/53983847-80dc-48f5-93ba-12186e7a6168)

</details>

---

### Refund
verify the successful refund process for orders paid through the Square

**Test Steps**
1. Open an order made through Square from WooCommerce > Orders
2. Click on the Refund button
3. Enter the refund amount and a reason(optional)
4. Click on Refund via Square
5. Observe the order note message
6. Cross verify the refund amount and message in the Square Dashboard under Transactions.

**Expected Result**
The refund process for orders paid through the Square payment gateway can be initiated successfully.

---

### Square Credit Card fields in the Checkout Form

**Test Steps**
1. Go to Woocommerce > Setting > Payments > Enable Square Credit Card
2. Add to the cart any product
3. Go to the Checkout page
4. Select a square credit card as a payment. 

**Expected Result**
1. Square Credit Card fields must show only the Card Number, Expiry and CVV/CSC fields on page load
2. Pin/ZIP code field must automatically show depending on the issuing country of the buyer's credit card
3. Card logo must automatically change depending on the card number.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/4cc99a6e-03b4-4e4e-be30-b67c4e119be0)

</details>

**Note:** Some cards don't require a postal code for payment. Use the card: 3569 9900 1009 5841 to test payment without postal/ZIP code.

Use test cards [provided by Square](https://developer.squareup.com/docs/devtools/sandbox/payments#card-present-success-state-values).

---

### Payment Method

**Add new payment method**

**Test Steps**
1. Go to My Account > Payment Methods > Add payment method
2. Add credit card details
3. Click on add payment method


**Expected Result**
1. Payment method should be added under payment method.
2. If tokenization is enabled under WooCommerce > Settings > Payments > Square, a shopper should be able to add new payment methods under My Account > Payment Methods > Add payment method.
3. New payment method should be visible under WordPress dashboard > Users > Square Payment Tokens

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/da6de687-a901-41d5-9dc7-7224b504d480)

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/da2ff214-d4e1-41af-990f-02d6ad1a7a41)

</details>

### Delete a payment method

**Test Steps**
1. Go to My Account > Payment Methods > Delete
2. Click on delete 

**Expected Result**
1. Payment method should be Deleted under payment method.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/0c60657c-b662-4a53-9d27-c20cca1f116c)

</details>

---

### Save card at checkout

**Test Steps**
1.  WooCommerce > Settings > Payments > Square
2. Navigate to Customer Profiles 
3. Check the checkbox to enable/disable
4. Save setting

**Expected Result**

1. A shopper should be able to save their cards if tokenization is enabled under the setting.
2. The selected payment method should be set as the "default" for future payments.
3. The selected payment method should be successfully deleted from the shopper's account.


<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/b99c3f56-1786-4431-990e-04cbd5310e29)

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/0a2aa104-b2cb-40ad-945b-0600b90c2371)


</details>

---

### Giftcard > Enable Giftcard Feature

**Test steps:**

1. Goto Wp-admin
2. Goto WooCommerce > Payments > Square
3. Navigate Gift Card settings
4. Check the Checkbox for Enable/Disable
5. Save the setting

**Expected Result:**

1. By enabling the Gift Card feature in WooCommerce Square settings, your online store can accept payments made with Square Gift Cards.
2. Additionally, you can sell Square Gift Cards to customers through your online store when the Gift Card feature is enabled.
3. The WooCommerce checkout process should now include a section for entering and using Square Gift Cards as a payment method.

---

### Selling/Purchase a Giftcard

**Test steps:**

1. Goto Wp-admin dashboard
2. Goto Woocommerce > Product > Add a new product
3. Add a product name (Giftcard name)
4. Navigate to product data and add Gitftcard price
3. Navigate to product data and Mark the product as a gift card by enabling the Square gift card checkbox
4. Publish product
5. Goto shop page > select a gift card
6. Enter a detail
7. Process for checkout

<details>

<summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/e55f26c8-aa8f-4c8f-b123-4371237949e7)

</details>


**Expected Result:**

1. This gift card product is now available for customers to purchase on your online store. Customers can select the gift card product, set the desired gift card value by entering the amount they wish to purchase, and proceed to checkout.

2. The Gift Card section, with the Square payment method, should be available during the checkout process.

3. Customers will be able to successfully purchase the Square Gift Card, and the recipient will receive the gift card via email.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/aca087e2-6442-4aaa-bdf1-db42dd5b8671)

</details>

---

### Add existing value to gift card

**Test steps:**

1. Goto newly created Gift card product
2. Add required details like (gift card number)
3. Add to cart and process for checkout

**Expected Result:**

1. Customers who already have a Square Gift Card with a valid Gift Card number can add additional funds to their existing gift card.
2. The system should recognize this number and allow the customer to add funds to the associated Gift Card.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/1c74087c-66a0-406c-a846-5920ebb47cd8)

</details>

---

### Split the payments between a Square Gift Card and a Credit Card

**Test steps:**

1. Add to the cart any product, ( A product price should be higher than a gift card value )
2. Process for checkout
3. Enter the Gift card number 
4. Enter credit card or use saved credit card for the remaining amount 
5. Process for checkout

**Expected result:**

1. By following these steps, customers should be able to split the payment for their purchase between a Square Gift Card and a Credit Card.

2. During checkout, there should be an option to enter the Square Gift Card number. After entering the Gift Card number, the system should calculate the remaining amount to be paid by the customer.

3. Customers should be able to complete the remaining payment using their credit card 

4. The checkout process should be successful, and the order should be confirmed, with the payment split between the Square Gift Card and the credit card.

5. The refund should be processed back to the original payment methods, with the portion paid by the Square Gift Card being refunded to the gift card balance and the portion paid by the Credit Card being refunded to the credit card used.

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/28c6e351-702b-4966-9fa9-2f211b082cf3)

</details>

Note:
Square Gift card no for sandbox testing doc [here](https://developer.squareup.com/docs/devtools/sandbox/payments)
7783 3200 0000 0000

---

### Email notification for the gift card recipient

**Test steps:**

1. Goto wp-admin dashboard
2. Goto woocommerce > settings > Email
3. Navigate to Square Gift Card sent 
4. Check for enable/disble
5. Enter required details (subject,heading,additional content, email type) 
6. Save the changes

**Expected Result:**

1. The WooCommerce settings should provide an option to enable or disable the "Square Gift Card Sent" email notification.

2. If enabled, users should be able to customize the content of this email, including the subject, heading, additional content, and email type.

3. After saving the changes, when a gift card is sent to a recipient, an email notification with the configured content should be sent to the gift card recipient. This email should provide all information about the gift card.

---

### WooCommerce Blocks

Verify checkout using WooCommerce Blocks


**Test Steps**

1. Download and Install [WooCommerce checkout block](https://wordpress.org/plugins/woo-gutenberg-products-block/) extension
2. Goto WP Dashboard
3. Edit a cart page and add Cart block > and Update
4. Edit a checkout page and add Checkout block > and Update
5. Add Product to Cart and proceed to checkout


**Expected Result**

1. The WooCommerce checkout block extension works seamlessly with Square
2. Verify that the Square payment option is displayed as a payment method on the checkout page.
3. Check the order confirmation page to ensure that the payment method is listed as Square
4. Also allow users to pay using digital wallets like (Gpay, or Apple Pay)  
5. Also compatible with Cash app pay 

<details>
  <summary>Screenshot</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/2e055c5d-76f1-4866-99aa-d352c307f2a6)

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/760f23bc-e9e0-42c0-b0d8-6fd140819130)

</details>

---

### Cash App Pay Setting > Enable/Disable

**Test steps:**

1. Goto WP Dashboard
2. Goto WooCommerce > Payments > Cash App Pay (Square)
3. Check for enable/disable

**Expected Result:**

1. The payment gateway can be enabled or disabled from the WooCommerce settings.
2. The "Manage" button appears if the payment gateway is enabled.
3. The "Finish Set-up" button appears if the payment gateway is disabled.
4. If enabled, the checkbox in the Cash app should work accordingly.
5. If disabled, the checkbox Cash app should not appear in the checkout

<details>
  <summary>Screenshot</summary>

<img width="1437" alt="image" src="https://github.com/woocommerce/woocommerce-square/assets/67687255/6118dae3-c530-4dbb-b7f2-b51b304eeb82">

</details>

---

### Cash App Pay Setting > Title/Description

**Test Steps:**

1. Goto WP Dashboard
2. Goto WooCommerce > Payments > Cash App Pay (Square)
3. Enter the "Title" and "Description"
4. Save Changes

**Expected Result:**

1. Title and Description should appear on the checkout page
2. Title Should appear in WooCommerce > Payments > Cash App Pay (Square)

<details>
  <summary>Screenshot</summary>

<img width="947" alt="image" src="https://github.com/woocommerce/woocommerce-square/assets/67687255/59427b80-7f12-4ad5-adb1-8b25dfb1b5a8">

<img width="1439" alt="image" src="https://github.com/woocommerce/woocommerce-square/assets/67687255/3eeb5ca1-44eb-44ca-ba0d-19ed98a5405c">

</details>

---

### Cash App Pay Setting > Cash App Pay Button Theme

**Test Steps:**

1. Goto WP Dashboard
2. Goto WooCommerce > Payments > Cash App Pay (Square)
3. Select Dark or Light
4. Save Changes

**Expected Result:**

The selected theme (Dark or Light) should be applied to the Cash App Pay button on the checkout page.



<details>
  <summary>Screenshot - Dark Theme</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/0cff136f-16e8-4b7a-baed-558ba3e63698)

</details>

<details>
  <summary>Screenshot - Light Theme</summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/a7dd95f5-33cc-4cc8-910e-f294e2c6626e)

</details>

---

### Cash App Pay Setting > Cash App Pay Button Shape

**Test Steps:**

1. Goto WP Dashboard
2. Goto WooCommerce > Payments > Cash App Pay (Square)
3. Select Dark or Light
4. Save Changes

**Expected Result:**

The selected button shape (Semiround, Round) should be applied to the Cash App Pay button on the checkout page.

<details>
  <summary>Screenshot - Round button shape </summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/5d8afceb-7bf1-4aaa-b120-0e9081330b49)

</details>

<details>
  <summary>Screenshot - SemiRound button shape </summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/d638a229-c06d-4f34-b01e-3e30c3945bb9)

</details>

---

### Payment with Cash App - Desktop

**Test Steps:**

1. Add to the cart any product (except Pre-order and subscription products)
2. Goto Cart and Process for Checkout
3. Select Cash app for payment
4. Click on the Cash App payment button to proceed.
5. A popup should appear with a barcode.
6. Open the Cash App mobile application on your device.
7. Use the Cash App scanner to scan the barcode.
8. Confirm and approve the transaction within the Cash App.

**Expected Result:**

1. The transaction should be successfully processed.
2. The WooCommerce order status should be updated to reflect the successful payment.
3. If the user closes or ignores the popup without completing the Cash App transaction, the WooCommerce payment process should not proceed.
4. Device type "Desktop" should be mentioned in the order attribution section

<details>
  <summary>Screenshot </summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/96a07e05-4a18-4406-9693-24a90d3ed5c8)

</details>

---

### Payment with Cash App - Mobile

**Test Steps:**

1. Open Mobile Browser like ( Safari, Chrome)
2. Enter Store Url 
1. Add to the cart any product (except Pre-order and subscription products)
2. Goto Cart and Process for Checkout
3. Select Cash app for payment
4. Click on the Cash App payment button to proceed.
5. Redirect to the cash app mobile application
6. Confirm and approve the transaction within the Cash App.
7. Redirect back to the checkout page
8. Click on the place order button

**Expected Result:**

1. The transaction should be successfully processed.
2. The WooCommerce order status should be updated to reflect the successful payment.
3. If the user closes or ignores the popup without completing the Cash App transaction, the WooCommerce payment process should not proceed.
4. Device type "Mobile" should be mentioned in the order attribution section

<details>
  <summary>Screenshot </summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/584827d6-1087-414d-837d-887127a201a8)

</details>

---
### Cash App Payment Method Availability Based on Address

**Test Steps:**

1. Add to the cart any product (except Pre-order and subscription products)
2. Goto Cart and Process for Checkout
3. Enter shipping and billing addresses located in the USA
4. Enter shipping and billing addresses located outside the USA.
5. Review the available payment methods.

**Expected Result:**

If the Cash App is configured to be available only for customers in the USA, it should not appear as a payment method when the shipping or billing address is set to a location outside the USA.

---

### Cash app - Refund


**Test Steps**

1. Open an order made through Square from WooCommerce > Orders
2. Click on the Refund button
3. Enter the refund amount and a reason(optional)
4. Click on Refund via Cash app pay (square)
5. Observe the order note message
6. Cross verify the refund amount and message in the Square Dashboard under Transactions.

**Expected Result**

The refund process for orders paid through the Cash app pay (square) payment gateway can be initiated successfully.

<details>
  <summary>Screenshot </summary>

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/aab3991c-c007-43b9-99d3-f399eb82cff2)

![image](https://github.com/woocommerce/woocommerce-square/assets/67687255/e99c87fc-1b97-4a54-a36f-58bc33fba993)

</details>

---

### Cash app > Transaction Type > Authorization

Verify the functionality of the "Authorization" transaction type.

**Test Steps**

1. Navigate the WooCommerce setting > Payment > Cash App Pay (Square)
2. Select transaction type > Authorization
3. Save the changes
4. Place an order with Cash App Pay.
5. Go to Edit order and verify that the order status is "On Hold," and the order notes contain the note Cash App Pay (Square) Test Authorization Approved for an amount of xx.xx.
6. Click the "Capture Charge" button.
 
**Expected Result**

1. If the transaction Type setting is set to “Authorization”, you can manually capture these payments from the WooCommerce > Orders page.
2. An authorized transaction can be captured for up to 6 days; after 6 days, you must ask the customer to re-authorize the transaction to capture payment.
3. A captured amount cannot differ from the authorized amount.
4. verify that it captures the payment, after capture payment updating the order status "Processing" accordingly.

<details>
  <summary>Screenshot </summary>

https://github.com/woocommerce/woocommerce-square/assets/67687255/1c5d1d5e-eeb5-4865-b257-b6d2f0325794

</details>


---

### Cash app > Transaction Type > Charge Virtual-Only Orders

Verify the functionality of the "Authorization" transaction type with options to charge virtual-only orders.



**Test Steps**

1. Navigate the WooCommerce setting > Payment > Cash App Pay (Square)
2. Select transaction type > Authorization
3. Select Charge Virtual-Only Orders
3. Save the changes
4. Add a virtual product to the cart and place an order with Cash App Pay.

**Expected Result**

Verify that the order payment is already charged, and the order status is updated accordingly.

<details>
  <summary>Screenshot </summary>

https://github.com/woocommerce/woocommerce-square/assets/67687255/a8233450-56ef-4723-b146-828614496169

</details>

---

### Cash app > Transaction Type > Capture Paid Orders

Verify the functionality of the "Authorization" transaction type with options to charge Capture Paid orders.

**Test Steps**

1. Navigate the WooCommerce setting > Payment > Cash App Pay (Square)
2. Select transaction type > Authorization
3. Select Charge Capture Paid Orders
3. Save the changes
4. Place an order with Cash App Pay.
5. Goto Edit order, and verify update the order status to "processing" or "Completed"

**Expected Result**

Verify that the charge for the order is captured automatically when they are changed status changed to Processing or Completed.

<details>
  <summary>Screenshot </summary>

https://github.com/woocommerce/woocommerce-square/assets/67687255/79677b39-e3fa-446c-a1de-abca0415b541

</details>

---

### Cash app > Transaction Type > Charge

**Test steps:**

1. Navigate the WooCommerce setting > Payment > Cash App Pay (Square)
2. Select transaction type > Charge
3. Save the changes
4. Place an order with Cash App Pay.

**Expected Result:**

1. Goto Edit order, and verify update the order status should be "processing" 
2. Automatically capture orders.

---

### Disable the gateway if the currency is not supported

**Test steps:**

1. Goto WordPress backend > Woocmmerce > Settings > General
2. Change Currency and Set your store up using EUR
3. Use a business location using another currency such as USD
4. See the error appear in the WP admin

**Expected Result:**
1. The Square payment method should not be available for selection or should be disabled in the payment method settings due to the currency mismatch between the store currency and the business location currency.
2. A clear error message should inform the user that Square payment is not supported 

<details>
  <summary>Screenshot </summary>

https://github.com/woocommerce/woocommerce-square/assets/67687255/988a4512-1399-4529-9a98-d8696ecb2653


</details>


---

### Buying a gift card product type using Cash App Pay

**Test steps:**

1. Create a gift card product.
1. Go to the product page on the front-end of the web store, choose "Buy a new gift card," enter details, and add the product to the cart.
1. Go to the checkout and verify that Cash App Pay is available in the listed payment methods.
1. Place an order using the Cash App Pay gateway and verify that the order is placed successfully.
1. Verify that the gift card is created and activated.
1. Verify that an email is sent to the recipient.
1. Go to the gift card product page again, choose "Add value to an existing gift card," and add the product to the cart.
1. Place an order using the Cash App Pay gateway and verify that the order is placed successfully.


**Expected result:**

1. Cash App Pay should be available as a payment option during checkout for purchasing both new gift cards and adding value to existing gift cards.
1. The order should be successfully placed using Cash App Pay.
1. The gift card should be created and activated for new purchases or topped up with additional value for existing cards.
1. An email notification should be sent to the recipient for both new gift card purchases and top-up transactions.
1. Upon completion of the orders, the gift card should reflect the purchased or added value in the user's account.
1. The transactions should be recorded accurately in the system, reflecting the correct amounts and payment status.

Note:


<details>
  <summary>Screenshot </summary>


https://github.com/woocommerce/woocommerce-square/assets/67687255/22f386f1-8233-4f58-90c4-7de218363662


</details>

Note:
Square Gift card no for sandbox testing doc [here](https://developer.squareup.com/docs/devtools/sandbox/payments)
7783 3200 0000 0000


---
### Subscription compatibility with Square

**Pre-requisites:**
Install Subscription [Extension](https://github.com/woocommerce/woocommerce-subscriptions/releases)

### Subscription product purchase with new square CC

**Test steps:**

1. Create a simple subscription product
2. Add to cart and checkout
3. Process payment with new square credit card

**Expected Result:**

1. The payment should be processed successfully using the new Square credit card.
2. The new subscription should be display under subscription

---

### Subscription product purchase with save square CC

**Test steps:**

1. Create a simple subscription product
2. Add to cart and checkout
3. Process payment with a Save square credit card

**Expected Result:**

1. The payment should be processed successfully using the new Square credit card.
2. The new subscription should be displayed under the subscription

---

### Subscription manual renewal with square CC

**Test steps:**

1. Create a simple subscription product
2. Add to cart and checkout
3. Process payment with a Save or New square credit card
4. got to particular subscription and renew with square credit card

Expected Result:

1. Manual renewal is processed successfully using the Square credit card.

---

### Change the subscription payment method

**Test steps:**

1. Goto my account > Subscription 
2. Select any subscription 
3. Navigate to Actions > Change the subscription payment method
3. Select any other square credit card and click on change payment method button

**Expected Result:**

1. The user can select a different Square credit card from the list or add a new one.
1. The payment method for the subscription is updated successfully and used for future renewal subscriptions.

<details>
  <summary>Screenshot </summary>

<img width="1008" alt="image" src="https://github.com/user-attachments/assets/562cdcbe-77c4-4753-bb0d-c9c4d2404571">

</details>

---

### Pre-order compatibility with Square

**Pre-requisites:**

1. Download and install Pre-order [extension](https://github.com/woocommerce/woocommerce-pre-orders/releases)

---

### Create a Upfront product and payment with square cc

**Test Sptes:**

1. Create a pre-order "upfront" product
2. Add to cart and checkout with Square credit card

Expected Result:
1. The payment is processed successfully using the Square credit card.

---

### Payment with cashapp on upfront products

**Test Sptes:**

1. Create a pre-order "upfront" product
2. Add to cart and checkout with Cashapp 

**Expected Result:**

1. The payment is processed successfully using the Square credit card.

---

### Create a upon release product and payment with square cc

**Test Sptes:**

1. Create a pre-order "upon release" product
2. Add to cart and checkout with Square credit card

**Expected Result:**

1. The payment is processed successfully using the Square credit card.

Note:
The simple product should be removed and a warning should show up that the product was removed and the Pre-Order product was added

---

### Guest user Creation and Payment Processing via Square Credit card During Checkout

**Preconditions:**

1. A subscription extension is installed and the subscription product is created in WooCommerce.
2. Test below both scenario with Shortcode and block base checkout
 
**Scenario 1: Guest user creation During Checkout for simple Products**

**Test Steps:**

1. Go to WooCommerce > Settings > Accounts & Privacy.
1. Disable Guest Checkout.
1. Account creation > Enable Allow customers to create an account during checkout.
1. Open an incognito browser window.
1. Visit the WooCommerce store and add a simple product to the cart.
1. Proceed to checkout and use an email address that is not associated with any existing user account on the site.
1. Choose Square credit card as the payment method.
1. Complete the checkout process.

**Expected Result:**

1. Ensure that the order is placed successfully.
1. Confirm that a new user account is created with the provided email.


**Scenario 2: Guest user creation During Checkout for Subscription Products**

**Test Steps:**

1. Go to WooCommerce > Settings > Accounts & Privacy.
1. Disable Guest Checkout.
1. Account creation > Enable Allow customers to create an account during checkout.
1. Ensure a subscription product is available in your WooCommerce store.
1. Open an incognito browser window.
1. Visit the WooCommerce store and add the subscription product to the cart.
1. Proceed to checkout and use an email address that is not associated with any existing user account on the site.
1. Choose Square credit card as the payment method.
1. Complete the checkout process.

**Expected Result:**

1. Ensure that the subscription is created successfully.
1. Confirm that a new user account is created with the provided email.

<details>
  <summary>Screenshot </summary>

<img width="1213" alt="image" src="https://github.com/user-attachments/assets/2cdbff40-8865-4e2e-83e3-31b0db8ed3fe">

</details>
---

### Guest user Creation and Payment Processing via Cash app Pay During Checkout

**Preconditions:**

1. A subscription extension is installed and the subscription product is created in WooCommerce.
2. Test below both scenario with Shortcode and block base checkout
 
**Scenario 1: Guest user creation During Checkout for simple Products**

**Test Steps:**

1. Go to WooCommerce > Settings > Accounts & Privacy.
1. Disable Guest Checkout.
1. Account creation > Enable Allow customers to create an account during checkout.
1. Open an incognito browser window.
1. Visit the WooCommerce store and add a simple product to the cart.
1. Proceed to checkout and use an email address that is not associated with any existing user account on the site.
1. Choose Cash app Pay as the payment method.
1. Complete the checkout process.

**Expected Result:**

1. Ensure that the order is placed successfully.
1. Confirm that a new user account is created with the provided email.


**Scenario 2: Guest user creation During Checkout for Subscription Products**

**Test Steps:**

1. Go to WooCommerce > Settings > Accounts & Privacy.
1. Disable Guest Checkout.
1. Account creation > Enable Allow customers to create an account during checkout.
1. Ensure a subscription product is available in your WooCommerce store.
1. Open an incognito browser window.
1. Visit the WooCommerce store and add the subscription product to the cart.
1. Proceed to checkout and use an email address that is not associated with any existing user account on the site.
1. Choose Cash app Pay as the payment method.
1. Complete the checkout process.

**Expected Result:**

1. Ensure that the subscription is created successfully.
1. Confirm that a new user account is created with the provided email.

<details>
  <summary>Screenshot </summary>

<img width="1213" alt="image" src="https://github.com/user-attachments/assets/2cdbff40-8865-4e2e-83e3-31b0db8ed3fe">

</details>

---

### Multiple Variations Support

**1. Woo SOR**

**Test Steps:**

1. Set WooCommerce as Source of Record (SOR).

2. Create a Variable Product in WooCommerce with different attribute combinations:
* 1 Custom Attribute
* 1 Taxonomy Attribute
* 2 Taxonomy Attributes
* 2 Custom Attributes
* 1 Custom + 1 Taxonomy Attribute
* 2 Taxonomy Attributes + 1 Custom Attribute

**3. Verify Auto-Sync to Square:**
* Ensure all products are automatically synced to Square without issues.
* Confirm that attributes, variations, and pricing are correctly reflected in Square.

**4. Verify Manual Sync:**
* Perform a manual sync using the "Sync" button in the plugin settings.
* Verify that all products are correctly created and updated in Square.

**5. Import Products from Square to WooCommerce:**
Import all products from Square to WooCommerce.
Confirm that attributes and variations remain intact (e.g., taxonomy attributes should not convert to custom attributes).

**6. Make Changes to Random Products and Verify Sync:**
* Add one more custom attribute to the "2 Taxonomy Attributes" product.
* Remove one taxonomy attribute from the "2 Taxonomy Attributes + 1 Custom Attribute" product.
* Add one more variation to any product.
* Remove one variation from any product.
* Change the dropdown of any variation in "1 Custom Attribute" product.
* Change the dropdown of all variations in "2 Taxonomy Attributes + 1 Custom Attribute" product.
* Add one more attribute value and update the dropdown values of each variation.

**Expected Results:**

* All product types should sync correctly between WooCommerce and Square.
* Products auto-sync without data loss or corruption.
* Manual sync functions correctly, reflecting updates in both systems.
* Imported products from Square retain their attributes and variations without modification.
* Modifications made in WooCommerce sync to Square correctly.
* Modifications made in Square sync back to WooCommerce accurately.
* No existing users are affected during testing.
* Regression testing confirms stability by creating all product types in the trunk and syncing them in the fix branch.


https://github.com/user-attachments/assets/9fa81014-002e-4ec6-942e-b34feaf24ee0



**2. Square SOR**

1. Set Square as Source of Record (SOR).

2. Create a Variable Product in square dashboard with different attribute combinations:
* 1 Custom Attribute
* 1 Taxonomy Attribute
* 2 Taxonomy Attributes
* 2 Custom Attributes
* 1 Custom + 1 Taxonomy Attribute
* 2 Taxonomy Attributes + 1 Custom Attribute

**3. Verify Auto-Sync to Square:**
* Ensure all products are automatically synced to Square without issues.
* Confirm that attributes, variations, and pricing are correctly reflected in Square.

**4. Verify Manual Sync:**
* Perform a manual sync using the "Sync" button in the plugin settings.
* Verify that all products are correctly created and updated in Square.

**5. Import Products from Square to WooCommerce:**
Import all products from Square to WooCommerce.
Confirm that attributes and variations remain intact (e.g., taxonomy attributes should not convert to custom attributes).

**6. Make Changes to Random Products and Verify Sync:**
* Add one more custom attribute to the "2 Taxonomy Attributes" product.
* Remove one taxonomy attribute from the "2 Taxonomy Attributes + 1 Custom Attribute" product.
* Add one more variation to any product.
* Remove one variation from any product.
* Change the dropdown of any variation in "1 Custom Attribute" product.
* Change the dropdown of all variations in "2 Taxonomy Attributes + 1 Custom Attribute" product.
* Add one more attribute value and update the dropdown values of each variation.

**Expected Results:**

* All product types should sync correctly between WooCommerce and Square.
* Products auto-sync without data loss or corruption.
* Manual sync functions correctly, reflecting updates in both systems.
* Imported products from Square retain their attributes and variations without modification.
* Modifications made in WooCommerce sync to Square correctly.
* Modifications made in Square sync back to WooCommerce accurately.
* No existing users are affected during testing.
* Regression testing confirms stability by creating all product types in the trunk and syncing them in the fix branch.


https://github.com/user-attachments/assets/743e0618-36de-40b5-9792-5727bf9b0655

---

### Attribute Values Length & Count Validation with Square Sync

**Test Steps:**

1. Create a product in WooCommerce with one attribute containing 6 values, each value having 50+ characters (e.g., “Very long attribute value name that exceeds typical length for testing purposes”).
2. Confirm that no error is displayed
3. Save the product and verify sync with Square is successful (since only 6 values are present, which is below the 250 limit).
4. Now, create another product with the same attribute but add 251+ values (you can quickly generate by pasting "Red | " multiple times).
5. Save and check validation – confirm that the error message is displayed correctly.

**Expected Results:**

1. For 6 values (even if each >50 characters): No error, product syncs successfully.
2. For 251+ values: Validation error is displayed as expected.

ref - Issue link
https://linear.app/a8c/issue/SQUARE-147/attribute-limitation-is-250-values-but-plugin-js-checks-string-not

---

### Opt-in setting for bidirectional order sync

**Test Steps**

1. Go to WP Admin → WooCommerce → Settings → Square → enable the Order Fulfillment Sync setting.
1. Place an order in WooCommerce.
1. Fulfill the order in the Square Dashboard.
1. Wait 15 minutes, or manually run the wc_square_sync_orders event from Action Scheduler.
1. Goto that particular order edit order → Order notes should include a direct link to the Square Order ID, with shipping details
1. WooCommerce order status should update to “Completed”.
1. Disable the Order Fulfillment Sync setting.
1. Place another order in WooCommerce.
1. Check Action Scheduler for pending actions.
1. Edit the WooCommerce order, Order notes should include a direct link to the Square Order ID.
1. Order should sync to Square but no fulfillment option should be available. Square order status should be “In Progress”.

**Expected Result:**

1. The setting is enabled successfully.
1. The WooCommerce order syncs to Square and is available for fulfillment.
1. The order status in Square updates to “Fulfilled.”
1. The WooCommerce order status updates to “Completed.”
1. The setting is disabled successfully.
1. The order syncs to Square, but no fulfillment option is available.
1. Order notes include a direct link to the Square Order ID.

<details>
  <summary> Video </summary>

https://github.com/user-attachments/assets/e693e3d8-1055-4b6f-954d-2fec82698898

https://github.com/user-attachments/assets/be403c32-b718-4ed7-965c-d5fa20a2990b

</details>

---

### Order Fulfillment Sync Opt-in Setting

**Test Steps:**

1. Go to WooCommerce → Settings → Square.
1. Set Sync Settings to Disabled.
1. Verify the Order Fulfillment Sync setting is still visible and can be enabled.
1. Enable Order Fulfillment Sync and click Save changes.
1. Verify the setting persists after saving.
1. Set Source of Record (SOR) to Square.
1. Repeat steps 3–5.
1. Set Source of Record (SOR) to WooCommerce.
1. Repeat steps 3–5.
1. Place a test order and confirm order sync works only when the Opt-in setting is enabled.
1. Disable the setting and place another order to confirm sync does not occur.

**Expected Results:**

1. The Order Fulfillment Sync setting is visible even when Sync Settings are disabled.
1. The setting can be enabled/disabled and persists after saving.
1. With SOR = Square, order sync only works when Opt-in is enabled.
1. With SOR = WooCommerce, order sync only works when Opt-in is enabled.
1. When the setting is disabled, no order sync should occur regardless of SOR selection.

<details>
  <summary> Screenshot </summary>

**SOR - Woo**
<img width="3024" height="5242" alt="image" src="https://github.com/user-attachments/assets/5039620e-7f75-484c-97ad-f080d6958beb" />

**SOR - Square**
<img width="3024" height="5936" alt="image" src="https://github.com/user-attachments/assets/24f11741-5543-44d6-8cf9-41e793850f66" />

**SOR - Disable**
<img width="3024" height="4582" alt="image" src="https://github.com/user-attachments/assets/1f0234a5-dad5-4ca5-ad94-ca58c4615acf" />

</details>


### Debug Mode

**Test Step:**

1.Login to WordPress as Admin.
2.Navigate to WooCommerce → Settings → Square.
3.Locate the Debug Mode setting.
4.Click on the Debug Mode dropdown.
5.Verify the available options.
6. Perform a payment transaction (sandbox mode).

**Expected Result:**
When enabled, the selected option from the dropdown will determine what gets logged (API requests, responses, and errors) in the WooCommerce logs.

<details>
  <summary> Screenshot </summary>

<img width="1371" height="788" alt="image" src="https://github.com/user-attachments/assets/9db8cd9a-ca9c-45cd-8d45-00a3b7dd2657" />

</details>


---

### Square Discount Codes (Coupons) [Phase 1] [PR #440](https://github.com/woocommerce/woocommerce-square/pull/440)

**Pre-requisites**
1. Connect WooCommerce Square using a Square account that has DISCOUNT_CODES_READ and DISCOUNT_CODES_WRITE scopes (otherwise an admin notice should appear instructing you to disconnect/reconnect).
2. Create one valid Square discount code (e.g., 10% off) and one over-discount code that would make an order zero or less (e.g., 50% off).
Note: Square discount code APIs are not available in the Square sandbox for this feature, so run this test using the Square Production connection. ([PR #440](https://github.com/woocommerce/woocommerce-square/pull/440))

**Test Steps**
1. Go to WooCommerce → Settings → Square.
2. Find “Square Discount Codes” section and enable:
3.Enable Square Discount Codes
4. Process Square Discount Codes at checkout
5. Click Save changes.
6. Go to the Cart and apply the valid Square discount code (enter it in the coupon field and apply).
7. Proceed to Checkout and ensure you’re paying with the Square payment gateway.
8. Place the order successfully.
9. Verify mutual exclusivity:
- With the Square discount code applied, try applying a WooCommerce coupon.
- Remove the Square discount code, then apply the WooCommerce coupon and confirm it works.
- Re-apply the Square discount code and confirm WooCommerce coupon no longer applies.
10. Verify zero-total rejection:
- Remove the valid code and apply the over-discount code (the one that would make the total zero or less).
- Confirm the code is rejected/removed and the cart total does not become zero/negative.
(Optional) Disable Square Discount Codes in settings and repeat step 4–6 to confirm Square codes are not processed when the feature is off.
(Optional) Add this filter to opt-out from Square coupon processing and repeat steps 4–6:

`add_filter( 'woocommerce_square_enable_discount_codes', '__return_false' );`

**Expected Results**

1. The Square discount code is accepted only when Square codes are enabled in plugin settings.
2. The discount amount calculated by Square is reflected in WooCommerce cart/checkout totals, and the order completes successfully.
3. Square discount codes are mutually exclusive with WooCommerce coupons (only one type applies at a time).
4. If a Square discount would make the order total zero or less, the code is rejected/removed, an error notice is shown, and the cart total remains unchanged.
5. When Square Discount Codes are disabled (or the filter opts out), applying a Square discount code does not apply at checkout; WooCommerce coupons behave normally.

---

# Prevent Square sync errors from interrupting checkout and refunds for orders paid via other gateways

**Feature area:** WooCommerce Square — Inventory Sync
**Related:** [SQUARE-167](https://linear.app/a8c/issue/SQUARE-167/sync-error-interrupting-payment-flow)

---

## TC-1: Checkout completes even if Square inventory sync fails

**Preconditions:**
- Site connected to a Square account
- Square set as System of Record, Inventory Sync enabled
- A simple product synced with Square, with stock available, but its Square link is broken/invalid

**Steps:**
1. Add the product to the cart
2. Go to checkout and pay using any non-Square payment method (e.g. Cash on Delivery, WooPayments, etc.)
3. Complete the order

**Expected Result:**
- Checkout completes successfully with no errors shown to the customer
- Order status is **Processing**
- In WooCommerce > Status > Logs (square source), a log line appears starting with:
  `Square inventory sync failed for order from other gateway`
- The order itself is not affected — it is not marked as Failed


## TC-2: Refund completes even if Square inventory sync fails

**Preconditions:**
- An existing order (created as in TC-1) with a broken Square link on the product, paid via a non-Square method

**Steps:**
1. Open the order in WP Admin
2. Refund the item and check "Restock refunded items"
3. Submit the refund

**Expected Result:**
- The refund completes successfully and stays attached to the order (it is not lost or deleted)
- Order status updates to Refunded
- Stock is restocked
- In WooCommerce > Status > Logs (square source), a log line appears starting with:
  `Square inventory sync failed for refund`


## TC-3: Square-paid orders are unaffected

**Preconditions:**
- A simple product correctly synced with Square (valid Square link), with stock available

**Steps:**
1. Add the product to the cart
2. Go to checkout and pay using the **Square** payment method (Credit Card)
3. Complete the order

**Expected Result:**
- Checkout completes successfully with no errors
- Order status is **Processing**
- Order notes show a successful Square payment (Square Order ID, charge approved)
- Stock is reduced by the correct amount
- No sync-failure log lines appear for this order


## Notes 

- To simulate a broken Square link on a product (for TC-1 and TC-2), run:
`wp post meta update <product_id> _square_item_variation_id BROKENID123456789012345678`

- To fix the link again (for TC-3), either delete that meta value and re-sync the product, or use a different product that was never broken.

---