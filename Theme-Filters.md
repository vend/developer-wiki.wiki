<ul class='toc-indentation'>
<li><a href='#ThemeFilters-Introduction'>Introduction</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-MoneyFilters'>Money Filters </a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-money'>money</a></li>
<li><a href='#ThemeFilters-money_without_currency'>money_without_currency</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-StringFilters'>String Filters</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-append'>append</a></li>
<li><a href='#ThemeFilters-camelcase'>camelcase</a></li>
<li><a href='#ThemeFilters-capitalize'>capitalize</a></li>
<li><a href='#ThemeFilters-title'>title</a></li>
<li><a href='#ThemeFilters-downcase/lower'>downcase / lower</a></li>
<li><a href='#ThemeFilters-escape'>escape</a></li>
<li><a href='#ThemeFilters-raw'>raw</a></li>
<li><a href='#ThemeFilters-handle/handleize'>handle / handleize</a></li>
<li><a href='#ThemeFilters-md5'>md5</a></li>
<li><a href='#ThemeFilters-newline_to_br/nl2br'>newline_to_br / nl2br</a></li>
<li><a href='#ThemeFilters-pluralize'>pluralize</a></li>
<li><a href='#ThemeFilters-prepend'>prepend</a></li>
<li><a href='#ThemeFilters-remove'>remove</a></li>
<li><a href='#ThemeFilters-remove_first'>remove_first</a></li>
<li><a href='#ThemeFilters-replace'>replace</a></li>
<li><a href='#ThemeFilters-replace_first'>replace_first</a></li>
<li><a href='#ThemeFilters-slice'>slice</a></li>
<li><a href='#ThemeFilters-split'>split</a></li>
<li><a href='#ThemeFilters-strip'>strip</a></li>
<li><a href='#ThemeFilters-lstrip'>lstrip</a></li>
<li><a href='#ThemeFilters-rstrip'>rstrip</a></li>
<li><a href='#ThemeFilters-strip_html'>strip_html</a></li>
<li><a href='#ThemeFilters-strip_newlines'>strip_newlines</a></li>
<li><a href='#ThemeFilters-truncate'>truncate</a></li>
<li><a href='#ThemeFilters-truncatewords'>truncatewords</a></li>
<li><a href='#ThemeFilters-uniq'>uniq</a></li>
<li><a href='#ThemeFilters-upcase/upper'>upcase / upper</a></li>
<li><a href='#ThemeFilters-url_escape'>url_escape</a></li>
<li><a href='#ThemeFilters-url_param_escape'>url_param_escape</a></li>
<li><a href='#ThemeFilters-reverse'>reverse</a></li>
<li><a href='#ThemeFilters-format'>format</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-MathFilters'>Math Filters</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-abs'>abs </a></li>
<li><a href='#ThemeFilters-ceil'>ceil</a></li>
<li><a href='#ThemeFilters-divided_by'>divided_by</a></li>
<li><a href='#ThemeFilters-floor'>floor</a></li>
<li><a href='#ThemeFilters-minus'>minus</a></li>
<li><a href='#ThemeFilters-plus'>plus</a></li>
<li><a href='#ThemeFilters-round'>round</a></li>
<li><a href='#ThemeFilters-times'>times</a></li>
<li><a href='#ThemeFilters-modulo'>modulo</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-HTMLFilters'>HTML Filters</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-image_tag'>image_tag</a></li>
<li><a href='#ThemeFilters-script_tag'>script_tag</a></li>
<li><a href='#ThemeFilters-stylesheet_tag'>stylesheet_tag</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-InternationalisationFilters'>Internationalisation Filters</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-t'>t</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-URLFilters'>URL Filters</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-img_url'>img_url</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-imagesizeParameters:imagesizes'>Parameters: image sizes</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-within'>within</a></li>
<li><a href='#ThemeFilters-asset_url'>asset_url</a></li>
<li><a href='#ThemeFilters-link_to'>link_to</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-AdditionalFilters'>Additional Filters</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-json'>json</a></li>
<li><a href='#ThemeFilters-default'>default</a></li>
<li><a href='#ThemeFilters-date'>date</a></li>
<li><a href='#ThemeFilters-date_modify'>date_modify</a></li>
<li><a href='#ThemeFilters-number_format'>number_format</a></li>
</ul>
</li>
<li><a href='#ThemeFilters-ArrayFilters'>Array Filters</a>
<ul class='toc-indentation'>
<li><a href='#ThemeFilters-'></a></li>
<li><a href='#ThemeFilters-batch'>batch</a></li>
<li><a href='#ThemeFilters-first'>first</a></li>
<li><a href='#ThemeFilters-join'>join </a></li>
<li><a href='#ThemeFilters-keys'>keys</a></li>
<li><a href='#ThemeFilters-length/size'>length / size</a></li>
<li><a href='#ThemeFilters-sort'>sort</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div><br/></span></p>
                    <h1 id="ThemeFilters-Introduction"><span style="color: rgb(87,87,87);">Introduction</span></h1>
                    <p><span style="color: rgb(87,87,87);">Filters are simple methods that modify the output of numbers, strings, variables and objects. They are placed within an output tag </span><code>{{</code><span style="color: rgb(87,87,87);"> </span><code>}}</code>
                        <span style="color: rgb(87,87,87);"> and are separated with a pipe character </span><code>|</code><span style="color: rgb(87,87,87);">.</span></p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.title = &quot;Awesome Shoes&quot; --&gt;
{{ product.title | upcase }}</pre>
                        </div>
                    </div>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> AWESOME SHOES</pre>
                        </div>
                    </div>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <h2 id="ThemeFilters-MoneyFilters"><span style="color: rgb(87,87,87);">Money Filters</span><span style="color: rgb(87,87,87);"> </span></h2>
                    <h3 id="ThemeFilters-money"><span style="color: rgb(87,87,87);">money</span></h3>
                    <p>Returns money like NZ$10.20 or A$1.20 or $99.99 or €5.55. If value is passed to money filter (rather then object property ie &quot;14.99&quot; instead of variant.price) scale can be provided to override default scale value.</p>
                    <p class="input"><span style="color: rgb(87,87,87);"> </span></p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- USD 25.90 --&gt;
{{ product.master_variant.price|money }}
&lt;!-- AUD 25.90 --&gt;
{{ product.master_variant.price|money }}
&lt;!-- NZD 25.90 --&gt;
{{ &quot;2595000&quot;|money }}
&lt;!-- EUR 25.90 --&gt;
{{ &quot;2595000&quot;|money: 100000 }}
&lt;!-- RUR 25.90 --&gt;
{{ &quot;2595&quot;|money: 100 }}</pre>
                        </div>
                    </div>
                    <div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">$25.90
