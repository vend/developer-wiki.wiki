# Minimal payload

```json
{
	"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",
	"user_id": "b1ed6158-f019-11e3-a0f5-b8ca3a64f8f4",
	"status": "SAVED",
	"register_sale_products": [{
		"product_id": "b1d87b58-f019-11e3-a0f5-b8ca3a64f8f4",
		"quantity": 1,
		"price": 12,
		"tax": 1.8,
		"tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4"
	}]
}
```

# Full payload with explanation

```json
{
	"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",                  
	"customer_id": "06e35f89-3783-11e6-ec7e-13193f7bd2ed",                  
	"user_id": "b1ed6158-f019-11e3-a0f5-b8ca3a64f8f4",                      
	"sale_date": "2016-05-05 23:35:34",                                     
	"note": "",                                                             
	"status": "CLOSED",                                                     
	"short_code": "mlzs94",                                                 
	"invoice_number": "MR-1484-NZ",                                         
	"invoice_sequence": 1484,                                               
	"register_sale_products": [{                                            
		"product_id": "b1d87b58-f019-11e3-a0f5-b8ca3a64f8f4",               
		"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",              
		"sequence": "0",                                                    
		"quantity": 1,                                                      
		"price": 22,                                                        
		"cost": 20,                                                         
		"price_set": 0,                                                     
		"discount": 0,                                                      
		"loyalty_value": 0,                                                 
		"tax": 3.3,                                                         
		"tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",                   
		"status": "CONFIRMED"                                               
	}],
	"register_sale_payments": [{                                            
		"register_id": "b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4",              
		"retailer_payment_type_id": "b1e1d70e-f019-11e3-a0f5-b8ca3a64f8f4", 
		"payment_date": "2016-05-05 23:35:34",                              
		"amount": 25.3                                                      
	}]
}
```

## Definitions

| Attribute | Sample Value | Description |
|-----------|:------------:|-------------|
| `register_id` | `"b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4"` |  |
| `customer_id` | `"06e35f89-3783-11e6-ec7e-13193f7bd2ed" |  |
| `user_id` | `"b1ed6158-f019-11e3-a0f5-b8ca3a64f8f4"` |  |
| `sale_date` | `"2016-05-05 23:35:34"` |  |
| `note` | `""` |  |
| `status` | `"CLOSED"` |  |
| `short_code` | `"mlzs94"` |  |
| `invoice_number` | `"MR-1484-NZ"` |  |
| `invoice_sequence` | `1484` |  |
| `register_sale_products` | `[]` | An array of line items - definition of attributes in a table below |
| `register_sale_payments` | `[]` | An array of payments - definition of attributes in a table below |

| Attribute | Sample Value | Description |
|----------	|:------------:|-------------|
| `product_id` | `"b1d87b58-f019-11e3-a0f5-b8ca3a64f8f4"` |  |
| `register_id` | `"b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4"` |  |
| `sequence` | `0` |  |
| `quantity` | `1` |  |
| `price` | `22` |  |
| `cost` | `20` |  |
| `price_set` | `0` |  |
| `discount` | `0` |  |
| `loyalty_value` | `2.0` |  |
| `tax` |  | `3.3` |
| `tax_id` | `"b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4"` |  |
| `status` | `"SAVED"` |  |

| Attribute | Sample Value | Description |
|----------	|:------------:|-------------|
| `register_id` | `"b1e198a9-f019-11e3-a0f5-b8ca3a64f8f4"` |  |
| `retailer_payment_type_id` | `"b1e1d70e-f019-11e3-a0f5-b8ca3a64f8f4"` |  |
| `payment_date` | `"2016-05-05 23:35:34"` |  |
| `amount` | `25.3` |  |
