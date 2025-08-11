# Storefront/Catalog loading

First decision is how exactly we can load the catalog data, paginated it and filter it. After that we have to decide how and where to cache that data. 

We have to determine - what data we have to load. Regarding current database schema, we have to load products paginated - 6 to 10. We have to load the product variants , related to these 6 to 10 products. 

Additionally, we have to load filter options - categories, prices, colors, sizes. 

# Specific product data