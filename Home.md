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

## Supported Magento Versions

- Magento Open Source
  - 2.1.x
  - 2.2.x
- Magento Commerce
  - 2.1.x
  - 2.2.x

# Important Notes

* Magento discounts are subtracted from the price before the total amount is sent to AvaTax to retrieve tax information. AvaTax is not sent any information about the discount amount, as the AvaTax 15 API does not support itemized discounting the way Magento does.
* The extension has been tested in multiple currencies.
* Transaction IDs in AvaTax are mapped to Magento's invoice and credit memo numbers.
* Default tax reporting in Magento displays tax collected by each tax rule you created in the system. However, when using AvaTax, Magento tax rules are not used; instead, tax rules and calculations are configured within AvaTax. Because of this, Magento's tax report will (correctly) show that there are no Magento tax rules collecting tax. A full tax report suite is available within your AvaTax dashboard.
* If you've customized checkout at all, it is your responsibility to confirm the continued functionality of Address Validation.
* AvaTax will only accept an invoice ID and credit memo ID once per store. Thus if you're testing in environments that are capable of duplicating those values, be careful to increment those values in Magento or create new test stores in AvaTax.

# Common Problems

### Soap Client Not Found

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
