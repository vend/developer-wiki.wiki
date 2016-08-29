Liquid objects contain attributes to output dynamic content on the page. For example, the product object contains an attribute called name that can be used to output the name of a product. 

Liquid objects are also often referred to as Liquid variables.

To output an object's attribute on the page, wrap them in {{ and }}, as shown below:
</code>
</pre>
<div class="code panel pdl" style="border-width: 1px;">
    <div class="codeContent panelContent pdl">
        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ product.name }} &lt;!-- Output: “T-rex T-shirt” --&gt;</pre>
    </div>
</div>
<p><strong>Below is a list of Liquid objects that the Vend E-commerce Templates supports:</strong></p>
<div class="table-wrap">
    <table style="line-height: 1.42857;" class="confluenceTable">
        <colgroup>
            <col/>
            <col/>
        </colgroup>
        <tbody>
            <tr>
                <th colspan="1" class="confluenceTh">
                    <h1 id="ThemeObjects-Array">Array</h1></th>
                <th colspan="1" class="confluenceTh"><span>Array object is a wrapper object containing other objects eg </span><span>collection.products.</span><span> <span>It contains </span></span><span>the following attributes:</span></th>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"><span>first</span></td>
                <td colspan="1" class="confluenceTd">Get the first element of an array or blank if array contains no elements</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">last</td>
                <td colspan="1" class="confluenceTd">Get the last element of an array or blank if array contains no elements</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">size</td>
                <td colspan="1" class="confluenceTd">Get a number of elements in an array</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"><em>index</em></td>
                <td colspan="1" class="confluenceTd"><span>Allows to access certain element of an array eg collection.products[3] or collection.products.3</span></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-productProduct"><span class="confluence-anchor-link" id="ThemeObjects-product"></span>Product</h1></th>
                <th class="confluenceTh">
                    <p>The <code>product</code> object returns attributes relating to a product that exists in retailers store. The <code>product</code> object contains the following attributes:</p>
                </th>
            </tr>
            <tr>
                <td class="confluenceTd">product.name</td>
                <td class="confluenceTd">Get the name of the product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.handle</td>
                <td class="confluenceTd">Get the slug of the product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.description</td>
                <td class="confluenceTd">Get the description of this product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.variants</td>
                <td class="confluenceTd">Get the set of variants for the product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.master_variant</td>
                <td class="confluenceTd">Get the master variant for a product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.has_variants</td>
                <td class="confluenceTd">Whether the product has variants (i.e is a variant product (true) vs a simple product (false))</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">product.first_available_variant </td>
                <td colspan="1" class="confluenceTd">
                    <p><span>Returns <span>the </span>first product variant that is available for purchase, or alternatively null if no variants exists for purchase. </span>
                    </p>
                    <p><span>In order for a variant to be available for purchase it's <code>variant.inventory_quantity</code></span> must be greater than zero or <code>variant.track_inventory</code><span style="color: rgb(87,87,87);"> must be set to False.</span></p>
                </td>
            </tr>
            <tr>
                <td class="confluenceTd">product.main_image</td>
                <td class="confluenceTd">Get the main image for the product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.url</td>
                <td class="confluenceTd">Get the URL linking to the product. You need this for hyperlinking to this product's detail page from anywhere else in the store</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.images</td>
                <td class="confluenceTd">Get URL for all the images associated with a product and its variants e.g.<br/> {% for image in product.images %} {{ image.src }} {% endfor %}</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.price</td>
                <td class="confluenceTd">Get the price currently being sold at. By default this is the minimum price.</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.price_min</td>
                <td class="confluenceTd">Get the minimum price being sold at for the least expesive variant of this product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.price_max</td>
                <td class="confluenceTd">Get the maximum price being sold at for the most expesive variant of this product</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.price_varies</td>
                <td class="confluenceTd">Get whether the price varies. Returns True if the product's variants have varying prices. Returns False if all variants have the same price.</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.base_price</td>
                <td class="confluenceTd">
                    <p>Get the base price i.e. the general pricebook price of the product.</p>
                    <p><strong>Note </strong>if product has variants and they have different price then product.base_price will return 0.</p>
                </td>
            </tr>
            <tr>
                <td class="confluenceTd">product.base_price_min</td>
                <td class="confluenceTd">Get the minimum base price</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.base_price_max</td>
                <td class="confluenceTd">Get the maximum base price</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.base_price_varies</td>
                <td class="confluenceTd">Get whether the base price varies</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.available</td>
                <td class="confluenceTd">Returns false if all variants' quantities are zero</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.brand.name</td>
                <td class="confluenceTd">Returns the brand for the product</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">product.product_type.name</td>
                <td colspan="1" class="confluenceTd">Returns the product type e.g. General</td>
            </tr>
            <tr>
                <td class="confluenceTd">product.content</td>
                <td class="confluenceTd">Get the description of this product (used on search page when iterating search results)</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">product.type</td>
                <td colspan="1" class="confluenceTd">Always returns &quot;product&quot;<span> string (used on search page when iterating search results)</span></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">product.tags</td>
                <td colspan="1" class="confluenceTd">
                    <p>Returns the <span style="font-family: monospace;line-height: 1.42857;">tag </span>object which returns an array of all product tags. Note tags are returned in the order they were entered in Vend.</p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% for tag in product.tags %}
{{ tag.name }}
{% endfor %}</pre>
                        </div>
                    </div>
                    <p> </p>
                    <p> </p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Ouput</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">summer 
