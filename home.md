<span class="toc-anchor anchor-level-1" id="dhl-ecommerce-solutions-americas-for-magento-2"></span>
# DHL eCommerce Solutions Americas for Magento 2

DHL eCommerce Solutions USA provides US domestic and international parcel delivery for business to consumer (B2C) customers. We support your processes with mature e-commerce shipping and help you to enable your online business.

<div class="toc">
<ul>
<li>
<a href="#installation">Installation</a>
</li>
<li>
<a href="#operating-requirements">Operating Requirements</a>
</li>
<li>
<a href="#scenarios">Scenarios</a>
<ul>
<li>
<a href="#how-to-check-out-with-dhl-ecommerce">How to Check out with DHL eCommerce</a>
<ul>
<li>
<a href="#store-configuration">Store Configuration</a>
</li>
<li>
<a href="#rates-configuration">Rates Configuration</a>
</li>
<li>
<a href="#module-configuration">Module Configuration</a>
</ul>
</li>
<li>
<a href="#how-to-create-a-domestic-shipping-label">How to Create a Domestic Shipping Label</a>
</li>
<li>
<a href="#how-to-create-an-international-shipping-label">How to Create an International Shipping Label</a>
</li>
<li>
<a href="#how-to-access-shipping-labels">How to Access Shipping Labels</a>
</li>
<li>
<a href="#how-to-manifest-packages">How to Manifest Packages</a>
</li>
<li>
<a href="#how-to-track-a-shipment">How to Track a Shipment</a>
</li>
<li>
<a href="#how-to-batch-process-shipments">How to Batch Process Shipments</a>
</li>
<li>
<a href="#how-to-automate-manifestation">How to Automate Manifestation</a>
</li>
<li>
<a href="#how-to-cancel-a-shipment">How to Cancel a Shipment</a>
</li>
<li>
<a href="#how-to-review-order-fulfillment-status">How to Review Order Fulfillment Status</a>
</ul>
</li>
<li>
<a href="#data-privacy">Data Privacy</a>
</li>
<li>
<a href="#troubleshooting">Troubleshooting</a>
<ul>
<li>
<a href="#review-response-messages">Review Response Messages</a>
</li>
<li>
<a href="#review-log-files">Review Log Files</a>
</li>
<li>
<a href="#resolving-errors">Resolving Errors</a>
</ul>
</li>
<li>
<a href="#uninstallation">Uninstallation</a>
</li>
<li>
<a href="#technical-support">Technical Support</a>
</li>
</ul>
</div>

<span class="toc-anchor anchor-level-2" id="installation"></span>
## Installation

