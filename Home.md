# Overview

In Magento, tax calculation typically occurs during checkout but may also happen at other times as well (e.g., shopping cart). This extension will calculate tax via the AvaTax API as soon as the customer submits a postal code, either via the "Estimate Shipping and Tax" form on the cart or via the "Shipping Address" form during the checkout process. When an order is placed, the amount of tax for that order is calculated by AvaTax, but the tax "record" is not immediately recorded in AvaTax. Since Magento supports multiple invoices and multiple credit memos for the same order, orders are not recorded as a whole in AvaTax. Tax amounts are calculated for the order when the customer places the order, but nothing is recorded in AvaTax until a new invoice or credit memo is created. Refer to the eCommerce chart on [this AvaTax documentation page](https://developer.avalara.com/avatax/use-cases/) for a visualization of the process. 

A cron task runs every five minutes to send invoices and credit memos to AvaTax. The status of each pending item can be found in the AvaTax Queue in **STORES > AvaTax Queue**. The Magento CRON must be configured in order for the extension to work properly. If you're testing the extension in an environment is not configured (such as a development or staging environment), you can manually process they queue by clicking the "Process Queue Now" button on the **STORES > AvaTax Queue** page.

## Support

For support with your AvaTax account, please visit [avalara.com/technical-support](http://www.avalara.com/Technical-Support). This software will not work unless you have a valid AvaTax account. To obtain the required account information, please contact your Avalara representative.

## Prerequisites

* Active AvaTax account with a company setup, including applicable nexuses
* Magento running on a server that has the following:
    * Properly configured CRON job
    * The OpenSSL and SoapClient PHP extensions (required by the AvaTax library)

## Versions

This extension supports Magento Open Source and Commerce version 2.1.x and 2.2.x.

# Getting Started Guide

## 1. Installation

### 1.A — Install using Composer

**Important:** Installation must be performed by an experienced Magento developer and these instructions assume that is the case. Installation support can only be provided to developers.

1. Run these commands in your root Magento installation directory (this extension is [registered on Packagist](https://packagist.org/packages/classyllama/module-avatax)):
    ```bash
    composer require classyllama/module-avatax
    bin/magento module:enable --clear-static-content ClassyLlama_AvaTax
    bin/magento setup:upgrade
    bin/magento cache:flush
    ```
2. If you are deploying the extension to a production environment, follow the [devdocs.magento.com deployment instructions](http://devdocs.magento.com/guides/v2.0/howdoi/deploy/deploy-to-prod.html#deploy-prod)

### 1.B — Install by copying files

**Important:** Installation must be performed by an experienced Magento developer and these instructions assume that is the case. Installation support can only be provided to developers.

1. Create an `app/code/ClassyLlama/AvaTax` directory in your Magento installation.
2. Download the latest "Source code" from this page: [https://github.com/classyllama/ClassyLlama_AvaTax/releases](https://github.com/classyllama/ClassyLlama_AvaTax/releases )
3. Extract the file and copy the contents of the ClassyLlama_AvaTax-XXX directory into the `app/code/ClassyLlama/AvaTax` directory.
4. Make sure the [Avalara AvaTax PHP library](https://github.com/avadev/AvaTax-Calc-SOAP-PHP/tree/v15.5.1.0) is installed as the module depends on it.
    ```bash
    composer require avalara/avatax:15.5.2.0
    ```
5. To confirm the Avalara AvaTax library exists check for the presence of `vendor/avalara/avatax` in your Magento installation directory. NOTE: You **should** use Composer to download the avalara/avatax dependency because files in the `vendor` directory only get loaded by PHP if the dependencies were installed via Composer. If for whatever reason you're unable to use Composer to install extensions, you can review this [Github issue](https://github.com/classyllama/ClassyLlama_AvaTax/issues/62) for a workaround.
6. Run following commands from your root Magento installation directory
    ```bash
    bin/magento module:enable --clear-static-content ClassyLlama_AvaTax
    bin/magento setup:upgrade
    bin/magento cache:flush
    ```
7.  If you are deploying the extension to a production environment, follow the [devdocs.magento.com deployment instructions](http://devdocs.magento.com/guides/v2.0/howdoi/deploy/deploy-to-prod.html#deploy-prod)

## 2. Configuration

1.  In the Magento admin, go to **STORES > Settings > Configuration > SALES > Shipping Settings**. Click on the **Origin** section. Enter the address that will be used as the origin or "Shipped From" location in AvaTax's tax calculation.
2.  In the Magento admin, go to **STORES > Settings > Configuration > SALES > Tax**. Click on the **AvaTax Settings** section.
3.  Review each of the options in this section and input the appropriate value. This is [a screenshot of the configuration options.](images/configuration_screenshot_1.1.0.png)
4.  The comment text underneath each of the options in this section should explain the purpose of the setting, but here are some notes about some of the settings:
    *   **Data Mapping — Shipping SKU, Adjustment Refund SKU, Adjustment Fee SKU, Gift Wrap Order SKU, Gift Wrap Items SKU, and Gift Wrap Printed Card SKU:** SKUs sent to AvaTax for the associated event. For example, when tax is requested for a single-product order sent to state X, it's possible state X charges tax on shipping so two "products" will be sent in the request: one for the cart item and another for shipping. The correct shipping tax code (FR020100) will always be sent; however, this allows you to customize the SKU in case you want to add custom functionality in your AvaTax dashboard. The same is true when creating a Credit Memo with an adjustment refund or fee in the Magento Admin.
    *   **Set Seller as Importer of Record for Global Transactions:** By default, Avalara will use the origin address when calculating sales tax for global transactions (generally resulting in a $0.00 tax amount). Enabling this setting will cause Avalara to calculate sales tax based on the destination address for countries indicated as taxable in the "Taxable Countries" selector. For more information on what it means to be the "Importer of Record", visit the [Avalara Help Center](https://help.avalara.com/000_Avalara_AvaTax/Manage_Transactions/Manage_Place_of_Supply_settings).

## 3. Product Tax Codes

Many merchants will not need to use product tax codes. Refer to the [AvaTax documentation](https://help.avalara.com/000_AvaTax_Calc/000AvaTaxCalc_User_Guide/051_Select_AvaTax_System_Tax_Codes/Tax_Codes_-_Frequently_Asked_Questions) to learn about tax codes. Consult with your Avalara representative if you are uncertain whether you need to use them. 

Native Magento has builtin "Tax Classes" (not be confused with AvaTax's "Tax Codes") and it uses those Tax Classes for its internal tax calculation via Tax Rules. If you are using the AvaTax extension for tax calculation then you should not setup Tax Rules, however this extension does use Tax Classes in order to associate Magento products with AvaTax Tax Codes.

1. In the Magento admin, go to **STORES > Product Tax Classes**.
    1. Click the "Create New Tax Class" button.
    2. Enter a "Class Name" (can be anything you want) and an "AvaTax Tax Code".
    3. Click "Save Tax Class".
2. In the Magento admin, go to **CATALOG > Products**.
    1. Select the product that you want to associate with your newly created Tax Class.
    2. In the "Tax Class" dropdown, select your newly created Tax Class and click "Save".
3. Now, when this product is sent to the AvaTax API, the associated "AvaTax Tax Code" will be sent in the "TaxCode" field.
4. Follow the steps above for all of the AvaTax Tax Codes that you want to use in Magento.

## 4. Use UPC Attribute as Item Code

AvaTax has support for using a UPC as a Item Code, although this is only relevant for certain product categories (apparel, etc). To send UPC codes as Item Code, follow these steps:

1. Create a product attribute that will store the UPC code for your products. The attribute type must be "text".
2. In the Magento admin, go to **STORES > Settings > Configuration > SALES > Tax**.
    1. Click on the **AvaTax Settings** section.
    2. Select your UPC attribute from the **UPC Attribute To Use As Item Code** dropdown.
    3. Click "Save Config".
3. Now, when a product is sent to the AvaTax API, if that product has a value in the UPC attribute, it will be sent in the "ItemCode" field.

## 5. Customer Usage Type (or Entity Use Code)

Many merchants will not need to use Customer Usage Type. Unless you have customers with special tax exemptions, you most likely do not need to set this up. If you are unsure, contact your AvaTax representative for more information or refer to the [AvaTax documentation](https://help.avalara.com/kb/001/What_are_the_exemption_reasons_for_each_Entity_Use_Code_used_for_Avalara_AvaTax%3F). "Entity Use Code" is synonymous with "Customer Usage Type".

1. In the Magento admin, go to **STORES > Customer Tax Classes**.
    1. Click the "Create New Tax Class" button.
    2. Enter a "Class Name" (can be anything you want) and select the appropriate value from the "AvaTax Customer Usage Type" dropdown.
    3. Click "Save Tax Class"
2. In the Magento admin, go to **STORES > Customer Groups**.
    1. Either create a new Customer Group or select an existing one.
    2. In the "Tax Class" dropdown, select your newly created Tax Class and click "Save".
3. In the Magento admin, go to **CUSTOMERS > All Customers**.
    1. Edit the customer that you want to associate with the Customer Usage Type.
    2. Click the "Account Information" tab.
    3. Select the appropriate Customer Group from the "Group" dropdown.
4. Now, when this customer places an order, the associated Customer Usage Type will be sent to the AvaTax API in the "CustomerUsageType" field.

If you are utilizing customer groups in a way that mixes taxable and tax exempt customers within the same group(s), then you would need to consider custom development to accommodate exempting specific customers from sales tax. A possible solution is the introduction of a plugin for the [_\ClassyLlama\AvaTax\Helper\TaxClass::getAvataxTaxCodeForCustomer_](https://github.com/classyllama/ClassyLlama_AvaTax/blob/develop/Helper/TaxClass.php) method that could read the value of a custom attribute for a customer and replace the CustomerUsageType for the customer’s assigned customer group with the appropriate value (e.g. ‘F’ = Religious/Education) to achieve tax exempt status for the lookup.

## 6. AvaTax Queue

The AvaTax Queue functionality only works when **Tax Mode** is set to **Estimate Tax & Submit Transactions to AvaTax.** The following section assumes that AvaTax queueing is enabled. To view the AvaTax Queue, in the Magento admin, go to **STORES > AvaTax Queue**. 

When invoices and credit memos are created in Magento, new records are added to the AvaTax Queue with a "pending" status. If a CRON job is properly configured, then every 5 minutes, all pending records will be submitted to AvaTax with a "Document Type" of "Sales Invoice" or "Return Invoice", depending on whether the record is a Magento invoice or credit memo (respectively). If there are errors submitting the record, Magento will attempt to resend the record for the number of times configured in the **Max Queue Retry Attempts** field. 

If you are in a development or staging environment and don't have a CRON job setup, you can manually send queued records to AvaTax using the "Process Queue Now" button on the **STORES > AvaTax Queue** page.

### 6.A — Unbalanced Queue Items

Occasionally you may see queue items with a "Queue Status" of "Complete" and a "Message" of something like "Unbalanced Response - Collected: 11.8400, AvaTax Actual: 11.86". In order to understand what an unbalanced queue item is, you need to understand the Magento/AvaTax tax calculation workflow (the example is for an invoice, but same thing applies to credit memos):

* Customer goes through checkout process and provides shipping address.
* Magento connects to AvaTax's API to retrieve tax rates.
* Magento applies AvaTax's tax rates to shopping cart (i.e., quote).
* Customer places order.
* Magento copies AvaTax tax rates from shopping cart to order.
* Depending on how the order's payment method is configured, an invoice will either be created at the time of order creation or at some later point. Whenever the invoice is created, Magento will copy the tax values from the order to the invoice. In situations where multiple invoices are created per order, Magento will do the best it can of evenly splitting the tax from the order to the invoices for that order.
* Once an invoice is created, it gets added to the AvaTax Queue and the invoice information is submitted to the AvaTax API and the tax amount for that new API request is returned to Magento.
* Magento then compares the tax amount from the new API request to the amount of tax that Magento copied from the order. If the amounts match (most common scenario), then the queue item is set to "Complete" with no message. If the amounts don't match, the queue item is set to "Complete" and a message will be added indicating that the amounts are unbalanced. This is a screenshot of both a balanced and an unbalanced queue
[[images/avatax_queue.png]]  

These are the most common reasons an invoice or credit memo could become unbalanced:

* Multiple invoices/credit memos are created for an order and there are slight differences in how Magento copies tax from the order vs how AvaTax calculates tax for the invoice/credit memo.
* Since tax rates and configurations can change, the tax amount of orders can also change from the time the customer checks out and when orders are invoiced.

If an invoice or credit memo is unbalanced, a comment will be added to the order with the same unbalanced information that is present on the "AvaTax Queue" grid "Message" column (this is important since queue records are eventually deleted). This extension adds two tables to the Magento database (specifically the _sales_ database when using [Magento Enterprise's split database mode](http://devdocs.magento.com/guides/v2.1/config-guide/multi-master/multi-master.html)): `avatax_sales_creditmemo` and `avatax_sales_invoice` 

For reference, here is a screenshot of the `avatax_sales_invoice` table with some example entries:  

[[images/avatax_sales_invoice.png]]  

These tables are not used for anything, but if you need to generate custom reports on unbalanced amounts, you can use these fields within each:

* `parent_id` – This links this row to the sales\_invoice or sales\_creditmemo tables, based on the "entity\_id" field of those tables.
* `is_unbalanced` – Set to “1” if the record is unbalanced and “0” if the record is balanced.
* `base_avatax_tax_amount` – The amount of tax that AvaTax calculated for the invoice or credit memo.

Note: An entry is not made in these tables for an invoice or credit memo until it has been submitted to AvaTax. 

Note: Prior to version 0.4.0 of this extension, two fields (avatax\_is\_unbalanced and base\_avatax\_tax\_amount) were added to the sales\_invoice and sales\_creditmemo tables that tracked this information. Per the [0.4.0 release notes](https://github.com/classyllama/ClassyLlama_AvaTax/releases/tag/0.4.0), if a merchant upgrades to 0.4.0, the columns on those tables will be migrated to the avatax\_sales\_invoice and avatax\_sales\_creditmemo tables mentioned above.

## 7. AvaTax Logging

The logging functionality built into this extension is for debugging purposes. If you are experiencing issues with this extension, you can review the logs to see if they provide any details about the issues you are experiencing. 

This extension can log information in two locations: In files (in the var/log/ directory) and/or in the database (in **STORES > AvaTax Logs**), depending on the logging settings you have configured in **STORES > Settings > Configuration > SALES > Tax > AvaTax Settings > Logging Settings**.

## 8. Address Validation

This extension implements address validation in nearly every area where an address can be entered:

* Frontend Checkout
* Frontend add/edit customer address
* Backend order creation
* Backend add/edit customer address

The following sections explain how address validation works in the four areas listed above. Note: Address validation is not enabled for virtual orders (orders where only a billing address is required).

### 8.A — Frontend Checkout

When a guest or a signed in customer proceeds from the **Shipping** step to the **Review & Payment** step, the address they submitted will be sent to AvaTax to be validated. 

If the configuration setting "Allow User To Choose Original (Invalid) Address" has been set to "Yes", both the Suggested Address and Original Address will be displayed:  

[[images/address_validation_with_choice.png]]  

If the configuration setting "Allow User To Choose Original (Invalid) Address" has been set to "No", only the valid address will be displayed to the user:  

[[images/address_validation_without_choice.png]]  

If a signed in customer is checking out and their address gets validated, the address the customer selected will automatically be set to the suggested address once the customer proceeds to the "Review & Payment" step. If the customer selects the original address, their customer address will be updated to that address. This will happen every time the user selects a different address. 

If the user submits an address that AvaTax cannot validate, an [error message](https://help.avalara.com/kb/001/Common_Error_Messages_returned_with_GetTax_and_Validate_Requests#Common_Error_Messages) will be displayed to give some indication to the user that their address may be incorrect. This does not disrupt the checkout process:  

[[images/address_validation_unable_to_validate.png]] 
 
If the address is already valid or if the address is from a country that is not on the list of "Enabled Countries" for address validation, nothing will be displayed to the user. 

If the user clicks the "edit your address" or "click here" links in the instructions, they will be navigated back to the "Shipping" step. 

**Frontend Checkout Caveats**

* If a customer selects the suggested address and goes back to the shipping step, the customer address in the database will be validated but the address displayed to the customer will not appear to be validated. If they leave that address selected and proceed to the **Review & Payment** step, they will see no option to "Verify Your Address" and the valid address will already be assigned to the quote.
* Refreshing the page on the **Review & Payment** step removes the "Verify Your Address" section. The address that was selected before the refresh will be the shipping address on the quote. This also has the effect of negating the first caveat. The user still has the ability to progress to the first step and submit a different address for validation but the address the initially submitted will already be valid so they will not see the "Verify Your Address" section after progressing to the **Review & Payment** step.
* New addresses created by a signed in customer will not be validated until they progress from the **Shipping** step to the **Review & Payment** step.
* Address validation for multi-address checkout is not available.

### 8.B — Frontend Add/Edit Customer Address

When a customer is adding or editing an address tries to save that address, they will be presented with a modal displaying this "Verify Your Address" form:  

[[images/address_validation_customer_edit_address.png]]  

If the customer clicks the "x" icon, the "edit your address" link, or the "Edit Address" button, the modal will close and the form will not be submitted. If the customer clicks "Save Address" with the suggested address selected, the fields which are highlighted will be updated in the form and the form will be submitted. Otherwise, the original address will be submitted without any modifications to the form fields. If the config field "Allow User To Choose Original (Invalid) Address" is set to "No", and the customer clicks save address, the valid address will be submitted. If the API response returns an error, that error will be displayed to the customer just as it is in the checkout. The customer will then have the option of either editing their address or saving it. If the address is not located inside one of the enabled countries or is already valid, nothing will be displayed to the user and the form will be submitted normally.

### 8.C — Backend Add/Edit Customer Address

Address validation in this area is triggered by clicking the "Validate Address" button at the bottom of an address form: 

[[images/address_validation_backend_edit_address.png]]  

If the address is already valid, a success message will appear displaying the message "This address is already valid". If the address is not from one of the enabled countries, an error message will appear displaying the message "Address validation is not enabled for the country you selected". After the address has been validated, the suggested address will automatically be selected and the form will be updated. Selecting either address will update the form with that address. Clicking the "edit your address" link will scroll to the top of the page. 

If the address is unable to be validated (see screenshot below), a message will be displayed indicating the reason why the validation failed (e.g. "An exact street name match could not be found" or "The address number is out of range"). The customer address can be revised by clicking the provided link; saving the customer record at this point will save the address as entered.  

[[images/Veronica_Costello__Customers__Customers__Magento_Admin_2017-04-26_10-08-51.png]]

### 8.D — Backend Order Creation

Address validation in this area is also triggered by clicking the "Validate Address" button of the bottom of the Billing or Shipping Address forms. If "Same As Billing Address" is checked, the "Validate Address" button will not exist below the Shipping Address form. After the "Validate Address" button is clicked, a modal will appear displaying the same form that is displayed in the frontend add/edit customer address area:  

[[images/address_validation_admin_order_creation.png]]  

If the address is already valid, a success message will appear displaying the message "This address is already valid". If the address is not from one of the enabled countries, an error message will appear displaying the message "Address validation is not enabled for the country you selected". 

**Backend Checkout Caveats**

* If an admin is editing an existing order and they edit the "Shipping Address" or "Billing Address", form validation is not available. This use case is not supported by this extension.

## 9. VAT Tax

AvaTax supports calculating VAT tax, assuming you have AvaTax with Global Calculation. If a customer places an order in a jurisdiction with VAT taxing, then this extension will calculate the appropriate amount of tax to charge. However this extension only calculates tax once a customer has provided their postal code, either via the "Estimate Shipping and Tax" section on the cart or by providing their shipping address in the checkout process. Since many VAT taxing jurisdictions require that VAT tax must be displayed anywhere product prices are displayed, you must use Magento's native tax calculation to handle tax calculation in the catalog (product listing, product detail, search, etc) and then AvaTax will take over the calculation once the customer has provided a postal code. 

If you need to display product prices including VAT tax, you should follow the steps in the [Magento documentation](http://docs.magento.com/m2/ce/user_guide/tax/vat-validation-configure.html) to configure your site to charge VAT tax. Once you have done that, Magento's native tax calculation will be used until the user has provided a postal code, at which point AvaTax will be used to determine VAT tax calculation.

## 10. Magento Order and Invoice Numbers

If you're using AvaTax with a "Tax Mode" of "Estimate Tax & Submit Transactions to AvaTax", when Invoices or Credit Memos get sent to AvaTax, the Invoice/Credit Memo number will be sent in the "Purchase Order No" field and the Magento Order Number will get sent in the "Reference Code" field. See this screenshot of the AvaTax interface for an example of where to find these numbers: 
 
[[images/avatax_sales_numbers.png]]

# Pre-Launch Sales Record Cleanup

If you have installed the AvaTax extension in a development/testing environment and are planning on deleting orders, invoices, credit memos, etc before launching your site (for example, [see these queries](http://stackoverflow.com/a/39415254/2726785)), when you delete those records, you'll also want to delete all records from the following tables. This is important in order to avoid errors when records are inserted into the `avatax_queue` tables.

```sql
-- Truncate AvaTax tables
TRUNCATE TABLE `avatax_queue`;
TRUNCATE TABLE `avatax_log`;
```

# Important Notes

* Magento discounts are subtracted from the price before the total amount is sent to AvaTax to retrieve tax information. AvaTax is not sent any information about the discount amount, as the AvaTax 15 API does not support itemized discounting the way Magento does.
* The extension has been tested in multiple currencies.
* Transaction IDs in AvaTax are mapped to Magento's invoice and credit memo numbers.
* Default tax reporting in Magento displays tax collected by each tax rule you created in the system. However, when using AvaTax, Magento tax rules are not used; instead, tax rules and calculations are configured within AvaTax. Because of this, Magento's tax report will (correctly) show that there are no Magento tax rules collecting tax. A full tax report suite is available within your AvaTax dashboard.
* If you've customized checkout at all, it is your responsibility to confirm the continued functionality of Address Validation.
* AvaTax will only accept an invoice ID and credit memo ID once per store. Thus if you're testing in environments that are capable of duplicating those values, be careful to increment those values in Magento or create new test stores in AvaTax.

# Common Problems

### Problem #1

After installing extension, you get an error like this:
```
PHP Fatal error: Class 'SoapClient' not found in /vendor/avalara/avatax/AvaTax/DynamicSoapClient.php on line 21
```

Solution: You'll need to install the PHP SoapClient library, per the [prerequisites](#prerequisites) section.

# Known Issues

* Gift Wrapping and Multi-Address Checkout - If a customer checks out using the multi address checkout, uses multiple ship-to addresses, and adds gift wrapping to any of the items, once the customer places the order, the "totals" section for each of the resulting orders will contain the gift wrapping price, regardless of whether that order contains gift wrapping.

# Release Notes

See this page for release notes: [https://github.com/classyllama/ClassyLlama_AvaTax/blob/master/CHANGELOG.md](https://github.com/classyllama/ClassyLlama_AvaTax/blob/master/CHANGELOG.md)

# Troubleshooting

Before contacting support, performing the following steps to increase the extension’s logging level and review the logged details of an API request may reveal what the underlying issue is; and if not, may still provide helpful information for troubleshooting: 

**Increase AvaTax’s Database logging level**

* In the backend, navigate to **STORES > Configuration > SALES > Tax > AvaTax Settings**
* Scroll down to the _Logging Settings_ section and change the following settings:
    * _Database Log Level_ = Debug
    * _Database Log Detail_ = Extra  
[[images/Configuration__Settings__Stores__Magento_Admin_2017-09-03_20-45-22.png]]

Reproduce the issue that is being experienced on the site and then retrieve the API request’s details: 

**Retrieve the API details for the AvaTax call(s)**

* In the backend, navigate to **STORES > AvaTax Logs**
* Locate the log entry for the SOAP call that matches the test case and click the _View_ link  
[[images/AvaTax_Logs__Taxes__Stores__Magento_Admin_2017-09-03_20-48-18.png]]

Reviewing the details of the _Request_ and _Result_ sections can reveal errors that may not be presented on the frontend.

* If you are getting no tax results, check for an error such as an expired Avalara account.
* If the tax results don’t match what is expected, check the address values being sent in the request.  
[[images/2017-08-01_130753__Taxes__Stores__Magento_Admin_2017-09-03_20-52-04.png_1423792_2017-09-03_20-58-22.png]]  
* Also check the item(s) being sent in the request   
[[images/2017-08-01_130753__Taxes__Stores__Magento_Admin_2017-09-03_21-01-04.png]]  

_Note: If this is a production environment, be sure to change the logging settings back to the recommended values to prevent excessive logging._ 

When requesting support for the extension, including the _Request_ and _Result_ details in the support request may result in a quicker resolution.

# Uninstall Extension

1. Run this command in the root of your Magento installation directory: `bin/magento module:uninstall ClassyLlama_AvaTax`
2. If you installed the module using Composer, run these commands in the root of your Magento installation directory:
    ```bash
    composer remove classyllama/module-avatax
    composer remove avalara/avatax
    ```

    If you installed the module by copying files, run these commands in the root of your Magento installation directory:
    ```bash
    rm -rf app/code/ClassyLlama/Avatax
    composer remove avalara/avatax
    ```

3. Run the following queries in your Magento database:
    ```bash
    -- Remove AvaTax tables (these tables will be in the sales database in split-database mode)
    DROP TABLE `avatax_queue`;
    DROP TABLE `avatax_log`;
    DROP TABLE `avatax_sales_creditmemo`;
    DROP TABLE `avatax_sales_invoice`;
    
    -- Remove column from Tax Class table
    ALTER TABLE `tax_class` DROP COLUMN `avatax_code`;
    
    -- Remove columns from Creditmemo table (this is only relevant for versions of the extension older than 0.4.0)
    ALTER TABLE `sales_creditmemo` DROP COLUMN `avatax_is_unbalanced`;
    ALTER TABLE `sales_creditmemo` DROP COLUMN `base_avatax_tax_amount`;
    
    -- Remove columns from Invoice table (this is only relevant for versions of the extension older than 0.4.0)
    ALTER TABLE `sales_invoice` DROP COLUMN `avatax_is_unbalanced`;
    ALTER TABLE `sales_invoice` DROP COLUMN `base_avatax_tax_amount`;
    ```