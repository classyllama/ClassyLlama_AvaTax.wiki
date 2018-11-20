# Table of Contents

- [Getting Started](#getting-started)
  * [Support](#support)
  * [Prerequisites](#prerequisites)
  * [Supported Magento Versions](#supported-magento-versions)
  * [Installation](#installation)
    + [Install via Composer](#install-via-composer)
    + [Install by Copying Files](#install-by-copying-files)
  * [Configuration](#configuration)
  * [Important Notes](#important-notes)
- [Common Problems](#common-problems)
  * [Soap Client Not Found](#soap-client-not-found)
- [Known Issues](#known-issues)
- [Release Notes](#release-notes)
- [Pre-Launch Sales Record Cleanup](#pre-launch-sales-record-cleanup)
- [Uninstall Extension](#uninstall-extension)
- [Troubleshooting](#troubleshooting)

# Getting Started

## Support

For support with your AvaTax account, please visit [avalara.com/technical-support](http://www.avalara.com/Technical-Support). This software will not work unless you have a valid AvaTax account. To obtain the required account information, please contact your Avalara representative.

## Prerequisites

- Active AvaTax account with a company setup, including applicable nexuses
- Magento running on a server that has the following:
  - Properly configured CRON job
  - The OpenSSL and SoapClient PHP extensions (required by the AvaTax library)

## Supported Magento Versions

Refer to [README](https://github.com/classyllama/ClassyLlama_AvaTax#magento-version-support) for supported versions/editions.

##  Installation

### Install via Composer

This is the recommended installation method as it allows you to easily update the extension in the future.

**Important:** Installation must be performed by an experienced Magento developer and these instructions assume that is the case. Installation support can only be provided to developers.

1. Run these commands in your root Magento installation directory (this extension is [registered on Packagist](https://packagist.org/packages/classyllama/module-avatax)):

   ```bash
   composer require classyllama/module-avatax
   bin/magento module:enable --clear-static-content ClassyLlama_AvaTax
   bin/magento setup:upgrade
   bin/magento cache:flush
   ```

2. If you are deploying the extension to a production environment, follow the [devdocs.magento.com deployment instructions](http://devdocs.magento.com/guides/v2.0/howdoi/deploy/deploy-to-prod.html#deploy-prod)

### Install by Copying Files

Only use this installation method if you're unable to use Composer. The installation method above is the preferred method.

**Important:** Installation must be performed by an experienced Magento developer and these instructions assume that is the case. Installation support can only be provided to developers.

1. Create an `app/code/ClassyLlama/AvaTax` directory in your Magento installation.

2. Download the latest source code from this page: [https://github.com/classyllama/ClassyLlama_AvaTax/releases](https://github.com/classyllama/ClassyLlama_AvaTax/releases )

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

7. If you are deploying the extension to a production environment, follow the [devdocs.magento.com deployment instructions](http://devdocs.magento.com/guides/v2.0/howdoi/deploy/deploy-to-prod.html#deploy-prod)

## Configuration

- To configure the extension, go to `Stores > Settings > Configuration > Sales > Tax.` 
- Details on configuring each of the extension features:
  - Sales Tax
  - Address Validation
  - Customs, Duty & Import Tax (CDIT)
  - Document Management (Tax Exemptions)

1. In the Magento admin, go to `Stores > Settings > Configuration > Sales > Shipping Settings`. Click on the **Origin** section. Enter the address that will be used as the origin or **Shipped From** location in AvaTax's tax calculation.
2. In the Magento admin, go to `Stores > Settings > Configuration > Sales > Tax`. Click on the **AvaTax Settings** section.
3. Review each of the options in this section and input the appropriate value. This is [a screenshot of the configuration options.](https://raw.githubusercontent.com/wiki/classyllama/ClassyLlama_AvaTax/Pages/images/configuration_screenshot_1.1.0.png)
4. The comment text underneath each of the options in this section should explain the purpose of the setting, but here are some notes about some of the settings:
   - **Data Mapping — Shipping SKU, Adjustment Refund SKU, Adjustment Fee SKU, Gift Wrap Order SKU, Gift Wrap Items SKU, and Gift Wrap Printed Card SKU:** SKUs sent to AvaTax for the associated event. For example, when tax is requested for a single-product order sent to state X, it's possible state X charges tax on shipping. Therefore, two products will be sent in the request: one for the cart item and another for shipping. The correct shipping tax code (FR020100) will always be sent; however, this allows you to customize the SKU in case you want to add custom functionality in your AvaTax dashboard. The same is true when creating a Credit Memo with an adjustment refund or fee in the Magento Admin.
   - **Set Seller as Importer of Record for Global Transactions:** By default, Avalara will use the origin address when calculating sales tax for global transactions (generally resulting in a $0.00 tax amount). Enabling this setting will cause Avalara to calculate sales tax based on the destination address for countries indicated as taxable in the **Taxable Countries** selector. For more information on what it means to be the **Importer of Record**, visit the [Avalara Help Center](https://help.avalara.com/000_Avalara_AvaTax/Manage_Transactions/Manage_Place_of_Supply_settings).

## Important Notes

- Magento discounts are subtracted from the price before the total amount is sent to AvaTax to retrieve tax information. AvaTax is not sent any information about the discount amount, as the AvaTax 15 API does not support itemized discounting the way Magento does.
- The extension has been tested in multiple currencies.
- Transaction IDs in AvaTax are mapped to Magento's invoice and credit memo numbers.
- Default tax reporting in Magento displays tax collected by each tax rule you created in the system. However, when using AvaTax, Magento tax rules are not used; instead, tax rules and calculations are configured within AvaTax. Because of this, Magento's tax report will (correctly) show that there are no Magento tax rules collecting tax. A full tax report suite is available within your AvaTax dashboard.
- If you've customized checkout at all, it is your responsibility to confirm the continued functionality of Address Validation.
- AvaTax will only accept an invoice ID and credit memo ID once per store. Thus if you're testing in environments that are capable of duplicating those values, be careful to increment those values in Magento or create new test stores in AvaTax.

# Common Problems

## Soap Client Not Found

After installing extension, you get an error like this:

```
PHP Fatal error: Class 'SoapClient' not found in /vendor/avalara/avatax/AvaTax/DynamicSoapClient.php on line 21
```

Solution: You'll need to install the PHP SoapClient library, per the [prerequisites](#prerequisites) section.

# Known Issues

- Gift Wrapping and Multi-Address Checkout - If a customer checks out using the multi address checkout, uses multiple ship-to addresses, and adds gift wrapping to any of the items, once the customer places the order, the **totals** section for each of the resulting orders will contain the gift wrapping price, regardless of whether that order contains gift wrapping.

# Release Notes

See this page for release notes: [https://github.com/classyllama/ClassyLlama_AvaTax/blob/master/CHANGELOG.md](https://github.com/classyllama/ClassyLlama_AvaTax/blob/master/CHANGELOG.md)


# Pre-Launch Sales Record Cleanup

If you have installed the AvaTax extension in a development/testing environment and are planning on deleting orders, invoices, credit memos, etc before launching your site (for example, [see these queries](http://stackoverflow.com/a/39415254/2726785)), when you delete those records, you'll also want to delete all records from the following tables. This is important in order to avoid errors when records are inserted into the `avatax_queue` tables.

```sql
-- Truncate AvaTax tables
TRUNCATE TABLE `avatax_queue`;
TRUNCATE TABLE `avatax_log`;
```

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



# Troubleshooting

Before contacting support, performing the following steps to increase the extension’s logging level and review the logged details of an API request may reveal what the underlying issue is; and if not, may still provide helpful information for troubleshooting: 

**Increase AvaTax’s Database logging level**

- In the backend, navigate to `Stores > Configuration > Sales > Tax > AvaTax Settings`
- Scroll down to the **Logging Settings** section and change the following settings:
  - **Database Log Level** = Debug
  - **Database Log Detail** = Extra 
    [[images/Configuration__Settings__Stores__Magento_Admin_2017-09-03_20-45-22.png]]

Reproduce the issue that is being experienced on the site and then retrieve the API request’s details: 

**Retrieve the API details for the AvaTax call(s)**

- In the backend, navigate to `Stores > AvaTax Logs`
- Locate the log entry for the SOAP call that matches the test case and click the **View** link 
  [[images/AvaTax_Logs__Taxes__Stores__Magento_Admin_2017-09-03_20-48-18.png]]

Reviewing the details of the **Request** and **Result** sections can reveal errors that may not be presented on the frontend.

- If you are getting no tax results, check for an error such as an expired Avalara account.

- If the tax results don’t match what is expected, check the address values being sent in the request. 
  [[images/2017-08-01_130753__Taxes__Stores__Magento_Admin_2017-09-03_20-52-04.png_1423792_2017-09-03_20-58-22.png]]

- Also check the item(s) being sent in the request

  [[images/2017-08-01_130753__Taxes__Stores__Magento_Admin_2017-09-03_21-01-04.png]]

_Note: If this is a production environment, be sure to change the logging settings back to the recommended values to prevent excessive logging._ 

When requesting support for the extension, including the **Request** and **Result** details in the support request may result in a quicker resolution.