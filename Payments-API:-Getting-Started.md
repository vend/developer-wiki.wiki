# Overview

The aim of this guide is provide a practical example of how to get your payment
integration ready for use with Vend.

##### Just want the raw docs?
[Find the API Reference docs here](https://github.com/vend/developer-wiki/wiki/Payments-API:-Reference)

### Contents

* [Prerequisites](#prerequisites)
* [In-app: Experience](#in-app-experience)
* [In-app: Example](#example)
* [How it Works](#how-it-works)
* [Flow](#flow)

## Prerequisites

To use the payment API, your application will need to be set up as a payment
type in the retailer's Vend account. When a user is finished adding products to
a sale, they will click 'Pay' and then on the button for your integration to
take payment.

A modal/lightbox style window will appear containing an iFrame. In this
iFrame we will load the URL you specify (this is referred to as the
"gateway URL"). Once your page is loaded into the iframe, you will be able to
communicate with the parent window (in this case the Vend Sell Screen) using the
`Window.postMessage()` API.

### In-App Experience

Your payment integration will look just as if it were a built-in payment method,
but when invoked will launch your service via an iFrame of your gateway URL.

### Example
1. I create a public-facing payment gateway at https://mygateway.com which can communicate with
payment terminals directly.

2. In my Vend account I go to **Setup** -> **Payment Types**. ![](https://github.com/vend/vend-api-docs/blob/master/images/payments/setup-payment-types-v1.png)

3. Choose **Add Payment Type**. ![](https://github.com/vend/vend-api-docs/blob/master/images/payments/add-payment-type-v1.png)

4. From the dropdown choose **Credit Card** and rename it to **My Gateway** -> Then **Save**. ![](https://github.com/vend/vend-api-docs/blob/master/images/payments/new-credit-card-payment-type-v1.png)

5. Now **Edit "My Gateway"** -> enter **https://mygateway.com** (this is your actual gateway URL) in the **Gateway (optional)** field -> **Save**. The payment type is now configured to launch my custom payment gateway. ![](https://github.com/vend/vend-api-docs/blob/master/images/payments/add-payment-type-gateway-v1.png)

5. On the Sell screen choose to buy an item -> And press **Pay**. ![](https://github.com/vend/vend-api-docs/blob/master/images/payments/sell-screen-v1.png)

6. Now click the payment button named **My Gateway**. ![](https://github.com/vend/vend-api-docs/blob/master/images/payments/pay-screen-v1.png)

7. The gateway for that payment type is now requested and your gateway will show embedded in a modal. ![](https://github.com/vend/vend-api-docs/blob/master/images/payments/payment-modal-v1.png)

## How it Works

Two arguments are provided as query parameters to your gateway URL. These are the `origin` (Vend domain prefix, that looks like xxxx.vendhq.com) and the transaction `amount`.

Therefore a sale processed on myvendstore.vendhq.com for $50 would look like
this to your gateway:

`GET https://mygateway.com?origin=myvendstore.vendhq.com&amount=50.00`

You can then use the `Window.postMessage()` API, to handle that transaction.

### Flow

* SEND TO GATEWAY: "DATA" step to get more sale info like `register_id` so I know which unique register this came from (the retailer could have multiple registers).
* SEND TO TERMINAL: Payment amount, terminal checks with process, and I get a response of "ACCEPTED".
* SEND TO GATEWAY: "ACCEPT" step.

Vend then completes the sale and prints a receipt with any `receipt_html_extra` you provide embedded in the receipt (this might be EMV data or the customer
receipt info).
