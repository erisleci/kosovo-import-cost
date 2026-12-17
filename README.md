# Kosovo import cost

[![CI](https://github.com/erisleci/kosovo-import-cost/actions/workflows/ci.yml/badge.svg)](https://github.com/erisleci/kosovo-import-cost/actions/workflows/ci.yml)

This Chrome extension adds a "Kosovo cost" button to Amazon.com product pages, search results, and the shopping cart. Click it to calculate the total cost in EUR, including Paketos air shipping from the US, Kosovo customs duty, and VAT.

The extension reads the price and product details from Amazon, then calls two OpenRouter models to find the Kosovo tariff code and estimate the shipped package weight. Both calls together cost about $0.0003 per product.

![The Kosovo cost calculator open on an Amazon.com product page for a MacBook Pro, showing tariff line 8471 30 0000, a 7.5 lb package weight, €76.30 Paketos shipping, customs duty, VAT, the ECB exchange rate, and the cost breakdown](docs/screenshot.png)

## Tariff classification

The extension bundles a trimmed copy of Kosovo's 10,610-line customs tariff from `dogana.rks-gov.net/CustomsFee`. To pick a tariff code, it calls [jev](https://openrouter.ai/docs/guides/community/jev-tutorial), model `typesafe/jev-1.13`, through OpenRouter. jev answers multiple-choice questions and returns a probability for each option.

1. jev picks from 26 common product categories, or `"other"`, using the product title and Amazon breadcrumbs. If one category reaches 50% confidence, the extension uses its default tariff code.
2. If confidence is below 50% and the answer is not `"other"`, the extension takes up to three categories that scored at least 10%. It collects the tariff lines under their six-digit subheadings, and jev picks the exact line in a second call if more than one matches.

The extension saves the result in `chrome.storage.local` by ASIN, or by product title if there is no ASIN, so it only classifies each product once. Any manual change overwrites the saved code. When you have no OpenRouter key, or when jev fails or returns `"other"`, the extension matches keywords against the same 26 categories. If nothing matches, it opens tariff search.

## Package weight estimation

Paketos charges by shipped package weight, but Amazon listings often show only the item weight or leave out weight. When Amazon lists a package weight at least as heavy as the item weight, the extension uses it.

Otherwise, the extension asks `openai/gpt-4.1-mini` through OpenRouter to estimate the shipped package weight, including the retail box, accessories, and Amazon's shipping box. It sends the product title, breadcrumbs, listed weights, dimensions, and box contents when the page includes them. The extension saves estimates and manual edits in `chrome.storage.local`, so it only estimates each product once. Without an OpenRouter key, it uses Amazon's listed weight if one is on the page.

Automatic weight estimates are optional. Turn them off in the options page to use Amazon's listed weight by default. You can still click "Estimate" in the calculator for any single product.

## Cost per product

Classifying a product and estimating its weight costs about $0.0003, which comes to about 3,000 products per dollar. Because the extension saves both results, reopening the same product costs nothing.

| Call                                          | Model          | Tokens per call                   | Cost per call |
| --------------------------------------------- | -------------- | --------------------------------- | ------------- |
| Tariff line first pass                        | jev            | 930 to 1,010 input                | $0.00004      |
| Tariff line second pass, below 50% confidence | jev            | 1,410 to 1,530 input              | $0.00006      |
| Package weight                                | `gpt-4.1-mini` | 430 to 500 input, 30 to 60 output | $0.00026      |

These numbers come from OpenRouter's activity log. Thirty-five calls between 22 and 27 November 2026 cost $0.004 total. jev costs $0.042 per million input tokens, with free output tokens. `gpt-4.1-mini` costs $0.40 per million input tokens and $1.60 per million output tokens.

## Import cost calculation

The calculator uses `decimal.js` with half-up rounding to two decimal places:

- Customs value is the listed price in EUR before any discount, plus Paketos shipping and insurance. Discounts lower what you pay for the product, not the customs value.
- Customs duty is the tariff line's duty percentage of the customs value.
- VAT is the tariff line's VAT percentage of the customs value plus duty.
- Delivery outside Prishtina adds €2.40 after tax.
- Entering a selling price in EUR shows your profit or loss against the total cost.

Paketos rounds package weight up to the next whole pound, from 1 lb to 30 lb, and adds insurance. Above 30 lb, the calculator leaves shipping blank and tells you to ask Paketos for a quote. The extension fetches the USD/EUR exchange rate from the European Central Bank daily XML feed and caches it in `chrome.storage.local` for six hours.

## Stack

This Manifest V3 extension uses TypeScript, esbuild, and Vitest, with no UI framework. The extension renders the calculator inside an open Shadow DOM so Amazon's styles do not affect its layout. It only asks for the `storage` permission and host access to `www.amazon.com`, `openrouter.ai`, and `www.ecb.europa.eu`. Your OpenRouter API key stays in `chrome.storage.local`.

## Installing locally

```sh
npm install
npm run build
```

Open `chrome://extensions`, turn on Developer mode, click "Load unpacked", and select the `dist` folder. Click the extension icon in the toolbar to open the options page. There you can add your OpenRouter API key, enable delivery outside Prishtina by default, turn off automatic weight estimates, or clear saved products.

## Development

- `npm run watch` rebuilds `dist` on file changes and reloads the extension while an Amazon.com tab is open.
- `npm test` runs the tests.
- `npm run typecheck` runs the TypeScript type checker.
- `npm run check` checks formatting with Prettier.
- `npm run tariff` updates `public/tariff.json` from Kosovo Customs.