A$25.90
NZ$25.90
€25.90
RUR25.90</pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h3 id="ThemeFilters-money_without_currency">money_without_currency</h3>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <p>Returns money like 10.20</p>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- EUR 25.90 --&gt;
{{ &quot;2595000&quot;|money }}</pre>
                        </div>
                    </div>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <div>
                        <p> </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">25.90</pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h2 id="ThemeFilters-StringFilters"><span style="color: rgb(87,87,87);">String Filters</span></h2>
                    <h3 id="ThemeFilters-append"><span style="color: rgb(87,87,87);">append</span></h3>
                    <p>Appends characters to a string.</p>
                    <p class="input"> </p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;sales&#39; | append: &#39;.jpg&#39; }}</pre>
                        </div>
                    </div>
                    <div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">sales.jpg</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-camelcase"><span style="color: rgb(87,87,87);"><span class="inline-comment-marker" data-ref="66d9cf1e-f7b8-4c99-884d-b0ff9b3547e3">camelcase</span></span></h3>
                        <p>Converts a string into CamelCase. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;coming-soon&#39; | camelcase }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">ComingSoon</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-capitalize"><span style="color: rgb(87,87,87);">capitalize</span></h3>
                        <p>Capitalizes the first word in a string</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;capitalize me&#39; | capitalize }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Capitalize me</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-title"><span style="color: rgb(87,87,87);">title</span></h3>
                        <p>Returns a titlecased version of the value. Words will start with uppercase letters, all remaining characters are lowercase</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;title me&#39; | title }} </pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Title Me</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-downcase/lower"><span style="color: rgb(87,87,87);">downcase / lower</span></h3>
                        <p>Converts a string into lowercase. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;I WANT THIS TO BE LOWER CASE&#39; | downcase }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">i want this to be lower case</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-escape"><span style="color: rgb(87,87,87);">escape</span></h3>
                        <p><span class="inline-comment-marker" data-ref="890e7504-25d2-4541-8e1f-ea42d41fc80f">Escapes a string.</span> </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;&lt;p&gt;test&lt;/p&gt;&quot; | escape }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> &lt;!-- The &lt;p&gt; tags are not rendered, actual output is --&gt;
&amp;lt;p&amp;gt;test&amp;lt;/p&amp;gt;</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-raw"><span style="color: rgb(87,87,87);">raw</span></h3>
                        <p>Marks the value as being &quot;safe&quot;, which means this variable will not be escaped if <code>raw</code> is the last filter applied to it</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;&lt;p&gt;test&lt;/p&gt;&quot; | strip | raw }}
{{ &quot;&lt;p&gt;test&lt;/p&gt;&quot; | strip }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> &lt;!-- The &lt;p&gt; tags are rendered, actual output is --&gt;
&lt;p&gt;test&lt;/p&gt;
 &lt;!-- The &lt;p&gt; tags are not rendered, actual output is --&gt;
&amp;lt;p&amp;gt;test&amp;lt;/p&amp;gt;</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-handle/handleize"><span style="color: rgb(87,87,87);">handle / handleize</span></h3>
                        <p>Formats a string into a handle.</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;100% M &amp; Ms!!!&#39; | handleize }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">100-m-ms</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-md5"><span style="color: rgb(87,87,87);">md5</span></h3>
                        <p>Converts a string into an MD5 hash.</p>
                        <p>An example use case for this filter is showing the Gravatar image associated with the poster of a blog comment:</p>
                        <p class="input"> </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;img src=&quot;https://www.gravatar.com/avatar/{{ comment.email | remove: &#39; &#39; | strip_newlines | downcase | md5 }}&quot; /&gt; </pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> &lt;img src=&quot;https://www.gravatar.com/avatar/2a95ab7c950db9693c2ceb767784c201&quot; /&gt;</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-newline_to_br/nl2br"><span style="color: rgb(87,87,87);">newline_to_br / nl2br</span></h3>
                        <p>Inserts a &lt;br &gt; linebreak HTML tag in front of each line break in a string. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% capture var %}
