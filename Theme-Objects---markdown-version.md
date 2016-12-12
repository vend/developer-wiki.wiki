Liquid objects contain attributes to output dynamic content on the page. For example, the product object contains an attribute called name that can be used to output the name of a product. 

Liquid objects are also often referred to as Liquid variables.

To output an object's attribute on the page, wrap them in `{{` and `}}`, as shown below:

```
{{ product.name }} <!-- Output: “T-rex T-shirt” -->
```

| Array |  |
|:---:|:---:|
| `first` | Get the first element of an array or blank if array contains no elements |
| `last` | Get the last element of an array or blank if array contains no elements |
| `size` | Get a number of elements in an array |
| `index` | Allows to access certain element of an array eg collection.products[3] or collection.products.3 |

| Product |  |
|:---:|:---:|
| `product.name` | Get the name of the product |
| `product.handle` | Get the slug of the product |
| `` |  |

| Variant |  |
|:---:|:---:|
| `` |  |

|  |  |
|:---:|:---:|
| `` |  |

|  |  |
|:---:|:---:|
| `` |  |