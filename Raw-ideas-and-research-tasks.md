# Here we will write all raw ideas and areas for research

## E-commerce architecture sources

* [Medusa](https://github.com/medusajs/medusa) - open source project to build e-commerce apps
* [Vendure](https://github.com/vendure-ecommerce/vendure)
* [Saleor](https://github.com/saleor/saleor) - open source project written in Python
* [Saleor React](https://github.com/saleor/storefront) - storefront written in React


## Research

* How exactly product variants are handled in other e-commerce platforms?
* When user select a color for a product, is the size changing? What if is missing? And vice versa - for example
the user select other size, does the color changes?

## AI Search

### Google

Since I have 1000 USD credits in Google Cloud Platform for GenAI activities, we can improve the search functionality of the products.
Here is what Gemini said about that:

> AI Search: Moving Beyond the Keyword
> Traditional search on e-commerce sites relies heavily on exact keyword matching. If a customer types "red running shoes size 10," they'll likely get good results. But what if they type "what are the best shoes for running a marathon" or "I need something comfortable for long walks on the beach"? This is where AI Search shines.

> AI Search, also known as semantic search, uses natural language understanding to grasp the intent and context behind a customer's query. Instead of just matching words, it understands the meaning and can surface conceptually related products.

> How to Apply AI Search to Your E-commerce Platform:

> Enhanced Product Discovery: Customers can describe what they're looking for in their own words, leading to more relevant product discoveries and higher conversion rates. For example, a search for "durable and waterproof jacket for hiking in the mountains" would understand the need for specific features and recommend appropriate apparel, even if the exact phrase isn't in the product description.

> Image-Based Search: With AI Search, you can enable customers to upload a photo of a product they like, and your platform can find visually similar items in your inventory.

> Personalized Recommendations: By analyzing a customer's search queries and Browse history, AI Search can provide more personalized and relevant product recommendations on the homepage, product pages, and in marketing emails.

> Getting Started with AI Search (using your GCP credits):

> Within the GenAI App Builder, you can create a new "Search" app. You'll point it to your product catalog (which can be in Google Cloud Storage, BigQuery, or on your website). GenAI App Builder will then index your products and create a powerful, AI-driven search engine that you can integrate into your e-commerce platform.

### Redis

Interesting video about AI Search with Redis and Azure - https://www.youtube.com/watch?v=zfpfyoKkTtU&t=1714s

## Personalized suggestions

We have to implement functionality to track the user behavior and to make suggestions based on his behavior. 