One
Two
Three
{% endcapture %}
{{ var | newline_to_br }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">One &lt;br&gt;
Two&lt;br&gt;
Three&lt;br&gt;</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-pluralize"><span style="color: rgb(87,87,87);">pluralize</span></h3>
                        <p>Outputs the singular or plural version of a string based on the value of a number. The first parameter is the singular string and the second parameter is the plural string.</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ cart.item_count }}
{{ cart.item_count | pluralize: &#39;item&#39;, &#39;items&#39; }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">3 items</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-prepend"><span style="color: rgb(87,87,87);">prepend</span></h3>
                        <p>Prepends characters to a string. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;sale&#39; | prepend: &#39;Made a great &#39; }} </pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Made a great sale</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-remove"><span style="color: rgb(87,87,87);">remove</span></h3>
                        <p>Removes all occurrences of a substring from a string. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;Hello, world. Goodbye, world.&quot; | remove: &quot;world&quot; }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Hello, . Goodbye, .</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-remove_first"><span style="color: rgb(87,87,87);">remove_first</span></h3>
                        <p>Removes only the first occurrence of a substring from a string.</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;Hello, world. Goodbye, world.&quot; | remove_first: &quot;world&quot; }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Hello, . Goodbye, world.</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-replace"><span style="color: rgb(87,87,87);">replace</span></h3>
                        <p>Replaces all occurrences of a string with a substring. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.title = &quot;Awesome Shoes&quot; --&gt;
{{ product.title | replace: &#39;Awesome&#39;, &#39;Mega&#39; }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Mega Shoes</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-replace_first"><span style="color: rgb(87,87,87);">replace_first</span></h3>
                        <p>Replaces the first occurrence of a string with a substring.</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.title = &quot;Awesome Awesome Shoes&quot; --&gt;
{{ product.title | replace_first: &#39;Awesome&#39;, &#39;Mega&#39; }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Mega Awesome Shoes</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-slice"><span style="color: rgb(87,87,87);">slice</span></h3>
                        <p>The <code style="line-height: 1.42857;">slice</code> filter returns a substring, starting at the specified index. An optional second parameter can be passed to specify the length of the substring. If no second parameter is given,
                            a substring of one character will be returned. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;hello&quot; | slice: 0 }}
{{ &quot;hello&quot; | slice: 1 }}
{{ &quot;hello&quot; | slice: 1, 3 }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">h
e
ell</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-split"><span style="color: rgb(87,87,87);"><span class="inline-comment-marker" data-ref="6ff7c563-2a12-4642-804f-c566c85208d0">split</span></span></h3>
                        <p>The <code>split</code> filter takes on a substring as a parameter. The substring is used as a delimiter to divide a string into an array. You can output different parts of an array using array filters. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% assign words = &quot;Hi, how are you today?&quot; | split: &#39; &#39; %}

{% for word in words %}
{{ word }}
{% endfor %}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Hi,
how
are
you
today?</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-strip"><span style="color: rgb(87,87,87);">strip</span></h3>
                        <p>Strips tabs, spaces, and newlines (all whitespace) or other characters from the beginning and end of a string</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&quot;{{ &#39;   too many spaces      &#39; | strip }}&quot;
&quot;{{ &#39;   too many dots...&#39; | strip: &quot;.&quot; }}&quot;</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&quot;too many spaces&quot;
&quot;   too many dots&quot;</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-lstrip"><span style="color: rgb(87,87,87);">lstrip</span></h3>
                        <p>Strips tabs, spaces, and newlines (all whitespace) or other characters from the beginning of a string</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&quot;{{ &#39;   too many spaces           &#39; | lstrip }}&quot;
&quot;{{ &#39;...too many dots.............&#39; | lstrip: &quot;.&quot; }}&quot;</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&quot;too many spaces           &quot;
&quot;too many dots.............&quot;</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-rstrip"><span style="color: rgb(87,87,87);">rstrip</span></h3>
                        <p>Strips tabs, spaces, and newlines (all whitespace) or other characters from the end of a string</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&quot;{{ &#39;              too many spaces      &#39; | rstrip }}&quot;
&quot;{{ &#39;..............too many dots........&#39; | rstrip: &quot;.&quot; }}&quot;</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&quot;              too many spaces&quot;
&quot;..............too many dots&quot; </pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-strip_html"><span style="color: rgb(87,87,87);">strip_html</span></h3>
                        <p>Strips all HTML tags from a string. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;&lt;h1&gt;Hello&lt;/h1&gt; World&quot; | strip_html }} </pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Hello World</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-strip_newlines"><span style="color: rgb(87,87,87);line-height: 1.5;">strip_newlines</span></h3>
                        <p>Removes any line breaks/newlines from a string.</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ product.description | strip_newlines }}</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-truncate"><span style="color: rgb(87,87,87);">truncate</span></h3>
                        <p>Truncates a string down to 'x' characters, where x is the number passed as a parameter. An ellipsis (...) is appended to the string and is included in the character count. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;The cat came back the very next day&quot; | truncate: 10 }} </pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> The cat...</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-truncatewords"><span style="color: rgb(87,87,87);">truncatewords</span></h3>
                        <p>Truncates a string down to 'x' words, where x is the number passed as a parameter. An ellipsis (...) is appended to the truncated string.</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;The cat came back the very next day&quot; | truncatewords: 4 }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">The cat came back...</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-uniq"><span style="color: rgb(87,87,87);">uniq</span></h3>
                        <p>Removes any duplicate instances of an element in an array. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% assign fruits = &quot;orange apple banana apple orange&quot; %}
{{ fruits | split: &#39; &#39; | uniq | join: &#39; &#39; }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">orange apple banana</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-upcase/upper"><span style="color: rgb(87,87,87);">upcase / upper</span></h3>
                        <p>Converts a string into uppercase. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;i want this to be uppercase&#39; | upcase }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">I WANT THIS TO BE UPPERCASE</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-url_escape"><span style="color: rgb(87,87,87);">url_escape</span></h3>
                        <p>Identifies all characters in a string that are not allowed in URLS, and replaces the characters with their escaped variants. </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;&lt;hello&gt; &amp; &lt;shopify&gt;&quot; | url_escape }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">%3Chello%3E%20&amp;%20%3Cshopify%3E</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-url_param_escape"><span style="color: rgb(87,87,87);">url_param_escape</span></h3>
                        <p>Replaces all characters in a string that are not allowed in URLs with their escaped variants, including the ampersand (&amp;). </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;&lt;hello&gt; &amp; &lt;shopify&gt;&quot; | url_param_escape }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">%3Chello%3E%20%26%20%3Cshopify%3E</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-reverse"><span style="color: rgb(87,87,87);">reverse</span></h3>
                        <p>Reverses a sequence, a mapping, or a string.</p>
                        <p>For sequences and mappings, numeric keys are not preserved. To reverse them as well, pass <code>true</code> as an argument to the <code>reverse</code> filter:</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;reverse me&quot;|reverse }}
{{ &quot;1&lt;2&lt;3&lt;4&quot;|split:&quot;&lt;&quot;|reverse|join:&quot;&gt;&quot;|raw }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">em esrever
4&gt;3&gt;2&gt;1</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-format"><span style="color: rgb(87,87,87);">format</span></h3>
                        <p>Formats a given string by replacing the placeholders (placeholders follows the <a class="external-link" href="http://www.php.net/sprintf" rel="nofollow">sprintf</a> notation)</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;I like %s and %s.&quot;|format(&quot;apples&quot;, &quot;oranges&quot;) }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">I like apples and oranges.</pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h2 id="ThemeFilters-MathFilters"><span style="color: rgb(87,87,87);">Math Filters</span></h2>
                    <h3 id="ThemeFilters-abs"><span style="color: rgb(87,87,87);">abs</span><span style="color: rgb(87,87,87);"> </span></h3>
                    <p>Returns the absolute value. </p>
                    <div>
                        <p> </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ -4.6 | abs }}
{{ 6 | abs }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">4.6
6</pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h3 id="ThemeFilters-ceil"><span style="color: rgb(87,87,87);">ceil</span></h3>
                    <p><span class="inline-comment-marker" data-ref="190d3577-1ef1-4078-a726-5d865476679d">Rounds</span> an output up to the nearest integer.</p>
                    <div>
                        <p> </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ 4.6 | ceil }}
{{ 4.3 | ceil }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">5
5</pre>
                            </div>
                        </div>
                        <h3 id="ThemeFilters-divided_by"><span style="color: rgb(87,87,87);"><span class="inline-comment-marker" data-ref="7bc36637-3cdb-4599-8ad0-3cf6525b390f">divided_by</span></span></h3>
                        <p>Divides an output by a number. The output is rounded down to the nearest integer. </p>
                        <div>
                            <p> </p>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.price = 200 --&gt;
{{ product.price | divided_by: 10 }}</pre>
                                </div>
                            </div>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">20
 </pre>
                                </div>
                            </div>
                            <h3 id="ThemeFilters-floor"><span style="color: rgb(87,87,87);">floor</span></h3>
                            <p>Rounds an output down to the nearest integer.</p>
                            <div>
                                <p> </p>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ 4.6 | floor }}
{{ 4.3 | floor }}</pre>
                                    </div>
                                </div>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">4
4</pre>
                                    </div>
                                </div>
                                <h3 id="ThemeFilters-minus"><span style="color: rgb(87,87,87);">minus</span></h3>
                                <p>Subtracts a number from an output.</p>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.price = 200 --&gt;
{{ product.price | minus: 15 }}</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">185</pre>
                                        </div>
                                    </div>
                                    <h3 id="ThemeFilters-plus"><span style="color: rgb(87,87,87);">plus</span></h3>
                                    <p>Adds a number to an output.</p>
                                    <div>
                                        <p> </p>
                                        <div class="code panel pdl" style="border-width: 1px;">
                                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                            <div class="codeContent panelContent pdl">
                                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.price = 200 --&gt;
{{ product.price | plus: 15 }}</pre>
                                            </div>
                                        </div>
                                        <div class="code panel pdl" style="border-width: 1px;">
                                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                            <div class="codeContent panelContent pdl">
                                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">215</pre>
                                            </div>
                                        </div>
                                        <h3 id="ThemeFilters-round"><span style="color: rgb(87,87,87);">round</span></h3>
                                        <p>Rounds the output to the nearest integer or specified number of decimals. </p>
                                        <div>
                                            <p> </p>
                                            <div class="code panel pdl" style="border-width: 1px;">
                                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                                <div class="codeContent panelContent pdl">
                                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ 4.6 | round }}
{{ 4.3 | round }}
{{ 4.5612 | round: 2 }}</pre>
                                                </div>
                                            </div>
                                            <div class="code panel pdl" style="border-width: 1px;">
                                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                                <div class="codeContent panelContent pdl">
                                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">5
