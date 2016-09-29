The following steps can be used to create a set of variant products

# 1. Create main/parent product

All the usual required data (`name`, `sku`, `handle` and `retail_price`) needs to be posted along with at least one set of variant options. It can be done by sending a POST request with the following payload to

```
http://{domain_prefix}.vendhq.com/api/products
```

Request payload:

```json
{
	"name": "API Variant",
	"sku": "api_variant_sku",
	"handle": "api_variant_handle",
	"retail_price": 123.45678,
	"variant_option_one_name": "sample_color",
	"variant_option_one_value": "yellow"
}
```

Response payload:

```json
{
	"product": {
		"id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
		"source_id": "",
		"variant_source_id": "",
		"handle": "api_variant_handle",
		"type": "",
		"has_variants": true,
		"variant_parent_id": "",
		"variant_option_one_name": "",
		"variant_option_one_value": "yellow",
		"variant_option_two_name": "",
		"variant_option_two_value": "",
		"variant_option_three_name": "",
		"variant_option_three_value": "",
		"active": true,
		"name": "API Variant / yellow",
		"base_name": "API Variant",
		"description": "",
		"image": "",
		"image_large": "",
		"images": null,
		"sku": "api_variant_sku",
		"tags": "",
		"brand_id": "",
		"brand_name": "",
		"supplier_name": "",
		"supplier_code": "",
		"supply_price": "0.00",
		"account_code_purchase": "",
		"account_code_sales": "",
		"track_inventory": true,
		"button_order": "",
		"inventory": [],
		"price_book_entries": [{
			"id": "c30a9c5d-f34a-5650-5aa7-22cc820ea3aa",
			"product_id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
			"price_book_id": "b1cc4593-f019-11e3-a0f5-b8ca3a64f8f4",
			"price_book_name": "General Price Book (All Products)",
			"type": "BASE",
			"outlet_name": "",
			"outlet_id": "",
			"customer_group_name": "",
			"customer_group_id": "b1ca8902-f019-11e3-a0f5-b8ca3a64f8f4",
			"price": 107.35391,
			"loyalty_value": null,
			"tax": 16.10309,
			"tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
			"tax_rate": 0.15,
			"tax_name": "GST",
			"display_retail_price_tax_inclusive": 1,
			"min_units": "",
			"max_units": "",
			"valid_from": "",
			"valid_to": ""
		}],
		"price": 107.35391,
		"tax": 16.10309,
		"tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
		"tax_rate": 0.15,
		"tax_name": "GST",
		"taxes": null,
		"display_retail_price_tax_inclusive": 1,
		"updated_at": "2016-09-29 12:45:43",
		"deleted_at": ""
	}
}
```
> **NOTE:** You can see above that the `variant_option_one_name` value appears as black, even though it was submitted in the payload. That is because variant options are only active for variant products and our product doesn't really have any variant children yet. Don't worry, we'll create them in a second.


2. Create the first variant

In order to do that, we'll need to post a very similar payload as for the main product. There are 2 things that we **have** to change, the `sku` and the variant option value. The important thing to make sure of here is that the `handle` has to be exactly the same as the one of the parent product.

Request payload:

```json
{
	"name": "API Variant",
	"sku": "api_variant_sku_1",
	"handle": "api_variant_handle",
	"retail_price": 123.45678,
	"variant_option_one_name": "sample_color",
	"variant_option_one_value": "orange"
}
```

Response payload:

```json
{
    "product": {
        "id": "06bf537b-c783-11e6-f6b9-85d842b2f7a5",
        "source_id": "",
        "variant_source_id": "",
        "handle": "api_variant_handle",
        "type": "",
        "has_variants": false,
        "variant_parent_id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
        "variant_option_one_name": "",
        "variant_option_one_value": "orange",
        "variant_option_two_name": "",
        "variant_option_two_value": "",
        "variant_option_three_name": "",
        "variant_option_three_value": "",
        "active": true,
        "name": "API Variant / orange",
        "base_name": "API Variant",
        "description": "",
        "image": "",
        "image_large": "",
        "images": null,
        "sku": "api_variant_sku_1",
        "tags": "",
        "brand_id": "",
        "brand_name": "",
        "supplier_name": "",
        "supplier_code": "",
        "supply_price": "0.00",
        "account_code_purchase": "",
        "account_code_sales": "",
        "track_inventory": true,
        "button_order": "",
        "inventory": [],
        "price_book_entries": [
            {
                "id": "b0d3cd60-0b35-b65a-745b-196101273ad4",
                "product_id": "06bf537b-c783-11e6-f6b9-85d842b2f7a5",
                "price_book_id": "b1cc4593-f019-11e3-a0f5-b8ca3a64f8f4",
                "price_book_name": "General Price Book (All Products)",
                "type": "BASE",
                "outlet_name": "",
                "outlet_id": "",
                "customer_group_name": "",
                "customer_group_id": "b1ca8902-f019-11e3-a0f5-b8ca3a64f8f4",
                "price": 107.35391,
                "loyalty_value": null,
                "tax": 16.10309,
                "tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
                "tax_rate": 0.15,
                "tax_name": "GST",
                "display_retail_price_tax_inclusive": 1,
                "min_units": "",
                "max_units": "",
                "valid_from": "",
                "valid_to": ""
            }
        ],
        "price": 107.35391,
        "tax": 16.10309,
        "tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
        "tax_rate": 0.15,
        "tax_name": "GST",
        "taxes": null,
        "display_retail_price_tax_inclusive": 1,
        "updated_at": "2016-09-29 13:04:16",
        "deleted_at": ""
    }
}
```

