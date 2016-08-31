### Usage:

This endpoint can be used to open a sale, previously created via the REST API, in one of Vend POS client apps: Register for iPad, Register for Mac & PC & Sell Screen (**_deprecated_**), The integrating application may depending on the intended use, use the URL specified below to either embed the Vend web page in an iframe or use the iOS deep linking to open it directly inside the native iOS application.

### URL:

`https://{domain_prefix}.vendhq.com/redirect/1.0/sales/{id}`

Optional parameters:
 * `platform= {web/ios}` - if not supplied it defaults to `web`.
 * `action=(pay)` - currently the only acction supported is `pay` which will cause the client app to open directly in the payment dialogue.
 * `callback_url={url}` - only supported for `platform=ios` allows the integrator to specify a url (deep link) for the application which the request originated from. If you specify a callback_url, the body will contain
    
```json
{
    "success": true,
    "sale_status": "{sale_status}"
}
```

### Example workflow

1. Create a sale in Vend via the REST API as described in Vend API documentation. 
2. Based on the sale `id` from the response in the previous step open the sale in your app using the link above.
3. The cashier will complete the sale and depending on the platform 1 of 2 things will happen:
  - `ios` - if the `callback_url` is specified the application will attempt to open that URL and pass the sale status payload,
  - `web` - if Vend was opened in an iframe, this iframe will send a postMessage event in 1 of 2 forms:
    - for the new Register app:

    ```json
    {
      "eventName": "sale:complete",
      "data": {
        "sale": {
          "id": "<sale id or localId>",
          "status": "<sale status>"
        }
      }
    }
    ```

    - for the Sell Screen:

    ```json
    {
        "event": "vend.register_sale.complete",
        "id": "xxx-xxx-xxx-xxx"
    }
    ```