4
4.56</pre>
                                                </div>
                                            </div>
                                            <h3 id="ThemeFilters-times"><span style="color: rgb(87,87,87);">times</span></h3>
                                            <p>Multiplies an output by a number. </p>
                                            <div>
                                                <p> </p>
                                                <div class="code panel pdl" style="border-width: 1px;">
                                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                                    <div class="codeContent panelContent pdl">
                                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.price = 200 --&gt;
{{ product.price | times: 1.15 }}</pre>
                                                    </div>
                                                </div>
                                                <div class="code panel pdl" style="border-width: 1px;">
                                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                                    <div class="codeContent panelContent pdl">
                                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">230</pre>
                                                    </div>
                                                </div>
                                                <h3 id="ThemeFilters-modulo"><span style="color: rgb(87,87,87);">modulo</span></h3>
                                                <p>Divides an output by a number and returns the remainder.</p>
                                                <div>
                                                    <p> </p>
                                                    <div class="code panel pdl" style="border-width: 1px;">
                                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                                        <div class="codeContent panelContent pdl">
                                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ 12 | modulo: 5 }}</pre>
                                                        </div>
                                                    </div>
                                                    <div class="code panel pdl" style="border-width: 1px;">
                                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                                        <div class="codeContent panelContent pdl">
                                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">2</pre>
                                                        </div>
                                                    </div>
                                                    <p> </p>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <h2 id="ThemeFilters-HTMLFilters"><span style="color: rgb(87,87,87);">HTML Filters</span></h2>
                    <h3 id="ThemeFilters-image_tag"><span style="color: rgb(87,87,87);">image_tag</span></h3>
                    <p>Generates an image tag.<span style="color: rgb(87,87,87);"> </span></p>
                    <div><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;smirking_gnome.gif&#39; | asset_url | img_tag }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;img src=&quot;https://vend-ecom-prod-assets.s3.amazonaws.com/storefront-assets/4f810410-22ac-43c4-965a-5733bce67816/2c0d4fb8-8e01-11e5-b255-0a6afe88c81b/39baaafe-97bf-11e5-b255-0a6afe88c81b.jpg&quot; alt=&quot;&quot; /&gt;</pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h3 id="ThemeFilters-script_tag"><span style="color: rgb(87,87,87);">script_tag</span></h3>
                    <p>Generates a script tag.</p>
                    <div>
                        <p> </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;shop.js&#39; | asset_url | script_tag }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;script src=&quot;https://vend-ecom-prod-assets.s3.amazonaws.com/storefront-assets/4f810410-22ac-43c4-965a-5733bce67816/2c0d4fb8-8e01-11e5-b255-0a6afe88c81b/350b7b27-8e01-11e5-b255-0a6afe88c81b.js&quot; type=&quot;text/javascript&quot;&gt;&lt;/script&gt;</pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h3 id="ThemeFilters-stylesheet_tag"><span style="color: rgb(87,87,87);">stylesheet_tag</span></h3>
                    <p>Generates a stylesheet tag.</p>
                    <div>
                        <p> </p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;shop.css&#39; | asset_url | stylesheet_tag }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;link href=&quot;https://vend-ecom-prod-assets.s3.amazonaws.com/storefront-assets/4f810410-22ac-43c4-965a-5733bce67816/2c0d4fb8-8e01-11e5-b255-0a6afe88c81b/2eecc09f-97c0-11e5-b255-0a6afe88c81b.css&quot; rel=&quot;stylesheet&quot; type=&quot;text/css&quot; media=&quot;all&quot; /&gt;
</pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h2 id="ThemeFilters-InternationalisationFilters"><span style="color: rgb(87,87,87);">Internationalisation Filters</span></h2>
                    <h3 id="ThemeFilters-t"><span style="color: rgb(87,87,87);">t</span></h3>
                    <p>The translation filter retrieves the translated content from the locale file for the active language.<span style="color: rgb(87,87,87);"> </span></p>
                    <p>Passing count to the t filter allows custom pluralisation. Supported pluralization keys are:<span style="color: rgb(87,87,87);"> </span></p>
                    <ul>
                        <li>zero</li>
                        <li>one</li>
                        <li>two</li>
                        <li>other<span style="color: rgb(87,87,87);"> </span></li>
                    </ul>
                    <div><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% if customer %}
&lt;h1&gt;{{ &#39;customer.orders.order_count&#39; | t: count: customer.orders_count }}&lt;/h1&gt;
{% endif %}</pre>
                            </div>
                        </div><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>locales/en.default.json</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{
    &quot;customer&quot;: {
    &quot;orders&quot;: {
        &quot;order_count&quot;: {
            &quot;zero&quot;: &quot;Looks like you haven&#39;t made any orders yet&quot;,
            &quot;one&quot;: &quot;You&#39;ve made one order with us&quot;,
            &quot;other&quot;: &quot;You&#39;ve made {{ count }} orders with us&quot;
        }
    }
  }
}</pre>
                            </div>
                        </div>
                        <div><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">// count = 1
&lt;h1&gt;You&#39;ve made one order with us&lt;/h1&gt;

// count = 12
&lt;h1&gt;You&#39;ve made 12 orders with us&lt;/h1&gt;</pre>
                                </div>
                            </div>
                            <p> </p>
                        </div>
                    </div>
                    <h2 id="ThemeFilters-URLFilters"><span style="color: rgb(87,87,87);">URL Filters</span></h2>
                    <h3 id="ThemeFilters-img_url"><span style="color: rgb(87,87,87);">img_url</span></h3>
                    <p>Returns the URL of an image. Accepts an <a href="#ThemeFilters-imagesize">image size</a> as a parameter. The <code>img_url</code> filter can be used on the following objects:</p>
                    <ul>
                        <li>
                            <p><a href="https://vendhq.atlassian.net/wiki/display/PETProd/Theme+Objects#ThemeObjects-product" rel="nofollow">product</a></p>
                        </li>
                    </ul>
                    <p> </p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> {{ product | img_url: &#39;small&#39; }}</pre>
                        </div>
                    </div>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> https://s3.amazonaws.com/vend-images/product/ss/2/6/26c907f60c9fe73fb16effd3ffbeada94f767004.png </pre>
                        </div>
                    </div>
                    <p> </p>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <h4 id="ThemeFilters-imagesizeParameters:imagesizes"><span class="confluence-anchor-link" id="ThemeFilters-imagesize"></span>Parameters: image sizes</h4>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <div class="table-wrap">
                        <table class="confluenceTable">
                            <tbody>
                                <tr>
                                    <td class="confluenceTd"><pre>tiny</pre></td>
                                    <td class="confluenceTd">
                                        <p>Returns the image at a maximum size of 40 by 40 pixels.</p>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="confluenceTd"><pre>small</pre></td>
                                    <td class="confluenceTd">
                                        <p>Returns the image at a maximum size of 50 by 50 pixels.</p>
                                    </td>
                                </tr>
                                <tr>
                                    <td colspan="1" class="confluenceTd"><pre>medium</pre></td>
                                    <td colspan="1" class="confluenceTd">
                                        <p>Returns the image at a maximum size of 100 by 100 pixels.</p>
                                    </td>
                                </tr>
                                <tr>
                                    <td colspan="1" class="confluenceTd"><pre>large</pre></td>
                                    <td colspan="1" class="confluenceTd">
                                        <p>Returns the image at a maximum size of 150 by 150 pixels.</p>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="confluenceTd"><pre>thumb</pre></td>
                                    <td class="confluenceTd">
                                        <p>Returns the image at a maximum size of 160 by 160 pixels.</p>
                                    </td>
                                </tr>
                                <tr>
                                    <td colspan="1" class="confluenceTd"><pre>standard</pre></td>
                                    <td colspan="1" class="confluenceTd">Returns the image at a maximum size of 350 by 350 pixels.
                                        <p> </p>
                                    </td>
                                </tr>
                                <tr>
                                    <td class="confluenceTd"><pre>original</pre></td>
                                    <td class="confluenceTd">
                                        <p>Returns the image at a maximum size of 1920 by 1920 pixels.</p>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <p><span style="color: rgb(87,87,87);"><br/></span></p>
                    <p> </p>
                    <h3 id="ThemeFilters-within"><span style="color: rgb(87,87,87);">within</span></h3>
                    <p>Creates a collection-aware product URL by prepending /collections/collection-handle to a product URL, where collection-handle is the handle of the collection that is currently being viewed.</p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;a href=&quot;{{ product.url | within: collection }}&quot;&gt;{{ product.title }}&lt;/a&gt;</pre>
                        </div>
                    </div>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;a href=&quot;/collections/frontpage/products/alien-poster&quot;&gt;Alien Poster&lt;/a&gt;</pre>
                        </div>
                    </div>
                    <p> </p>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <h3 id="ThemeFilters-asset_url"><span style="color: rgb(87,87,87);">asset_url</span></h3>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <p>Returns the URL of a file in the &quot;assets&quot; folder of a theme.</p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;shop.css&#39; | asset_url }}</pre>
                        </div>
                    </div>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <p> </p>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <div class="code panel pdl" style="border-width: 1px;">
                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                        <div class="codeContent panelContent pdl">
                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">https://vend-ecom-prod-assets.s3.amazonaws.com/storefront-assets/4f810410-22ac-43c4-965a-5733bce67816/2c0d4fb8-8e01-11e5-b255-0a6afe88c81b/34f08c6c-8e01-11e5-b255-0a6afe88c81b.css</pre>
                        </div>
                    </div>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <p> <span style="color: rgb(87,87,87);line-height: 1.42857;"> </span></p>
                    <div>
                        <h3 id="ThemeFilters-link_to"><span style="color: rgb(87,87,87);">link_to</span></h3>
                        <p>Generates an HTML link.</p>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &#39;Vend&#39; | link_to: &#39;https://www.vendhq.com&#39; }}</pre>
                            </div>
                        </div>
                        <div class="code panel pdl" style="border-width: 1px;">
                            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                            <div class="codeContent panelContent pdl">
                                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;a href=&quot;https://www.vend.hqcom&quot;&gt;Vend&lt;/a&gt; </pre>
                            </div>
                        </div>
                        <p> </p>
                    </div>
                    <h2 id="ThemeFilters-AdditionalFilters"><span style="color: rgb(87,87,87);">Additional Filters</span></h2>
                    <p><span style="color: rgb(87,87,87);"> </span></p>
                    <div>
                        <h3 id="ThemeFilters-json"><span style="color: rgb(87,87,87);">json</span></h3>
                        <p>Converts a value into JSON format. <span style="color: rgb(87,87,87);"> </span></p>
                        <div>
                            <p> </p>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ [&quot;dog&quot;, &quot;cat&quot;]|json|raw }}
{{ product|json|raw }}</pre>
                                </div>
                            </div>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">[&quot;dog&quot;,&quot;cat&quot;]
{&quot;name&quot;:&quot;Product One&quot;}</pre>
                                </div>
                            </div>
                            <p> </p>
                        </div><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span>
                        </span>
                        <h3 id="ThemeFilters-default"><span style="color: rgb(87,87,87);">default</span></h3><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span>
                        </span>
                        <div>Returns the passed default value if the value is undefined or empty, otherwise the value of the variable</div>
                        <div>
                            <p> </p>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Dear {{ customer.name | default: &quot;customer&quot; }}</pre>
                                </div>
                            </div>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- If customer.name is nil --&gt;
Dear customer

&lt;!-- If customer.name is &quot;&quot; --&gt;
Dear customer

&lt;!-- If customer.name is &quot;   &quot; --&gt;
Dear</pre>
                                </div>
                            </div>
                            <p> </p>
                            <h3 id="ThemeFilters-date"><span style="color: rgb(87,87,87);">date</span></h3>
                            <p>Converts a timestamp into another date format. <span style="color: rgb(98,98,98);">The format specifier is the same as supported by </span><a class="external-link" href="http://www.php.net/date" rel="nofollow">date</a>. Timezone
                                can be specified via second parameter, by default UTC timezone is used. </p>
                            <div>
                                <p> </p>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;now&quot;|date:&quot;m/d/Y H:i:s&quot; }}
{{ &quot;now&quot;|date:&quot;m/d/Y H:i:s&quot;, &quot;Europe/Paris&quot; }}</pre>
                                    </div>
                                </div>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">01/05/2016 03:21:03