new 
special 
dress</pre>
                        </div>
                    </div>
                    <p> </p>
                    <p> </p>
                </td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">product.options</td>
                <td colspan="1" class="confluenceTd">
                    <p>Returns all options and option values applicable to this product</p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% for name, values in product.options %}
    {{ name }}: [{{ values | join:&quot;, &quot; }}]
    &lt;br /&gt;      
{% endfor %}</pre>
                        </div>
                    </div>
                    <p> </p>
                    <p> </p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Ouput</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Color: White, Black
Size: Small, Medium, Large</pre>
                        </div>
                    </div>
                    <p> </p>
                    <p> </p>
                </td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Variant">Variant</h1></th>
                <th class="confluenceTh"> <span>The <code>variant</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">variant.available</td>
                <td class="confluenceTd">
                    <p>Returns False if selected variant is sold out. Note if <code>variant.track_inventory</code><strong> </strong>is set to False then <code>variant.available </code>will return True</p>
                </td>
            </tr>
            <tr>
                <td class="confluenceTd">variant.id</td>
                <td class="confluenceTd">Get the ID of the variant</td>
            </tr>
            <tr>
                <td class="confluenceTd">variant.name</td>
                <td class="confluenceTd">Returns the concatenation of all the variant's option values, joined by &quot; / &quot; e.g. Small/Yellow</td>
            </tr>
            <tr>
                <td class="confluenceTd">variant.price</td>
                <td class="confluenceTd">Get the price variant is currently being sold at</td>
            </tr>
            <tr>
                <td class="confluenceTd">variant.base_price</td>
                <td class="confluenceTd">Get the base price i.e. recommended retail price for variant</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">variant.track_inventory</td>
                <td colspan="1" class="confluenceTd"><span>Whether we track inventory for this variant at Vend. Returns True if Vend Track Inventory is enabled.</span></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">variant.inventory_quantity</td>
                <td colspan="1" class="confluenceTd">Returns current inventory level for this variant (can also return negative value). If <code>variant.track_inventory</code><strong> </strong><span>is set to False</span> then returns 0.</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">variant.options</td>
                <td colspan="1" class="confluenceTd">
                    <p>Returns option values specific to current product variant</p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% for variant in product.variants %}
    Variant &quot;{{ variant.name }}&quot;: 
    {% for option,value in variant.options %}
        {{ option }} - {{ value }}
    {% endfor %}
    &lt;br /&gt;
{% endfor %}</pre>
                        </div>
                    </div>
                    <p> </p>
                    <p> </p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Ouput</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Variant &quot;White / Small&quot;: Color - White Size - Small