The DHL eCommerce extension is provided as [Composer](https://getcomposer.org/) package `dhl/module-carrier-ecom-us` and can be installed by following the standard [command line procedure](https://devdocs.magento.com/extensions/install/). 

<span class="toc-anchor anchor-level-2" id="operating-requirements"></span>
## Operating Requirements

The extension communicates with several web services that require a valid DHL eCommerce Solutions USA business account number as well as the following items to be configured in the extension:

```
Stores → Configuration → Sales → Delivery Methods → DHL eCommerce Solutions Americas → Account Settings
```

* Pickup Account Number
* Distribution Center
* Client ID
* Client Secret

![account_settings](uploads/4c7cee89d97c8203817a15bcc3afea8e/account_settings.png)

<span class="toc-anchor anchor-level-2" id="scenarios"></span>
## Scenarios

The following section describes common use-cases of shipping fulfillment. The individual chapters describe common requirements and how to achieve them.

<span class="toc-anchor anchor-level-3" id="how-to-check-out-with-dhl-ecommerce"></span>
### How to Check out with DHL eCommerce

In order to process incoming orders with DHL eCommerce, the DHL eCommerce delivery method must be selected during checkout. This section describes how to enable DHL eCommerce and configure shipping rates.

<span class="toc-anchor anchor-level-4" id="store-configuration"></span>
#### Store Configuration

The extension supports shipping from USA and Canada only. It is essential to have the store configuration set up accordingly:

```
Stores → Configuration → General → General → Store-Information
```

* Store Name
* Store Contact Telephone

```
Stores → Configuration → Sales → Shipping Settings → Origin
```

* Country
* Region / State
* ZIP / Postal Code
* City
* Street Address

Note that all addresses must be valid. Data like "test street 123" will not work.

<span class="toc-anchor anchor-level-4" id="rates-configuration"></span>
#### Rates Configuration

The extension does not provide own configuration options for displaying shipping rates in checkout. Instead, it makes use of delivery methods already installed in the system. The most popular methods are _Flat Rate_ and _Table Rates_ but any other method can be used for more complex calculations.

The following example uses the built-in _Flat Rate_ shipping method as source of shipping rates.

Navigate to the _Flat Rate_ shipping method configuration:

```
Stores → Configuration → Sales → Shipping Methods → Flat Rate
```

Configure the rates according to the method's capabilities. This sets the shipping price which will be collected from the customer. Set the display name to be shown in the checkout. Make sure the method itself (in this example _Flat Rate_) is **not enabled** to prevent it showing up twice.

![flatrate_settings](uploads/9e89dc29c9416ac1f42856c2d806e618/flatrate_settings.png)

<span class="toc-anchor anchor-level-4" id="module-configuration"></span>
#### Module Configuration

Navigate to the _DHL eCommerce Solutions Americas_ shipping method configuration.

```
Stores → Configuration → Sales → Delivery Methods → DHL eCommerce Solutions Americas
```

In the _General Settings_ section, enable the shipping method. Note that this only controls the shipping method availability in the checkout. Features succeeding order placement (e.g. shipment processing, tracking history) are available regardless of this setting.

In the _Checkout Presentation_ group, select the offline shipping method to be used for rates calculation (in this example: _Flat Rate_).

![checkout_presentation](uploads/f102dcc0cb9a6324d4f52ceb32e2c1bd/checkout_presentation.png)

<span class="toc-anchor anchor-level-3" id="how-to-create-a-domestic-shipping-label"></span>
### How to Create a Domestic Shipping Label

When the [configuration](#how-to-check-out-with-dhl-ecommerce) is completed, orders can be placed using the DHL eCommerce shipping method.

![orders_grid](uploads/ae667b502af8615475b15d1e918f5702/orders_grid.png)

In order to retrieve a shipping label, a _shipment_ must be created in the admin panel.

Navigate to the _New Shipment_ page, select the items to ship, and check the _Create Shipping Label_ shipment option.

```
Sales → Orders → View → Ship
```

![new_shipment](uploads/5ab37bef4d7fcf6d31f277dc3d78cf7e/new_shipment.png)

When clicking the _Submit Shipment…_ button, the DHL packaging popup opens. This form allows to allocate the shipment's items to parcels and specify the parameters.

![packaging_popup_domestic](uploads/a87f4b15e7e36fd944f8cb70dbe858df/packaging_popup_domestic.png)

The DHL packaging popup is prefilled with default values from the catalog (product attributes) and store configuration. If everything is set up properly, the shipping label is just one click away: Review the package parameters and submit using the _Create Shipping Label_ button.

For domestic shipments, the most important parameters are
* item weight
* shipping product
* package tare weight
* package dimensions
* package description

The item weight can be managed in the product catalog:

```
Catalog → Products → Edit → Weight
```

The shipping product default value can be set in the module configuration:

```
Stores → Configuration → Sales → Delivery Methods → DHL eCommerce Solutions Americas → Shipment Defaults → Shipping Products
```

Packaging weight and dimensions can be configured in the module configuration:

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Packages
```

If a shipment has already been created without booking a DHL shipping label, then the packaging popup can be accessed again from the shipment details page:

```
Sales → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
Sales → Orders → View → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
```

<span class="toc-anchor anchor-level-3" id="how-to-create-an-international-shipping-label"></span>
### How to Create an International Shipping Label

Creating a cross-border (international) shipment is similar to [domestic shipments](#how-to-create-a-domestic-shipping-label). The DHL packaging popup displays additional form fields:

* Item customs value
* HS code
* Country of origin
* Item export description
* Package customs value
* Terms of trade

![packaging_popup_xbo](uploads/d3c40af722c1a9ffe911d8a02de6c577/packaging_popup_xbo.png)

The additional parameters are prefilled with default values from the catalog (product attributes) and store configuration:

* Customs values are derived from the catalog prices and tax configuration.
* Export description, HS code, and country of origin can be managed in the product catalog.
* The package description and customs value are derived from the contained items.
* Terms of Trade can be configured in the module configuration.

```
Catalog → Products → Edit → Item Description
Catalog → Products → Edit → HS Code
Catalog → Products → Edit → Country of Manufacture
```

```
Stores → Configuration → Sales → Delivery Methods → DHL eCommerce Solutions Americas → Shipment Defaults → Terms of Trade
```

<span class="toc-anchor anchor-level-3" id="how-to-access-shipping-labels"></span>
### How to Access Shipping Labels

Shipping label PDFs can be accessed either individually per shipment or combined for multiple shipments (mass-action).

To access an individual shipment's labels, go to the shipment details page and click the _Print Shipping Label_ button in the _Shipping and Tracking Information_ section.

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

![print_label](uploads/77d1c34f94d9a9d8ab1a0b531c52a9ae/print_label.png)

To access the shipping labels for multiple shipments at once:
* navigate to either the order list or shipment list,
* select the desired orders or shipments, and
* execute the _Print Shipping Labels_ mass action.

```
Sales → Shipments
```

![print_shipment_labels](uploads/5fec65cded625814b661644da5512391/print_shipment_labels.png)

```
Sales → Orders
```

![print_order_labels](uploads/28bf1df601d4a992e234bc7fd929ad00/print_order_labels.png)

Please note that only shipping labels which are already stored in the shop system can be accessed.

<span class="toc-anchor anchor-level-3" id="how-to-manifest-packages"></span>
### How to Manifest Packages

In order to generate a Driver's Summary Manifest (DSM) for handover to the courier, packages must be manifested.

In the DHL eCommerce extension, a _Dispatch_ collects all packages with pending manifestation and allows to access the DSMs after the manifestation was completed.

In order to assign created labels/packages to a dispatch, navigate to the dispatches listing. Then either open a pending dispatch or create a new one.

```
Sales → Dispatches → Edit
Sales → Dispatches → Add New Dispatch
```

When creating a new dispatch, select the website (purchase point) of the packages to manifest and the DHL eCommerce carrier. The _Save and Continue_ button confirms the selection and forwards to the package assignment listings.

* The upper grid displays all packages that are not yet assigned to any dispatch.
* The lower grid displays all packages that are assigned to the current dispatch.

To move packages from one grid to the other, check a column and use the _Actions_ dropdown above the grid. 

![dispatch_package_assignment](uploads/4c5ebdccecc3b5b029a4cdae884c5548/dispatch_package_assignment.png)

When all desired packages are added to the dispatch, the request for closing them out can be submitted by using the _Manifest_ button.

> The DSMs may not be available immediately after the manifestation was requested. Return to the dispatch later to have its status and documentation updated.

![dispatch_documentation](uploads/1b3ea558f3fddffe55e61ba676c3eb06/dispatch_documentation.png)

<span class="toc-anchor anchor-level-3" id="how-to-track-a-shipment"></span>
### How to Track a Shipment

The extension enables consumers and merchants to track delivery progress directly within the application. The tracking popup can be accessed through the following paths:

* Admin panel users:
  ```
  Sales → Orders → View → Shipping & Handling Information Section → Track Order
  Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → Track this shipment
  Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
  Sales → Shipments → View → Shipping and Tracking Information Section → Track this shipment
  Sales → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
  ```
* Registered users in shop frontend:
  ```
  My Account → My Orders → Order Shipments → Track All Shipments
  My Account → My Orders → Order Shipments → Track this shipment
  My Account → My Orders → Order Shipments → [Tracking Number]
  ```
* Guests in shop frontend:
  ```
  Orders and Returns → Order Shipments → Track All Shipments
  Orders and Returns → Order Shipments → Track this shipment
  Orders and Returns → Order Shipments → [Tracking Number]
  ```

If a tracking history is available, tracking events will be displayed in the popup. Otherwise (e.g. if the shipping label has been created but not yet been scanned/processed by DHL), an external link to the DHL Track & Trace portal will be shown.

<span class="toc-anchor anchor-level-3" id="how-to-batch-process-shipments"></span>
### How to Batch Process Shipments

Creating shipments manually can be time-consuming for merchants with a high shipment volume. To solve this problem, the extension allows to batch-process shipments either manually or fully automated.

Both variants require product attributes and module configuration defaults to be properly set. Shipments that require merchant interaction (e.g. because item weight is not configured in the catalog) cannot be mass-processed.

To process a list of orders manually, navigate to the order list, select the orders to process, and use the _Create Shipments_ mass action:

![orders_grid_mass_create](uploads/78e00da3fca885a42fb47d9ae2767870/orders_grid_mass_create.png)

To process all pending orders automatically,

* [set up cron](https://devdocs.magento.com/guides/v2.4/config-guide/cli/config-cli-subcommands-cron.html#create-or-remove-the-magento-crontab) and
* configure automated shipping label processing via
  ```
  Stores → Configuration → Sales → Shipping Settings → Batch Processing → Shipping Label Automation
  ```

When using cron for fully automated processing, it is highly recommended to keep an eye on shipment statuses to avoid accumulation of failed label requests.

<span class="toc-anchor anchor-level-3" id="how-to-automate-manifestation"></span>
### How to Automate Manifestation

The extension allows to automate both, assigning created labels to a dispatch and manifesting the dispatch.

To add labels to a dispatch automatically, enable package assignment in the module configuration.

```
Stores → Configuration → Sales → Shipping Settings → Batch Processing → Dispatch Automation → Enable Package Assignment: Yes
```

To manifest a dispatch automatically,

* [set up cron](https://devdocs.magento.com/guides/v2.4/config-guide/cli/config-cli-subcommands-cron.html#create-or-remove-the-magento-crontab) and
* configure automated manifestation via and set a daily schedule.

```
Stores → Configuration → Sales → Shipping Settings → Batch Processing → Dispatch Automation → Enable Manifestation
```

<span class="toc-anchor anchor-level-3" id="how-to-cancel-a-shipment"></span>
### How to Cancel a Shipment

As long as shipping labels are not manifested, they can be cancelled. To cancel a shipment's labels, go to the shipment details page and click the *Cancel Labels* button in the main actions toolbar:

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

> It is not possible to cancel individual labels of a multi-package shipment because Magento does not allow to recreate them individually.

<span class="toc-anchor anchor-level-3" id="how-to-review-order-fulfillment-status"></span>
### How to Review Order Fulfillment Status

The Magento order status does not reflect whether or not a shipping *label* was created for an order. To overcome this, the extension introduces a separate *Label Status* column to the orders list. The possible statuses are:

* *Pending*: Shipping labels for the order were either cancelled or not yet created.
* *Partial*: Shipping labels were successfully created for some order items.
* *Processed*: Shipping labels were successfully created for all order items.
* *Failed*: Shipping labels were requested but not successfully created.

To display the label status column, enable it in the *Columns* grid setting:

![orders_grid_label_status_column](uploads/59807cd07dc362c3da34a531fffdfa72/orders_grid_label_status_column.png)

To search for particular statuses, select them in the *Filters* grid setting:

![orders_grid_label_status_filter](uploads/cf9e9c9be5adb2f43e187eee5f3625b8/orders_grid_label_status_filter.png)

The icon shows the respective label status at first glance:

![orders_grid_label_status](uploads/2540c462b6e89280c44c3279d05f5638/orders_grid_label_status.png)

<span class="toc-anchor anchor-level-2" id="data-privacy"></span>
## Data Privacy

The extension sends customer data to the DHL web services for shipping fulfillment. In order to create a shipping label, the consumer's **shipping address** is sent to the DHL eCommerce Solutions Americas API.

If logging has been enabled, the DHL log files in the Magento log directory may also contain the aforementioned data. Logging should be enabled for troubleshooting only, and the log files should be cleared regularly.

<span class="toc-anchor anchor-level-2" id="troubleshooting"></span>
## Troubleshooting

The *Label Status* column in the orders grid indicates when a label creation failed. This section describes different ways to track down and fix error causes. In case of any questions not answered in this section, please have a look at the [Support Portal (FAQ)](http://dhl-ecommerce.support.netresearch.de/).

<span class="toc-anchor anchor-level-3" id="review-response-messages"></span>
### Review Response Messages

Error responses from the DHL web service are added to the order comments history.

![error_message_comments_history](uploads/4308514d9c43b07fa036deaaf0bcbc86/error_message_comments_history.png)

In addition to that, when shipping an order manually via the packaging popup, the error message from the web service is immediately visible.

![error_message_packaging_popup](uploads/2295a1d46aae7a302bea745181b94758/error_message_packaging_popup.png)

When shipping via the *Create Shipments* mass-action, error messages are displayed above the orders listing.

![error_message_orders_grid](uploads/7b1dad08393e565892aa9ca686dda79c/error_message_orders_grid.png)

<span class="toc-anchor anchor-level-3" id="review-log-files"></span>
### Review Log Files

The extension can be configured to log web service communication. Navigate to the module configuration and enable logging.

```
Stores → Configuration → Sales → Delivery Methods → DHL eCommerce Solutions Americas → General Settings → Logging: Yes
Stores → Configuration → Sales → Delivery Methods → DHL eCommerce Solutions Americas → General Settings → Logging Level
```

Log files can be found in the Magento log directory `var/log/dhl_ecommerce.log`.

<span class="toc-anchor anchor-level-3" id="resolving-errors"></span>
### Resolving Errors

Once the error cause is known, the input data can be corrected to successfully create a label. The relevant data sets for shipping label creation are:

* Module configuration
* Shipping address
* Shipping options

The consumer's **shipping address** can be edited in the order's *Address Information* section.

**Shipping options** (e.g. wrong weight or missing package description) can be corrected by shipping an order manually using the packaging popup.

<span class="toc-anchor anchor-level-2" id="uninstallation"></span>
## Uninstallation

Please refer to the extension's `README.md` file for detailed uninstallation instructions.

<span class="toc-anchor anchor-level-2" id="technical-support"></span>
## Technical Support

In case of questions or problems, please have a look at the support portal (FAQ) first: https://dhl-ecommerce.support.netresearch.de/

If the problem cannot be resolved, you can contact the support team via the support portal or by sending an email to <dhl-ecommerce.support@netresearch.de>
