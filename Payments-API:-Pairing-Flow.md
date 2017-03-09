# Overview
If servicing multi-outlet (or multi-lane) merchants, then your payment integration needs to have some concept of association between **Vend Registers** and **Payment Terminals**, so that your web service knows which terminal in the store - or in the country - a transaction is intended for. 

We call the method the user follows to create this association the **Pairing Flow**. And will aim to describe the best practice for pairing here.

**If you are getting ahead of yourself, see the** [Getting Started Guide](https://github.com/vend/developer-wiki/wiki/Payments-API:-Getting-Started).

## Concepts
### Registers in Vend
A register in Vend refers to a place in an outlet (or store), where goods or services are sold from. This means that a register is its own device, iPad or computer, and needs its own ability to take payments. For this reason we recommend associating each individual register in Vend with a Payment terminal (by serial number).

### Pairing by Unique Identifier
Each register in Vend has a Universally Unique Identifier (UUID), and each payment terminal has a unique Serial Number (S/N), which can be used to create a unique association that your service can then store and use to direct transactions to the correct terminals. 

To access the UUID of a register, you will need OAuth access to the Vend store. You are then able to 
For help with OAuth, read our documentation on [How to OAuth with Vend](https://developers.vendhq.com/documentation/oauth.html).
For help with requesting register info, see our [REST API Reference for the `/registers` endpoint](https://developers.vendhq.com/documentation/api/0.x/registers.html). 

## Routing Payments
To recap, by this point you have:
- A web service that is able to talk to your payment terminals
- A flow for getting approved OAuth to a Vend store
- A database in which to store RegisterUUID<->TerminalSN pairings
- Some method of allowing the user to choose which Register to associate a terminal SN to

As we know from from [DATA Step in the Payments API](https://github.com/vend/developer-wiki/wiki/Payments-API:-Reference#response), we have access to the `register_id` which has sent a payment request to our gateway. 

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
    **"register_id": "0800278f-358c-11e6-fcf3-9005a15d99d9",**
    "amount": "8.00"
  }
}
```

We can therefore lookup that UUID in our database and find the associated terminal SN to route the payment to.

If you receive multiple requests, you should have multiple different UUIDs to respond to.