Variant &quot;White / Medium&quot;: Color - White Size - Medium
Variant &quot;Gold / Large&quot;: Color - Gold Size - Large</pre>
                        </div>
                    </div>
                    <p> </p>
                    <p> </p>
                </td>
            </tr>
            <tr>
                <td class="confluenceTd"> </td>
                <td class="confluenceTd"> </td>
            </tr>
            <tr>
                <th colspan="1" class="confluenceTh">
                    <h1 id="ThemeObjects-Tag">Tag</h1></th>
                <th colspan="1" class="confluenceTh"> The <code>tag</code> object contains the following attributes:</th>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">tag.name</td>
                <td colspan="1" class="confluenceTd">Returns the name of the product tag</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Collections">Collections</h1></th>
                <th class="confluenceTh"><span>The <code>collection</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">collection.products</td>
                <td class="confluenceTd">Get the set of products associated with this collection</td>
            </tr>
            <tr>
                <td class="confluenceTd">collection.name</td>
                <td class="confluenceTd">Get the name of the collection</td>
            </tr>
            <tr>
                <td class="confluenceTd">collection.handle</td>
                <td class="confluenceTd">Get the unique slug of the collection</td>
            </tr>
            <tr>
                <td class="confluenceTd">collection.description</td>
                <td class="confluenceTd">Get the description of the collection</td>
            </tr>
            <tr>
                <td class="confluenceTd">collection.products_count</td>
                <td class="confluenceTd">Get the number of products in the collection</td>
            </tr>
            <tr>
                <td class="confluenceTd">collection.sort_by</td>
                <td class="confluenceTd">Get what the products in the collection should be sorted by.</td>
            </tr>
            <tr>
                <td class="confluenceTd">collection.url</td>
                <td class="confluenceTd">Get the URL linking to the collection. You need this for hyperlinking to this collection from anywhere else in the store</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Page">Page</h1></th>
                <th class="confluenceTh">The <code>page</code> object returns information about static pages that user has setup. <span>The <code>page</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">page.name</td>
                <td class="confluenceTd">Get the title of the page</td>
            </tr>
            <tr>
                <td class="confluenceTd">page.handle</td>
                <td class="confluenceTd">Get the slug of the page (alias to getSlug)</td>
            </tr>
            <tr>
                <td class="confluenceTd">page.content</td>
                <td class="confluenceTd">Get the content of the page</td>
            </tr>
            <tr>
                <td class="confluenceTd">page.type</td>
                <td class="confluenceTd">Returns &quot;page&quot; (used on search page when iterating search results)</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">page.url</td>
                <td colspan="1" class="confluenceTd"><span>Get the URL linking to the page. You need this for hyperlinking to this page from anywhere else in the store</span></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th colspan="1" class="confluenceTh">
                    <h1 id="ThemeObjects-Search">Search</h1></th>
                <th colspan="1" class="confluenceTh">The <code>search</code> object contains the following attributes:</th>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">search.terms</td>
                <td colspan="1" class="confluenceTd">Returns the search query which was entered in the search box</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">search.performed</td>
                <td colspan="1" class="confluenceTd">Returns true if search was performed and false if search page was loaded with no search query (no search was performed)</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">search.results</td>
                <td colspan="1" class="confluenceTd">Get array of search results returned. The items in the array can be products and pages.</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">search.results_count</td>
                <td colspan="1" class="confluenceTd">Get number of search results returned</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">search.url</td>
                <td colspan="1" class="confluenceTd"><span>Get the URL linking to the search. You need this for hyperlinking to this search from anywhere else in the store</span></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">search.sort_by</td>
                <td colspan="1" class="confluenceTd"><span>Get what the search results should be sorted by</span></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Paginate">Paginate</h1></th>
                <th class="confluenceTh"> <span>The <code>paginate</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.current_page</td>
                <td class="confluenceTd">Get the current page</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.current_offset</td>
                <td class="confluenceTd">How many items did we skip over so far e.g. if you are paginating by 2 and are on the 3rd page then this would return 4 </td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.items</td>
                <td class="confluenceTd">Get the total amount of items in this collection</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.next</td>
                <td class="confluenceTd">Exists if there is a next page.</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.next.url</td>
                <td class="confluenceTd">Url of the next page</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.next.title</td>
                <td class="confluenceTd">Returns the title of the link e.g. next</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.next.islink</td>
                <td class="confluenceTd">Returns true if the part is a link, returns false if it is not.</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.previous</td>
                <td class="confluenceTd">Exists if there is a previous page.</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.previous.url</td>
                <td class="confluenceTd">Url of the previous page</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.previous.title</td>
                <td class="confluenceTd">Returns the title of the link e.g. previous</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.previous.islink</td>
                <td class="confluenceTd">Returns true if the part is a link, returns false if it is not.</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.page_size</td>
                <td class="confluenceTd">Get the size of each page i.e. the amount of items displayed in each page</td>
            </tr>
            <tr>
                <td class="confluenceTd">paginate.pages</td>
                <td class="confluenceTd">Get the  amount of pages there are e.g. if showing 20 products per page and 100 products all together then returns 5</td>
            </tr>
            <tr>
                <td class="confluenceTd"> </td>
                <td class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Cart">Cart</h1></th>
                <th class="confluenceTh"> <span>The <code>cart</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">cart.item_count</td>
                <td class="confluenceTd">Get the number of items currently in the shopping cart.</td>
            </tr>
            <tr>
                <td class="confluenceTd">cart.items</td>
                <td class="confluenceTd">Get all the line items in the cart</td>
            </tr>
            <tr>
                <td class="confluenceTd">cart.total_price</td>
                <td class="confluenceTd">Get the total price of the cart, excluding tax and shipping as they are shown/recalculated at Order Summary.</td>
            </tr>
            <tr>
                <td class="confluenceTd">cart.errors</td>
                <td class="confluenceTd">Returns an error object when there was a problem </td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">cart.note</td>
                <td colspan="1" class="confluenceTd"><span style="color: rgb(87,87,87);">Lets you capture more information on the cart page. You can do this by submitting the cart form with an HTML </span><code>textarea</code><span style="color: rgb(87,87,87);"> like <code>&lt;textarea name=&quot;note&quot;&gt;{{ cart.note }}&lt;/textarea&gt;</code></span></td>
            </tr>
            <tr>
                <td class="confluenceTd"> </td>
                <td class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-CartError">Cart Error</h1></th>
                <th class="confluenceTh">The <code>error</code> object returns information relating to any errors that occur in the <code>cart</code> object. <span>The <code>errors</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">error.id</td>
                <td class="confluenceTd">Get ID related to error</td>
            </tr>
            <tr>
                <td class="confluenceTd">error.title</td>
                <td class="confluenceTd">Get title for the error</td>
            </tr>
            <tr>
                <td class="confluenceTd">error.description</td>
                <td class="confluenceTd">Get description for the error</td>
            </tr>
            <tr>
                <td class="confluenceTd"> </td>
                <td class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Item">Item</h1></th>
                <th class="confluenceTh">
                    <p>The <code>item</code> object represents a single line in the cart object. There is one line item for each distinct product variant in the cart. The <code>item</code> object can be accessed via the <code>cart.items</code> object.</p>
                    <p><span>The <code>item</code> object contains the following attributes:</span></p>
                </th>
            </tr>
            <tr>
                <td class="confluenceTd">item.id</td>
                <td class="confluenceTd">Get the id of the line item</td>
            </tr>
            <tr>
                <td class="confluenceTd">item.line_price</td>
                <td class="confluenceTd">Get the combined price of all the items in the line item. This is the equivalent of item.price times item.quantity</td>
            </tr>
            <tr>
                <td class="confluenceTd">item.quantity</td>
                <td class="confluenceTd">Get the quantity for a line item</td>
            </tr>
            <tr>
                <td class="confluenceTd">item.price</td>
                <td class="confluenceTd">Get the price for the line items variant i.e. returns the unit price</td>
            </tr>
            <tr>
                <td class="confluenceTd">item.product</td>
                <td class="confluenceTd">Get all of the data associated with the product object e.g. item.product.description will return the description of the product associated with the line item variant</td>
            </tr>
            <tr>
                <td class="confluenceTd">item.variant</td>
                <td class="confluenceTd">Get all of the data associated with the variant object e.g. item.variant.base_price will return the base price i.e. recommended retail price of the line item </td>
            </tr>
            <tr>
                <td class="confluenceTd">item.image</td>
                <td class="confluenceTd">Get the image associated with the line item i.e. the product.main_image</td>
            </tr>
            <tr>
                <td class="confluenceTd"> </td>
                <td class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Navigation">Navigation</h1></th>
                <th class="confluenceTh">The <code>navigation</code> object represent the navigation that user sets up e.g. Main Menu or Footer. <span>The <code>navigation</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">navigation.id</td>
                <td class="confluenceTd">Get the id for the navigation</td>
            </tr>
            <tr>
                <td class="confluenceTd">navigation.handle</td>
                <td class="confluenceTd">Get the handle for the navigation</td>
            </tr>
            <tr>
                <td class="confluenceTd">navigation.name</td>
                <td class="confluenceTd">Get the name of the navigation</td>
            </tr>
            <tr>
                <td class="confluenceTd">navigation.links</td>
                <td class="confluenceTd">Get an array of links in the navigation</td>
            </tr>
            <tr>
                <td class="confluenceTd"> </td>
                <td class="confluenceTd"> </td>
            </tr>
            <tr>
                <th class="confluenceTh">
                    <h1 id="ThemeObjects-Link">Link</h1></th>
                <th class="confluenceTh">The <code>link</code> object represents the information relating to the online store. <span>The <code>shop</code> object contains the following attributes:</span></th>
            </tr>
            <tr>
                <td class="confluenceTd">active</td>
                <td class="confluenceTd">Returns true if the link is active</td>
            </tr>
            <tr>
                <td class="confluenceTd">title</td>
                <td class="confluenceTd">Get the title of the link</td>
            </tr>
            <tr>
                <td class="confluenceTd">type</td>
                <td class="confluenceTd">Get the type of link e.g front page, page, collection, http</td>
            </tr>
            <tr>
                <td class="confluenceTd">url</td>
                <td class="confluenceTd">Get the url of the link</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th colspan="1" class="confluenceTh">
                    <h1 id="ThemeObjects-Store">Store</h1></th>
                <th colspan="1" class="confluenceTh"><strong>The <code>store</code> object represents the general information relating to the online store. The <code>store</code> object contains the following attributes:</strong></th>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">name</td>
                <td colspan="1" class="confluenceTd">Returns the name of the online store as defined in General Settings page</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">meta_title</td>
                <td colspan="1" class="confluenceTd">Returns the home page title for the online store as defined in General Settings page</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">meta_description</td>
                <td colspan="1" class="confluenceTd"><span>Returns the meta description for the online store as defined in General Settings page </span></td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">meta_keywords</td>
                <td colspan="1" class="confluenceTd">Returns the meta keywords for the online store as defined in General Settings page</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th colspan="1" class="confluenceTh">
                    <h1 id="ThemeObjects-Form">Form</h1></th>
                <th colspan="1" class="confluenceTh">
                    <p><strong>The <code>form</code> object</strong> is used within the form tag. It contains the following additional attributes:</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">form.<span style="color: rgb(24,54,145);">posted_successfully</span></td>
                <td colspan="1" class="confluenceTd">Returns true if form was submitted and successfully passed through validation</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">form.errors</td>
                <td colspan="1" class="confluenceTd">Returns form errors if form was submitted and contains errors</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">form.<em>field</em></td>
                <td colspan="1" class="confluenceTd">Returns value of a form field if form was submitted eg form.email will return value of email address field entered by user</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
            <tr>
                <th colspan="1" class="confluenceTh">
                    <h1 id="ThemeObjects-FormError">Form Error</h1></th>
                <th colspan="1" class="confluenceTh">The <code>error</code> object returns information relating to any errors that occur while form processing. <span>It contains </span>the following attributes:</th>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">error.field</td>
                <td colspan="1" class="confluenceTd">Name of a field which did not pass validation. If the error is general and related to the whole form blank is returned</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd">error.message</td>
                <td colspan="1" class="confluenceTd">Error message</td>
            </tr>
            <tr>
                <td colspan="1" class="confluenceTd"> </td>
                <td colspan="1" class="confluenceTd"> </td>
            </tr>
        </tbody>
    </table>
</div>
<p> </p>
<p> </p>
</div>
</div>

</html>