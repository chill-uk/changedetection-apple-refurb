# Monitor Apple refurbished Macs with ChangeDetection.io

Track specific refurbished Mac configurations using [ChangeDetection.io](https://changedetection.io/), without a headless browser, custom scraper, additional Docker container or external API.

Filter by model, memory, storage, screen size, chip, nano-texture display and price. ChangeDetection.io handles polling, history and notifications.

## Why this guide exists

I wanted to monitor the Dutch Apple refurbished store for a particular MacBook configuration, rather than receive notifications every time an unrelated product appeared or disappeared.

The obvious approach was to watch Apple's filtered URL:

https://www.apple.com/nl/shop/refurbished/mac/32-gb

However, downloading the page with a normal HTTP client, such as wget or curl, still returned the full catalogue. The 32 GB filter was represented in the page metadata, but the visible product list was filtered by JavaScript in the browser.

On 26 December 2026, an investigation of the Dutch storefront revealed that all the information needed for filtering was already present in the HTML, in a JavaScript variable named **window.REFURB_GRID_BOOTSTRAP**.

The first solution was a standalone Python scraper. After investigating ChangeDetection.io's XPath support, it turned out that the same filtering could be performed directly inside an existing watch, using XPath's JSON parsing functions. No separate service was necessary.

During testing, the unfiltered page contained 48 product tiles and the 32 GB URL contained 49, but both had exactly two 32 GB matches. The browser displayed those same two matches when the memory filter was selected.

Those numbers are a historical snapshot, not an expectation for today's inventory.

## How it works

The storefront embeds a JSON object in an inline script:

~~~javascript
window.REFURB_GRID_BOOTSTRAP = {
  "selectedGridFilters": null,
  "tiles": [
    // Product tiles
  ]
};
~~~

On the 32 GB page, the selected filter was:

~~~json
"selectedGridFilters": [
  {"tsMemorySize": "32gb"}
]
~~~

Each entry in the tiles array contains a product's SKU, title, configuration, price and product URL. The XPath filter extracts the JSON from the script, removes the JavaScript assignment, parses it and selects only the matching products.

The watch therefore performs the following steps:

~~~text
Apple catalogue (ordinary HTTP GET)
            |
            v
Extract REFURB_GRID_BOOTSTRAP
            |
            v
Parse JSON and filter product tiles
            |
            v
Sort and format matching products
            |
            v
ChangeDetection.io comparison and notifications
~~~

## Requirements

- A ChangeDetection.io installation with support for XPath 3.1 JSON functions, particularly parse-json(), maps and array lookups.
- Access to the Apple refurbished storefront from the ChangeDetection.io instance.
- No browser runner or additional Python dependencies are required for the watch itself.

The expressions were tested against downloaded Apple HTML using elementpath's XPath 3 implementation. The exact ChangeDetection.io release used for the initial working watch was not recorded. Older releases may not support all functions used here.

## Quick start

1. Open ChangeDetection.io and add a new watch for:

   https://www.apple.com/nl/shop/refurbished/mac

2. Select the basic HTTP/Requests fetch method. Leave browser automation disabled.
3. Use the standard text/JSON change detection processor.
4. Edit the watch and open **Filters & Triggers**.
5. Paste the following into the **CSS/JSONPath/JQ/XPath Filters** field. Paste it as **one line**, including the xpath: prefix.
6. Activate the preview, verify the results, save the watch and recheck.

### Example 1: Exactly 32 GB of RAM

This is a simple starting point for verifying that the filter works:

~~~xpath
xpath:let $s := (//script[contains(., 'window.REFURB_GRID_BOOTSTRAP =')])[1] return if (empty($s)) then 'Catalogue unavailable' else (let $d := parse-json(replace(replace(string($s), '^\s*window\.REFURB_GRID_BOOTSTRAP\s*=\s*', ''), ';\s*$', '')) return let $rows := (for $t in $d?tiles?*[?filters?dimensions?tsMemorySize = '32gb'] return concat($t?partNumber, ' | ', $t?title, ' | EUR ', $t?price?currentPrice?raw_amount)) return if (empty($rows)) then 'No matching Macs' else sort($rows))
~~~

In the initial Dutch inventory snapshot, the output contained these two iMac configurations:

~~~text
G1K14N/A | 24-inch iMac M4, Silver | EUR 2179.00
G1K7AN/A | 24-inch iMac M4, Purple, nano-texture | EUR 2359.00
~~~

The example above abbreviates Apple's actual Dutch product titles for readability. Your inventory will differ.

### Example 2: A specific MacBook Pro configuration

This example monitors for a 14-inch MacBook Pro with:

- M5 or M6 chip family, including Pro and Max variants
- At least 32 GB of RAM
- At least 1 TB of storage
- Nano-texture display
- A maximum price of €2,500

The output also includes RAM, storage and a direct product link.

~~~xpath
xpath:let $s := (//script[contains(., 'window.REFURB_GRID_BOOTSTRAP =')])[1] return if (empty($s)) then 'Catalogue unavailable' else (let $d := parse-json(replace(replace(string($s), '^\s*window\.REFURB_GRID_BOOTSTRAP\s*=\s*', ''), ';\s*$', '')) return let $rows := (for $t in $d?tiles?*[?filters?dimensions?refurbClearModel = 'macbookpro'][?filters?dimensions?dimensionScreensize = '14inch'][?filters?dimensions?tsMemorySize = ('32gb','36gb','48gb','64gb','96gb','128gb','192gb','768gb','1_5tb')][?filters?dimensions?dimensionCapacity = ('1tb','1point5tb','2tb','3tb','4tb','8tb')][matches(normalize-unicode(?title,'NFKC'), 'M[56](-| )', 'i')][contains(lower-case(?title),'nanotextuur')][number(?price?currentPrice?raw_amount) <= 2500] return concat($t?partNumber, ' | ', $t?title, ' | ', $t?filters?dimensions?tsMemorySize, ' / ', $t?filters?dimensions?dimensionCapacity, ' | EUR ', $t?price?currentPrice?raw_amount, ' | https://www.apple.com', substring-before(concat($t?productDetailsUrl, '?'), '?'))) return if (empty($rows)) then 'No matching Macs' else sort($rows))
~~~

Adjust the predicates to match your own requirements. When no products meet every condition, the output is **No matching Macs**.

## Customising filters

Add or remove predicates directly after the $d?tiles?* lookup in the examples. Adjacent predicates act as AND conditions; a sequence of values within a predicate acts as an OR condition.

| Requirement | XPath predicate |
| --- | --- |
| MacBook Pro | `[?filters?dimensions?refurbClearModel = 'macbookpro']` |
| MacBook Air | `[?filters?dimensions?refurbClearModel = 'macbookair']` |
| Either laptop model | `[?filters?dimensions?refurbClearModel = ('macbookpro','macbookair')]` |
| Mac mini | `[?filters?dimensions?refurbClearModel = 'macmini']` |
| 14-inch screen | `[?filters?dimensions?dimensionScreensize = '14inch']` |
| Exactly 32 GB RAM | `[?filters?dimensions?tsMemorySize = '32gb']` |
| 32 or 48 GB RAM | `[?filters?dimensions?tsMemorySize = ('32gb','48gb')]` |
| Exactly 1 TB storage | `[?filters?dimensions?dimensionCapacity = '1tb']` |
| 2025 or newer | `[number(?filters?dimensions?dimensionRelYear) >= 2025]` |
| M5 family | `[matches(normalize-unicode(?title,'NFKC'), 'M5(-| )', 'i')]` |
| Nano-texture (Dutch) | `[contains(lower-case(?title),'nanotextuur')]` |
| Exclude nano-texture (Dutch) | `[not(contains(lower-case(?title),'nanotextuur'))]` |
| At most €2,500 | `[number(?price?currentPrice?raw_amount) <= 2500]` |

**Exact versus minimum capacity:** Apple's RAM and storage facets are strings. To select a minimum, the example lists all qualifying facet values known at the time of writing, including values not currently in stock. Update those lists if Apple adds new capacity options. An exact 32 GB filter does not include 36 GB or 48 GB machines.

**Chip and display:** Apple did not expose dedicated chip or nano-texture facet fields in the inspected Mac catalogue. These two attributes are inferred from the product title.

## Recommended notification settings

- Enable notifications for **Added lines** and **Replaced/changed lines**.
- Disable **Removed lines** if you are primarily interested in new stock and price changes.
- Leave **Only trigger when unique lines appear** disabled if you want to hear about products that return to stock.
- Choose a reasonable polling interval, for example 15 minutes, and avoid excessive polling.

The output uses a stable sort and product SKU to minimise changes caused by inventory ordering. The second example strips the variable query string from product URLs, keeping a stable link.

A last available product disappearing may still produce a notification because the output changes to **No matching Macs**. Similarly, a temporary storefront error may change the output to **Catalogue unavailable**. If desired, use ChangeDetection.io's trigger-text options to limit notifications to matching product lines.

## Troubleshooting

### FOJS0001: JSON syntax error when saving

During the initial setup, ChangeDetection.io showed the expected filtered products in its preview, but rejected the filter when saving with this error:

~~~text
[err:FOJS0001] JSON syntax error
~~~

The likely cause was validation against a document that did not contain Apple's embedded script. Calling parse-json() on an empty string raises this error.

The examples in this guide include a guard that checks whether the script exists before parsing it:

~~~xpath
let $s := (//script[contains(., 'window.REFURB_GRID_BOOTSTRAP =')])[1]
return if (empty($s)) then 'Catalogue unavailable' else (...)
~~~

This fragment is illustrative; use one of the complete one-line expressions above in the watch. The guard was tested with both an empty test document and Apple's actual catalogue, and it resolved the initial save issue.

### Catalogue unavailable

The expected script was not found. The storefront may have changed, a request may have returned an unexpected page or the wrong URL may be configured. Check the raw content or download the page to inspect it:

~~~bash
curl -fsSL 'https://www.apple.com/nl/shop/refurbished/mac' -o catalogue.html
grep -o 'window.REFURB_GRID_BOOTSTRAP' catalogue.html
~~~

A missing or invalid catalogue is different from a valid catalogue with no matching stock. Malformed JSON can still raise a parsing error rather than showing either status.

### No matching Macs

The script was found and parsed, but no products matched all your predicates. Try the 32 GB example or remove restrictive conditions to verify your settings.

### XPath function not recognised

Check that your ChangeDetection.io version supports XPath 3.1 JSON parsing and maps. Basic XPath 1.0 or 2.0 alone is not sufficient. Make sure you are using the xpath: prefix rather than xpath1:.

### Monitoring a different country

Use the equivalent Apple refurbished Mac catalogue for your country, for example https://www.apple.com/uk/shop/refurbished/mac.

The underlying schema may be shared, but this guide has only been verified with the Dutch storefront. Check that the script and fields are present, adapt the currency label and price threshold, and change the nano-texture title match to suit the local language (for example, 'nano-texture' for English product titles).

## Reference: catalogue fields

| Attribute | JSON path |
| --- | --- |
| SKU | `partNumber` |
| Product title | `title` |
| Model | `filters.dimensions.refurbClearModel` |
| RAM | `filters.dimensions.tsMemorySize` |
| Storage | `filters.dimensions.dimensionCapacity` |
| Screen size | `filters.dimensions.dimensionScreensize` |
| Year | `filters.dimensions.dimensionRelYear` |
| Colour | `filters.dimensions.dimensionColor` |
| Current price | `price.currentPrice.raw_amount` |
| Currency | `price.priceCurrency` |
| Product link | `productDetailsUrl` |

The dictionaries.dimensions object provides a mapping of the facet keys to their display names and sort order. Apple's products array contains dimension information, but the tiles array is preferable because it includes individual SKUs, prices and links.

## Further reading

- [ChangeDetection.io](https://changedetection.io/)
- [ChangeDetection.io source repository](https://github.com/dgtlmoon/changedetection.io)
- [ChangeDetection.io XPath examples](https://changedetection.io/tutorial/change-detection-if-html-element-exists-or-not)
- [Apple Certified Refurbished (Netherlands)](https://www.apple.com/nl/shop/refurbished/mac)

This is an unofficial guide and is not affiliated with Apple or ChangeDetection.io. It uses data embedded in a public storefront page rather than a documented Apple API. Apple may change the catalogue structure at any time. Stock and prices are subject to change; verify them on the Apple website before ordering.
