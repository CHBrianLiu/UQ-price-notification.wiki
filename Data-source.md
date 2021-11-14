# UQ data source

## Product Code

The product code can be found from the URL. For instance, the product URL `https://www.uniqlo.com/tw/zh_TW/product-detail.html?productCode=u0000000009412` has the product code `u0000000009412`.

## Product metadata

The API `https://www.uniqlo.com/tw/data/products/spu/zh_TW/<PRODUCT_CODE>.json` can be used to query the product meta data. The useful information includes,

1. Product name
2. Original price

## Discount

Use the API `https://d.uniqlo.com/tw/p/product/i/product/spu/pc/query/<PRODUCT_CODE>/zh_TW` to find the discount price of the products.


## Product images

The images' URLs can be retrieved by the API: `https://www.uniqlo.com/tw/data/products/zh_TW/<PRODUCT_CODE>.json`.
