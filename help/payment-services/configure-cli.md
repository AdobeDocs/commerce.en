---
title: Command-line Configuration
description: After installation, you can configure [!DNL Payment Services] using the Command-line Interface (CLI).
role: Admin, Developer
level: Intermediate
exl-id: 265ab1be-fe52-41f3-85cb-addbc2ddfb17
feature: Payments, Checkout, Configuration, Integration, Paas
badgePaas: label="PaaS only" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="Applies to Adobe Commerce on Cloud projects (Adobe-managed PaaS infrastructure) and on-premises projects only."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# Command-line Configuration

After you install [!DNL Payment Services], you can easily configure it from [within the home](payments-home.md) or via the Command-line Interface (CLI).

## Configure data export

[!DNL Payment Services] combines order data exported from [!DNL Magento Open Source] and [!DNL Adobe Commerce] with aggregated payment data from payment providers to create useful reports. The [!DNL Payment Services] extension uses indexers to efficiently collect all necessary data for the reports.

To learn about the data used in [!DNL Payment Services] reporting, See [Order payment status report](order-payment-status.md#data-used-in-the-report).

### Configure cron on [!DNL Magento Open Source]

If you want to use a `BY SCHEDULE` index mode on [!DNL Magento Open Source], you must configure cron. See [Configure and run cron](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs).

### Set indexers

Order data is exported and persisted in the Payment Service, using one of two index modes---`ON SAVE` (default) or `BY SCHEDULE` (recommended).

The following indexes are for [!DNL Payment Services]:

|   Code    |   Name    |   Description    |
|    ---    |  ---  |  ---  |
|   `sales_order_data_exporter`    |   Sales Order Feed   |   Builds index of order data  |
|   `sales_order_status_data_exporter`    |   Sales Order Statuses Feed    |    Builds index of sales order statuses data   |
|   `store_data_exporter`    |   Stores Feed    |   Builds index of store data   |

To change the index mode for all three indexers, run:

``` bash
bin/magento indexer:set-mode schedule sales_order_data_exporter sales_order_status_data_exporter store_data_exporter
```

>[!TIP]
>
>If you don't specify any indexers in your command, all indexers are updated to the same value. If you want to change a specific indexer, you must list it in your command.

To learn more about manually changing the mode of an indexer, see [Configure indexers](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers#configure-indexers){target="_blank"} in the developer documentation. To learn how to change it in the Admin, see [Index management](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/tools/index-management#change-the-index-mode){target="_blank"} in the core user guide.

### Manually reindex data

You can manually reindex data, instead of waiting for it to happen automatically. See [Reindex](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers#reindex){target="_blank"} in [Manage the Indexers](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers){target="_blank"} for more information.

When `BY SCHEDULE` mode is set, the system tracks changed entities and the cron job updates the index for them based on a set schedule. See [Run cron from the command line](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#config-cli-cron-group-run) in [Configure and run cron](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs)) to learn how to manually trigger indexation using cron jobs.

### Send reindexed data to payment service

After the data is indexed, it will be sent automatically to [!DNL Payment Services]. You can also manually trigger the process of sending indexed data with this command:

``` bash
bin/magento saas:resync --feed [feedName]
```

Use the following command options:

|   Command    |   Description    |
|  ---  |  ---  |
|   `bin/magento saas:resync --feed [feedName]`    |   Performs a reindexation of the specified feed and sends it to the corresponding service   |
|   `bin/magento saas:resync --no-reindex`    |    Skips indexation and sends unsynced data from the indexes  |

The `--feed` parameter allows you to specify which feed you want to send:

|   Feed    |   Description    |
|  ---  |  ---  |
|    `paymentServicesOrdersProduction`   |   Orders feed in Production mode    |
|    `paymentServicesOrdersSandbox`    |   Orders feed in Sandbox mode    |
|    `paymentServicesOrderStatusesProduction`   |   Order statuses in Production mode    |
|    `paymentServicesOrderStatusesSandbox`   |   Order statuses in Sandbox mode    |
|    `paymentServicesStoresProduction`   |    Stores in Production mode   |
|    `paymentServicesStoresSandbox`  |   Stores in Sandbox mode    |

All data needed for the reports is sent to [!DNL Payment Services] automatically if cron is configured and installed. You can also manually trigger the process of sending cron data to [!DNL Payment Services].

``` bash
bin/magento cron:run --group payment_services_data_export
```

To learn more about reindexing and indexers, see the [Manage the indexers](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/manage-indexers) topic in the developer documentation.

## Configure scope via CLI

[!DNL Payment Services] allows merchants to use [multiple PayPal accounts](configure-admin.md#use-multiple-paypal-accounts). Now, you can change scopes for these accounts via CLI.

To set the scope to the `website` level, run:

``` bash
bin/magento config:set payment/payment_services/mba_scoping_level website
```

To set the scope to the `store` level, use:

``` bash
bin/magento config:set payment/payment_services/mba_scoping_level store
```

>[!TIP]
>
> If you want to change scope to store level, contact your [!DNL Payment Services] sales representative.

Once changing scope, flush cache to show changes:

``` bash
bin/magento cache:clean:payment_services_merchant_scopes
```

## Configure L2/L3 processing

[!DNL Payment Services] can process level 2 and level 3 data from card payment transactions to provide additional information for merchants.

>[!WARNING]
>
> Integration with Level 2 and Level 3 processing with PayPal is available for US merchants only. See [payment processing](https://developer.paypal.com/docs/checkout/advanced/processing/){target=_blank} in the PayPal Developer documentation for more information.

If you want to use L2/L3 processing data for [!DNL Payment Services], or if you have any questions, please reach out to your [!DNL Payment Services] account manager.

To learn about L2 and L3 processing used in [!DNL Payment Services], see [Level 2 and level 3 processing](levels-card-payment-transactions.md).
