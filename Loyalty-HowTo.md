Vend Loyalty system allows customers to earn virtual currency to spend on subsequent purchases within the same Vend account. This article describes how to handle loyalty earning and redeeming via the API. More detailed description of how the systems works from Retailer's point of view can be found in the following article: [Setting Up and Using Loyalty in Vend](https://support.vendhq.com/hc/en-us/articles/201382810)

> This article includes:
>
> - [Determining loyalty value:](#value)
> 	- [Account config](#config)
> 	- [Product specific settings](#product)
> 	- [Customer settings](#customer)
> - [Earning loyalty](#earning)
> - [Redeeming loyalty](#redeeming)
> 	- [Payment type](#payment_type)
> 	- [Loyalty balance](#loyalty_balance)
> 	- [Payment](#payment)
> 		- [Full payment](#full_payment)
> 		- [Partial payment](#partial_payment)

* * *

#<a name="value"></a>Determining loyalty value

There are a few things that need to be done before an application can post sales which will earn loyalty for customers.
The first is finding out if loyalty on a given Vend account and if so, what is the default ration at which loyalty should be calculated. After that it is important to check if there are any product specific settings. The final step is checking if the customer associated with the sale should be earning loyalty at all.

##<a name="config"></a>Account config

The place where the majority of account-wide settings can be retrieved is the <strong><em>/api/config</em></strong> endpoint.
The payload from this endpoint will (amongst many others) contain the following attributes.

```json
{
  "config": {
    "retailer_id": "b1c50056-f019-11e3-a0f5-b8ca3a64f8f4",
    ...
    "enable_loyalty": true,
    ...
    "loyalty_ratio": 0.1,
    ...
    }
  }
}
```
The first one, <strong><em>enable\_loyalty</em></strong> shows if loyalty should be calculated for sales on this account. The second, <strong><em>loyalty\_ratio</em></strong> determines the quantity of loyalty that should be incurred on a sale. It should be calculated as <strong><em>price * loyalty\_ratio</em></strong>.

##<a name="product"></a>Product specific settings

The retailer also has the ability to modify the modify the <strong><em>loyalty\_value</em></strong> on a per-product basis.
If that happens it will be reflected in the <strong><em>loyalty\_value</em></strong> attribute for every <strong><em>price\_book\_entry</em></strong> in the payload from <strong><em>/api/products</em></strong>:

```json
{
  "products": [
    {
      "id": "b8ca3a65-0183-11e4-fbb5-6ba391393b6e",
      ...,
      "price_book_entries": [
        {
          "id": "1cf727b7-144f-b3b7-2ba2-37af832cff18",
          "product_id": "b8ca3a65-0183-11e4-fbb5-6ba391393b6e",
          "price_book_id": "b1cc4593-f019-11e3-a0f5-b8ca3a64f8f4",
          "price_book_name": "General Price Book (All Products)",
          "customer_group_name": "All Customers",
          "customer_group_id": "b1ca8902-f019-11e3-a0f5-b8ca3a64f8f4",
          ...
          "loyalty_value": 333,
          ...
        }
      ],
      ...
    }
  ]
}
```

If his attribute has a non-zero value it should override the value calculated in the previous step.

##<a name="customer"></a>Customer settings

It is also possible to control loyalty at customer level, so before adding <strong><em>loyalty\_value</em></strong> to a sale an application should check if the customer associated with this sale has loyalty enabled on their account.

```json
{
    "customers": [
        {
            "id": "7df8156a-015d-11e4-a0f5-b8ca3a64f8f4",
            "name": "Tony Stark",
            "customer_group_id": "b1ca8902-f019-11e3-a0f5-b8ca3a64f8f4",
            "customer_group_name": "All Customers",
            ...
            "enable_loyalty": 1,
            "loyalty_balance": "0.00000",
            ...
        }
    ]
}
```

> **Note:**
> It is also possible to modify loyalty settings at the pricebook level. This will be visible at the intersection of a given customer with the corresponding <strong><em>price\_book\_entry</em></strong> from the product payload, determined by <strong><em>customer\_group\_id</em></strong>.

* * *

#<a name="earning"></a> Earning loyalty

In order, for a sale to cause an increase in the <strong><em>loyalty\_balance</em></strong> for a customer, the <strong><em>loyalty\_value</em></strong> attribute has to be added to every line item (<strong><em>register\_sale\_product</em></strong>) of that sale like this:

```json
{
  "id": "a604d16b-a999-bd9c-11e5-504fe9bb1492",
  "register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",
  ...,
  "register_sale_products": [
    {
      "product_id": "b1db66d5-f019-11e3-a0f5-b8ca3a64f8f4",
      "quantity": 1,
      "price": 20,
      "tax": 3,
      "tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
      "loyalty_value": 2
    }
  ],
  ...
}
```

> **Note:**
> <strong><em>loyalty\_value</em></strong> is unit value and will be multiplied by the <strong><em>quantity</em></strong>.

* * *

#<a name="redeeming"></a>Redeeming loyalty

The only way loyalty can be redeemed or the <strong><em>loyalty\_balance</em></strong> decreased for a customer is by using it for a payment on a sale.

##<a name="payment_types"></a>Payment types

The first thing required to add a loyalty payment to a sale is the <strong><em>payment\_type\_id</em></strong>. It is the <strong><em>id</em></strong> of a <strong><em>payment\_type</em></strong> object which can be retrieved from the <strong><em>/api/payment\_types</em></strong> endpoint. A typical payload from that endpoint will contain data like this:

```json
{
    "payment_types": [
        {
            "id": "b1e1d70e-f019-11e3-a0f5-b8ca3a64f8f4",
            "name": "Cash",
            ...
        },
        {
            "id": "b1e231c1-f019-11e3-a0f5-b8ca3a64f8f4",
            "name": "Credit Card",
            ...
        },
        {
            "id": "dc85058a-a683-11e5-e112-51cc5a8ffc96",
            "name": "Loyalty",
            "payment_type_id": "106",
            ...
        }
    ]
}
```

For accounts with Loyalty enabled, there will always be 1 payment type with <strong><em>payment\_type\_id</em></strong> equal to <strong><em>106</em></strong>. The application should use the <strong><em>id</em></strong> of that payment type to create payments on a sale.

> **Note:**
> In the example above the <strong><em>id</em></strong> to be used for sale would be <strong><em>dc85058a-a683-11e5-e112-51cc5a8ffc96</em></strong> and NOT <strong><em>106</em></strong>. <strong><em>106</em></strong> is just a code which allows for identifying the correct payment type.

##<a name="loyalty_balance"></a>Customer's loyalty balance

The next step in the redemption process should be chekcing how much loyalty customer has in their account. This can be done by checking the <strong><em>loyalty\_balance</em></strong> for the particular cystomer, which can be requested from <strong><em>/api/customers?id={customer\_id}</em></strong>.

##<a name="payment"></a>Payment

The final step of redeeming loyalty is adding a payment of that type to a new or existing open sale.

> **Note:**
> Loyalty should not be incurred on the portion of the sale's total that was paid with the loyalty payment type.

###<a name="full_payment"></a>Full payment on a new sale

This can be achieved by POSTing a payload like below to the `/api/register_sales` endpoint:

```json
{
    "register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",
    "customer_id": "06e35f89-3783-11e6-ec7e-13193f7bd2ed",
    "user_id": "b1ed6158-f019-11e3-a0f5-b8ca3a64f8f4",
    "status": "CLOSED",
    "register_sale_products": [{
        "product_id": "b1d87b58-f019-11e3-a0f5-b8ca3a64f8f4",
        "quantity": 1,
        "price": 22,
        "tax": 3.3,
        "tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4"
    }],
    "register_sale_payments": [{
        "retailer_payment_type_id": "dc85058a-a683-11e5-e112-51cc5a8ffc96",
        "amount": 20.3
    }]
}
```

###<a name="partial_payment"></a>Partial payment on an existing sale

Let's say we have an existing on-account sale like this:

```json
{
	"id": "a604d16b-a999-80f7-11e6-a51bc47f6155",
	"source": "USER",
	"source_id": "",
	"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",
	"market_id": "1",
	"customer_id": "06e35f89-3783-11e6-ec7e-10b1c032f05e",
	"customer_name": "Johnny Bravo",
	"customer": {...},
	"user_id": "b1ed6158-f019-11e3-a0f5-b8ca3a64f8f4",
	"user_name": "piotr.zurek@gmail.com",
	"sale_date": "2016-11-07 18:57:45",
	"created_at": "2016-11-07 18:58:29",
	"updated_at": "2016-11-07 18:58:29",
	"total_price": 60,
	"total_cost": 32,
	"total_tax": 9,
	"tax_name": "GST",
	"note": "",
	"status": "ONACCOUNT",
	"short_code": "xtxsqo",
	"invoice_number": "MR-1603-NZ",
	"return_for": "",
	"register_sale_products": [{
		"id": "a604d16b-a999-80f7-11e6-a51c06f2cb38",
		"product_id": "b1d87b58-f019-11e3-a0f5-b8ca3a64f8f4",
		"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",
		"sequence": "0",
		"handle": "tshirt",
		"sku": "tshirt-white",
		"name": "T-shirt",
		"quantity": 5,
		"price": 12,
		"cost": 6.4,
		"price_set": 0,
		"discount": 0,
		"loyalty_value": 1.38,
		"tax": 1.8,
		"tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
		"tax_name": "GST",
		"tax_rate": 0.15,
		"tax_total": 9,
		"price_total": 60,
		"display_retail_price_tax_inclusive": "1",
		"status": "CONFIRMED",
		"attributes": [{
			"name": "line_note",
			"value": ""
		}]
	}],
	"totals": {
		"total_tax": 9,
		"total_price": 60,
		"total_payment": 0,
		"total_to_pay": 69
	},
	"register_sale_payments": [],
	"taxes": [{
		"id": "b1dfed8b-f019-11e3-a0f5-b8ca3a64f8f4",
		"tax": 9,
		"name": "GST",
		"rate": 0.15
	}]
}
```

The best way to add a partial payment is by taking that full object and adding the new payment details to the `register_sale_payments` list.

```json
    "register_sale_payments": [{
        "retailer_payment_type_id": "dc85058a-a683-11e5-e112-51cc5a8ffc96",
        "amount": 20.3
    }]
```

It is also not necessary to include read-only items like `taxes` or `totals` so the final payload used to add the payment could look like this:

```json
{
	"id": "a604d16b-a999-80f7-11e6-a51bc47f6155",
	"source": "USER",
	"source_id": "",
	"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",
	"market_id": "1",
	"customer_id": "06e35f89-3783-11e6-ec7e-10b1c032f05e",
	"customer_name": "Johnny Bravo",
	"customer": {...},
	"user_id": "b1ed6158-f019-11e3-a0f5-b8ca3a64f8f4",
	"user_name": "k@gmail.com",
	"sale_date": "2016-11-07 18:57:45",
	"created_at": "2016-11-07 18:58:29",
	"updated_at": "2016-11-07 18:58:29",
	"total_price": 60,
	"total_cost": 32,
	"total_tax": 9,
	"tax_name": "GST",
	"note": "",
	"status": "ONACCOUNT",
	"short_code": "xtxsqo",
	"invoice_number": "MR-1603-NZ",
	"return_for": "",
	"register_sale_products": [{
		"id": "a604d16b-a999-80f7-11e6-a51c06f2cb38",
		"product_id": "b1d87b58-f019-11e3-a0f5-b8ca3a64f8f4",
		"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",
		"sequence": "0",
		"handle": "tshirt",
		"sku": "tshirt-white",
		"name": "T-shirt",
		"quantity": 5,
		"price": 12,
		"cost": 6.4,
		"price_set": 0,
		"discount": 0,
		"loyalty_value": 1.38,
		"tax": 1.8,
		"tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
		"tax_name": "GST",
		"tax_rate": 0.15,
		"tax_total": 9,
		"price_total": 60,
		"display_retail_price_tax_inclusive": "1",
		"status": "CONFIRMED",
		"attributes": [{
			"name": "line_note",
			"value": ""
		}]
	}],
        "register_sale_payments": [{
                "retailer_payment_type_id": "dc85058a-a683-11e5-e112-51cc5a8ffc96",
                "amount": 20.00
        }]
}
```

> **Note:**
> If the partial payment you are adding is going to bring the total paid amount to the full sale total, you should also change the status of the sale to an appropriate "closed" status.
> Below are pendinging statuses and their respective closed variations:
> SAVED -> CLOSED
> ONACCOUNT -> ONACCOUNT_CLOSED
> LAYBY -> LAYBY_CLOSED