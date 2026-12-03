---
title: Test and Validate
description: Testing and validation help ensure that [!DNL Payment Services] functions work as expected and provide the best payment options for your customers
exl-id: 95b4615e-73b0-41e8-83e2-e65a0b22f10f
feature: Payments, Checkout, Paas, Saas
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Test and Validate

Before you expose [!DNL Payment Services] for [!DNL Adobe Commerce] and [!DNL Magento Open Source] to your shoppers, it is a good idea to test in your sandbox environment _and_ in production. Testing and validation help ensure that [!DNL Payment Services] functions work as expected and provide the best payment options for your store and customers.

## Test in sandbox environment

Testing [!DNL Payment Services] in a sandbox environment is an important validation step, even though it is a simulated environment connected only to the PayPal sandbox, not to real banks and merchants.

1. Complete a successful checkout from your store, either with [Credit Card Fields](payments-options.md#credit-card-fields) or any of the [PayPal payment buttons](payments-options.md#paypal-payment-buttons). See [Testing credentials](#testing-credentials) for more information about using fake credit cards for testing.
1. Capture (when your payment action is [set to `Authorize and Capture`](production.md#set-payment-services-as-payment-method)), [refund](refunds.md), or [void](voids.md) the just-completed order. You can also simply [create an invoice](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice){target="_blank"} for an order, if your payment action is set to `Authorize` instead of `Authorize and Capture`.
1. Within 24-48 hours, view the transaction and other information in the [Payouts report](payouts.md).
1. See details of the order in the [Order payment status report](order-payment-status.md).

### Test on local development environments

Testing PayPal, PayLater, and Venmo payment methods on local development environments requires your environment to be accessible from the internet. These payment methods use a [server-side shipping callback](https://developer.paypal.com/docs/multiparty/checkout/standard/customize/shipping-module/) that requires PayPal to communicate with your Commerce instance to retrieve shipping options and calculate totals.

>[!INFO]
>
>Without an internet-accessible URL, the shipping callback cannot function, which results in a different checkout flow than production. Always test with an accessible URL to ensure accurate results.

To expose your local environment:

1. Use a tunneling service like [ngrok](https://ngrok.com/) to create a publicly accessible URL for your local environment.

1. Update your Commerce base URL configuration to match the ngrok URL:

   ```bash
   bin/magento config:set web/unsecure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento config:set web/secure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento cache:flush
   ```

1. Complete your testing with the PayPal, PayLater, or Venmo payment methods.

1. Restore your original base URL configuration when testing is complete.

If the endpoint's response time is over 5 seconds, PayPal displays an error message in the pop-up.

#### Apple Pay local development

Apple Pay requires additional configuration for local development. Apple Pay uses domain registration to verify that your site is authorized to accept Apple Pay payments. This means Apple must be able to reach your domain to validate a domain verification file at `/.well-known/apple-developer-merchantid-domain-association`.

For local development, your environment must meet the following requirements:

* **Publicly accessible**, Apple must be able to reach your domain from the internet.
* **HTTPS protocol**, Apple Pay only works on secure connections.

Using a tunneling service like [ngrok](https://ngrok.com/) satisfies both requirements. After setting up ngrok as described above, [register your sandbox domain](https://developer.paypal.com/docs/checkout/apm/apple-pay/#link-registeryoursandboxdomains) with PayPal using the **ngrok** URL.

### Testing credentials

When testing and validating your sandbox you must use fake credit card numbers, so that you are not creating real charges to an existing credit card account.

Use PayPal's Credit Card Generator to [generate random credit card information](https://www.paypal.com/us/smarthelp/article/where-can-i-find-test-credit-card-numbers-ts2157) for testing.

To test Apple Pay in sandbox mode:

* Create an [Apple sandbox tester account](https://developer.apple.com/apple-pay/sandbox-testing/#create-a-sandbox-tester-account), complete with fake credit card and billing information.
* [Register your sandbox domains](https://developer.paypal.com/docs/checkout/apm/apple-pay/#link-registeryoursandboxdomains).

>[!NOTE]
>
>PayPal's sandbox payment processing is sometimes slow and the service can occasionally go down. This situation is not an indication of the speed and efficiency of live product payment processing.

## Test in production

It is highly recommended that you test [!DNL Payment Services] in production, with real credit cards and banks, before exposing this functionality to shoppers. Even though testing [!DNL Payment Services] in sandbox is important, testing in production is the most fool-proof method for ensuring [!DNL Payment Services] works as expected.

You can test [!DNL Payment Services] in production in one of two ways:

* Choose a time when you know that no orders will be placed by shoppers.
* Use a webstore which is temporarily inaccessible to shoppers, but is accessible to you for testing.

Complete your production testing with real credit cards and PayPal accounts, testing the entire lifecycle of a payment, including capture and refund. Completing the entire checkout and payment flow during testing gives you the clearest picture of how your [!DNL Payment Services] functionality will work when live shoppers are using it.

You should also verify the information that appears on the bank statements for the payment methods you use in production testing are correct and expected (including the description of your business).

### Test Apple Pay in production

To test Apple Pay in production mode, you must [register your production domains](https://developer.paypal.com/docs/checkout/apm/apple-pay/#register-your-live-domain).
