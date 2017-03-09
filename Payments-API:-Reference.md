# Overview

Vend's Payments API allows an integration to use the HTML5 `postMessage()` API to
interact with the Sell Screen at the point of sale.

Integrators can interact with the current sale and control its flow with options
 such as approve, decline and print.

For a hands-on guide see [Getting Started](https://github.com/vend/developer-wiki/wiki/Payments-API:-Getting-Started).

### Contents

* [Messages: Sending](#sending)
* [Messages: Receiving](#receiving)
* [Examples](#examples)
* [See Also](#see-also)

## Messaging

Messages are expected to be sent and received as JSON-encoded strings.

### Sending

Sending messages are done by calling postMessage on the parent window.

```javascript
var message = JSON.stringify({
    "success": true,
    "step": "DATA"
});
window.parent.postMessage(message, origin);
```

Note that you will need to provide an origin parameter.
An `origin` GET parameter is added to your gateway URL, so you should be able to use `window.location.search` to find this value.

#### Response

The response payload when requesting the "DATA" step, as above, includes sales totals and the `register_id` so that the integrator can differentiate between multiple Vend registers. You can also use this ID to associate registers with payment terminals by serial number.

Example response payload:

```javascript
{
  "success": true,
  "step": "DATA",
  "register_sale": {
    "id": "5194354d-9080-8dda-11e6-9660dfac7dce",
    "client_id": "web_register",
    "client_sale_id": "5194354d-9080-8dda-11e6-9660dfac7dce",
    "totals": {
      "total_tax": "2.34783",
      "total_price": "15.65217",
      "total_paid": "10.00",
      "total_to_pay": "18.00"
    },
    "line_items": [
      {
        "product_id": "0800278f-358c-11e6-fcf3-9005a15efdc0",
        "quantity": "1",
        "unit_price": "17.39130",
        "unit_tax": "2.60870",
        "tax_id": "00000000-0002-0002-0002-000000000003"
      }
    ],
    "customer_id": "0800278f-358c-11e6-fcf3-9005a1e4b2b9",
    "discount": {
      "product_id": "0800278f-358c-11e6-fcf3-9005a28c9fbf",
      "price": "1.73913",
      "tax": "0.26087",
      "tax_id": "00000000-0002-0002-0002-000000000003"
    }
  },
  "payment": {
    "register_id": "0800278f-358c-11e6-fcf3-9005a15d99d9",
    "amount": "8.00"
  }
}
```

#### Types

Messages are JSON objects with at least the two required fields.

#### Required

| Key | Type | Required | Description |
|:---:|:---: |:-------: |-----------------------|
|`success`|boolean|required|Whether the step is considered successful.|
|`step`|string|required|The step in the sales process that is being processed.|
Possible steps include:
- `DATA`: Request additional information from Vend about the sale and
 payment.
- `SETUP` Customise the payment dialogue.
- `PRINT` Prints a receipt.  You can add content to the receipt with the
 receipt_html_extra field and if the receipt prints a merchant or customer
 copy with the copy_text field as described below.
- `ACCEPT` Trigger a successful transaction. If the payment type supports
 printing (and it is enabled) an approved transaction receipt will also print.
- `DECLINE` Cancel the transaction. If the payment type supports printing
 (and it is enabled) a declined transaction receipt will also print.
- `EXIT` Cleanly exit the process. Doesn't close the window but closes
 all other dialogues and unbinds postMessage handling.

#### Optional

| Key | Type | Required | Description |
|:---:|:---: |:-------: |-----------------------|
|`receipt_html_extra`|string|optional|Any text (HTML) you would like added to the receipt.|
|`print`|boolean|optional| Whether to print a receipt for this step.  Ignored if the step is already set to PRINT.|
|`copy_text`|string|optional|The merchant or customer copy label (defaults to "Customer Copy")|
|`setup`|object|optional|Settings for the Payment dialogue.|
|`enable_close`|boolean|optional|Show or hide the close button and bar.|

### Receiving

Receiving messages is done by binding the `message` event on the child window
(your iFrame's window):

```javascript
window.addEventListener("message", function(event) {
   var data = JSON.parse(event.data);

   // ... handle the messages

}, false);
```

### Examples

For an example of how a gateway works on the Sell Screen, you can create a payment type with the
gateway URL set as "/pay/example", which when used on the sell screen provides example steps and data.

```
/pay/example
```

This will provide you with a page to test each of the messages.  You can use
the source of this as a good starting point.

### See also
- [Mozilla Developer Network - window.postMessage](https://developer.mozilla.org/en-US/docs/DOM/window.postMessage)
- [David Walsh - HTML5's window.postMessage API](http://davidwalsh.name/window-postmessage)