01/05/2016 04:21:55 </pre>
                                    </div>
                                </div>
                                <p> </p>
                            </div>
                            <h3 id="ThemeFilters-date_modify"><span style="color: rgb(87,87,87);">date_modify</span></h3>
                            <p>Modifies a date with a given modifier string<span style="color: rgb(87,87,87);"> </span></p>
                            <div>
                                <p> </p>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ post.published_at|date:&quot;m/d/Y&quot; }}
{{ post.published_at|date_modify:&quot;+1 day&quot;|date:&quot;m/d/Y&quot; }}</pre>
                                    </div>
                                </div>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">12/31/2015
01/01/2016</pre>
                                    </div>
                                </div>
                                <p> </p>
                            </div>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"> </span></span>
                                </span>
                                </span>
                            </p>
                            <div class="code panel pdl" style="border-width: 1px;">
                                <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                <div class="codeContent panelContent pdl">
                                    <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence"> </pre>
                                </div>
                            </div>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"> </span></span>
                                </span>
                                </span>
                            </p>
                            <p> </p>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"> </span></span>
                                </span>
                                </span>
                            </p>
                            <h3 id="ThemeFilters-number_format"><span style="color: rgb(87,87,87);">number_format</span></h3>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"> </span></span>
                                </span>
                                </span>
                            </p>
                            <p><span style="color: rgb(98,98,98);">Formats numbers in a same was as <span style="color: rgb(98,98,98);"><a class="external-link" href="http://php.net/number_format" rel="nofollow">number_format</a><span style="color: rgb(98,98,98);"> function.</span></span>
                                </span>
                            </p>
                            <p> </p>
                            <div>
                                <p> </p>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ 200.35|number_format }}
{{ 9800.333|number_format:&quot;2&quot;, &#39;.&#39;, &#39;,&#39; }}</pre>
                                    </div>
                                </div>
                                <div class="code panel pdl" style="border-width: 1px;">
                                    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                    <div class="codeContent panelContent pdl">
                                        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">9,800
9,800.33</pre>
                                    </div>
                                </div>
                                <p> </p>
                            </div>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"> </span></span>
                                </span>
                                </span>
                            </p>
                            <h2 id="ThemeFilters-ArrayFilters"><span style="color: rgb(87,87,87);">Array Filters</span></h2>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);">Also see article &quot;Theme Objects \ Array&quot; for dot notation in cases where it needs to be used inside a tag.</span></span>
                                </span>
                                </span>
                            </p>
                            <div>
                                <h3 id="ThemeFilters-"><span style="color: rgb(87,87,87);"><br/></span></h3>
                                <h3 id="ThemeFilters-batch"><span style="color: rgb(87,87,87);">batch</span></h3>
                                <p>The <code>batch</code> filter &quot;batches&quot; items by returning a list of lists with the given number of items. A second parameter can be provided and used to fill in missing items.</p>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{% for row in collection.products|batch:2 %}
  {% for product in row %}
      {{ product.name }}&lt;br /&gt; 
  {% endfor %}
  &lt;hr /&gt;
{% endfor %}</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Product 1
Product 2
---------------------&nbsp;
Product 3
Product 4
---------------------</pre>
                                        </div>
                                    </div>
                                    <p> </p>
                                </div>
                                <h3 id="ThemeFilters-first"><span style="color: rgb(87,87,87);">first</span></h3>
                                <p>Returns the first element of an array.<br/> </p>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.tags = &quot;sale&quot;, &quot;mens&quot;, &quot;womens&quot;, &quot;awesome&quot; --&gt;
{{ product.tags | first }}</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">sale</pre>
                                        </div>
                                    </div>
                                    <p> </p>
                                </div><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"> </span></span>
                                </span>
                                </span>
                                </span><span style="color: rgb(87,87,87);font-size: 16.0px;font-weight: bold;line-height: 1.5;">last</span>
                                <div><span style="color: rgb(87,87,87);"><span style="color: rgb(87,87,87);"> </span></span>
                                </div>
                                <div><span style="line-height: 1.42857;">Gets the last element passed in an array.</span></div>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">&lt;!-- product.tags = &quot;sale&quot;, &quot;mens&quot;, &quot;womens&quot;, &quot;awesome&quot; --&gt;
{{ product.tags | last }}</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">awesome</pre>
                                        </div>
                                    </div>
                                    <p> </p>
                                </div>
                                <h3 id="ThemeFilters-join"><span style="color: rgb(87,87,87);">join</span><span style="color: rgb(87,87,87);"> </span></h3>
                                <p>Joins the elements of an array with the character passed as the parameter. The result is a single string.<span style="color: rgb(87,87,87);"> </span></p>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ [1, 2, 3]|join }}
{{ product.tags | join: &#39;, &#39; }}
</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">123
tag1, tag2, tag3</pre>
                                        </div>
                                    </div>
                                    <p> </p>
                                </div>
                                <h3 id="ThemeFilters-keys"><span style="color: rgb(87,87,87);">keys</span></h3><br/>
                                <p><span style="color: rgb(87,87,87);line-height: 1.42857;"><span style="color: rgb(98,98,98);">Returns the keys of an array. It is useful when you want to iterate over the keys of an array</span> </span>
                                </p>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ &quot;a&quot;:1,&quot;b&quot;:2,&quot;c&quot;:3}|keys|join }}</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">123</pre>
                                        </div>
                                    </div>
                                    <p> </p>
                                </div>
                                <h3 id="ThemeFilters-length/size"><span style="color: rgb(87,87,87);">length / size</span></h3>
                                <p>Returns the size of a string or an array.<span style="color: rgb(87,87,87);"> </span></p>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ collection.products | size }}
{{ &#39;is this a 30 character string?&#39; | size }}</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">5
30</pre>
                                        </div>
                                    </div>
                                    <p> </p>
                                </div>
                                <h3 id="ThemeFilters-sort"><span style="color: rgb(87,87,87);">sort</span></h3><br/>
                                <p><span style="color: rgb(87,87,87);line-height: 1.42857;"><span style="color: rgb(98,98,98);">Sorts an array</span> .</span>
                                </p>
                                <div>
                                    <p> </p>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Input</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">{{ [&#39;a&#39;,&#39;c&#39;,&#39;A&#39;,&#39;b&#39;]|sort|join }}</pre>
                                        </div>
                                    </div>
                                    <div class="code panel pdl" style="border-width: 1px;">
                                        <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Output</b></div>
                                        <div class="codeContent panelContent pdl">
                                            <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: php; gutter: false; theme: Confluence" data-theme="Confluence">Aabc</pre>
                                        </div>
                                    </div>
                                    <p> </p>
                                </div>
                            </div>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"> </span></span>
                                </span>
                                </span>
                            </p>
                            <div><span style="color: rgb(87,87,87);"><span><span><br/></span></span>
                                </span>
                            </div>
                            <p><span style="color: rgb(87,87,87);"><span><span><span style="color: rgb(87,87,87);"><span><span> </span></span>
                                </span> </span>
                                </span>
                                </span>
                            </p>
                        </div>
                    </div>
                    <div>
                        <p> </p>
                    </div>
                </div>