3. Create another variant

Let's just create another variant to have some more data to present.

```json
{
	"name": "API Variant",
	"sku": "api_variant_sku_2",
	"handle": "api_variant_handle",
	"retail_price": 123.45678,
	"variant_option_one_name": "sample_color",
	"variant_option_one_value": "red"
}
```

```json
{
    "product": {
        "id": "06bf537b-c783-11e6-f6b9-85d80bdc36c0",
        "source_id": "",
        "variant_source_id": "",
        "handle": "api_variant_handle",
        "type": "",
        "has_variants": false,
        "variant_parent_id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
        "variant_option_one_name": "",
        "variant_option_one_value": "red",
        "variant_option_two_name": "",
        "variant_option_two_value": "",
        "variant_option_three_name": "",
        "variant_option_three_value": "",
        "active": true,
        "name": "API Variant / red",
        "base_name": "API Variant",
        "description": "",
        "image": "",
        "image_large": "",
        "images": null,
        "sku": "api_variant_sku_2",
        "tags": "",
        "brand_id": "",
        "brand_name": "",
        "supplier_name": "",
        "supplier_code": "",
        "supply_price": "0.00",
        "account_code_purchase": "",
        "account_code_sales": "",
        "track_inventory": true,
        "button_order": "",
        "inventory": [],
        "price_book_entries": [
            {
                "id": "4a454435-31c1-0fa1-bbe1-469d1375598f",
                "product_id": "06bf537b-c783-11e6-f6b9-85d80bdc36c0",
                "price_book_id": "b1cc4593-f019-11e3-a0f5-b8ca3a64f8f4",
                "price_book_name": "General Price Book (All Products)",
                "type": "BASE",
                "outlet_name": "",
                "outlet_id": "",
                "customer_group_name": "",
                "customer_group_id": "b1ca8902-f019-11e3-a0f5-b8ca3a64f8f4",
                "price": 107.35391,
                "loyalty_value": null,
                "tax": 16.10309,
                "tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
                "tax_rate": 0.15,
                "tax_name": "GST",
                "display_retail_price_tax_inclusive": 1,
                "min_units": "",
                "max_units": "",
                "valid_from": "",
                "valid_to": ""
            }
        ],
        "price": 107.35391,
        "tax": 16.10309,
        "tax_id": "b1d192bc-f019-11e3-a0f5-b8ca3a64f8f4",
        "tax_rate": 0.15,
        "tax_name": "GST",
        "taxes": null,
        "display_retail_price_tax_inclusive": 1,
        "updated_at": "2016-09-29 13:03:16",
        "deleted_at": ""
    }
}
```

4. Take a look at the parent product

We can do that by making a GET request to:

```
http://{domain_prefix}.vendhq.com/api/products
```

```json
{
    "products": [
        {
            "id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
            "source_id": "",
            "variant_source_id": "",
            "handle": "api_variant_handle",
            "type": "",
            "has_variants": true,
            "variant_parent_id": "",
            "variant_option_one_name": "sample_color",
            "variant_option_one_value": "yellow",
            "variant_option_two_name": "",
            "variant_option_two_value": "",
            "variant_option_three_name": "",
            "variant_option_three_value": "",
            "active": true,
            "name": "API Variant / yellow",
            "base_name": "API Variant",
        ...
}
```

Because this product finally has valid variants, the `variant_option_one_name` is returned with its value.

5. Get all the variants

We can also use the `handle` query parameter to retrieve all the products with a given handle, which effectively means all the variants (parent and children):

```
https://{domain_prefix}.vendhq.com/api/products?handle=api_variant_handle
```

```
{
    "products": [
        {
            "id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
            "source_id": "",
            "variant_source_id": "",
            "handle": "api_variant_handle",
            "type": "",
            "has_variants": true,
            "variant_parent_id": "",
            "variant_option_one_name": "sample_color",
            "variant_option_one_value": "yellow",
        ...
        },
        {
            "id": "06bf537b-c783-11e6-f6b9-85d842b2f7a5",
            "source_id": "",
            "variant_source_id": "",
            "handle": "api_variant_handle",
            "type": "",
            "has_variants": false,
            "variant_parent_id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
            "variant_option_one_name": "sample_color",
            "variant_option_one_value": "orange"
        ...
        },
        {
            "id": "06bf537b-c783-11e6-f6b9-85d80bdc36c0",
            "source_id": "",
            "variant_source_id": "",
            "handle": "api_variant_handle",
            "type": "",
            "has_variants": false,
            "variant_parent_id": "06bf537b-c783-11e6-f6b9-85d5ab5a0c45",
            "variant_option_one_name": "sample_color",
            "variant_option_one_value": "red"
        ...
        }
    ]
}
```
