## Overview

Vend's Payments API allows an integration to use HTML5 postMessage to
interact with the Sell Screen at the point of sale.

Integrators can interact with the current sale and control its flow with options
 such as approve, decline and print.

To use the payment API, your application will need to be set up as a payment
type in the retailer's Vend account. When a user is finished adding products to
a sale, they will click 'Pay' and then on the button for your integration.

A modal lightbox style window will appear, containing an iFrame. In this
iFrame, we will load a URL of your choice (this is referred to as the
"gateway"). Once your page is loaded into the iframe, you will be able to
communicate with the parent window (in this case, the Vend Sell Screen) using the
postMessage API.

## Messaging

Messages are expected to be sent and received as JSON-encoded strings.

### Sending

Sending messages are done by calling postMessage on the parent window.

```
var message = JSON.stringify({
    "success": true,
    "step": "DATA"
});
window.parent.postMessage(message, origin);
```

Note that you will need to provide an origin parameter.
An `origin` GET parameter is added to your gateway URL, so you should be able to use `window.location.search` to find this value.

### Response

The response payload when requesting the "DATA" step, as above, includes sales totals and the `register_id` so that the integrator can differentiate between multiple Vend registers. You can also use this ID to associate registers with payment terminals by serial number.

Example response payload:

```
{
    "success": true,
    "step": "DATA",
    "register_sale": {
        "totals": {
            "total_to_pay": "130.40",
            "total_tax": "17.01"
        }
    },
    "payment": {
        "register_id": "b8ca3a65-011c-11e4-fbb5-5973b0e372df",
        "amount": "130.40"
    }
}
```

### Types

Messages are JSON objects with at least the two required fields.

#### Required

step: string, required
 The step in the sales process that is being processed. Possible steps include:
- `DATA`: Request additional information from Vend about the sale and
 payment.
- `SETUP`: Customise the payment dialogue.
- `PRINT`: Prints a receipt.  You can add content to the receipt with the
 receipt_html_extra field and if the receipt prints a merchant or customer
 copy with the copy_text field as described below.
- `ACCEPT`: Trigger a successful transaction. If the payment type supports
 printing (and it is enabled) an approved transaction receipt will also print.
- `DECLINE`: Cancel the transaction. If the payment type supports printing
 (and it is enabled) a declined transaction receipt will also print.
- `EXIT`: Cleanly exit the process. Doesn't close the window but closes
 all other dialogues and unbinds postMessage handling.

success: Boolean, required
  Whether the step is considered successful.

#### Optional

receipt_html_extra: string, optional
 Any text (HTML) you would like added to the receipt.

print: boolean, optional
 Whether to print a receipt for this step.  Ignored if the step is already set to PRINT.

copy_text: string, optional
 The merchant or customer copy label (defaults to "Customer Copy");

setup: object, optional
 Settings for the Payment dialogue.

enable_close: boolean, optional
   Show or hide the close button and bar.

### Receiving

Receiving messages is done by binding the `message` event on the child window
(your iFrame's window):

```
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
