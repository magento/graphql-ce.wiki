Magento GraphQL Roadmap items are typically planned by milestone. You can filter our [Task Board](https://app.zenhub.com/workspaces/graphql-ce-5ac50492bdeaaf56b9c80e00/boards?milestones=Release%3A%202.3.1%232019-02-01&filterLogic=any&repos=128075669) by milestone to see a more clear picture of short-term work.

For a visual view of how the tasks are organized by area, see our ["Mind Map"](https://www.mindmeister.com/1094880388?t=a5LVAQ71Vq)

For details on the items below, please search the [issues list](https://github.com/magento/graphql-ce/issues) 
 in GitHub (keep in mind they may be closed) or on [DevDocs](https://devdocs.magento.com/guides/v2.3/graphql/index.html).

# 2.3.0
- [x] Coverage
   - [x] Products
      - [x] All product types
      - [x] Search
      - [x] Filtering
      - [x] Sorting
      - [x] Pagination
      - [x] Scopes
      - [x] EAV
      - [x] Extension attributes
      - [x] Pricing
      - [x] Schema documentation
   - [x] Category
   - [x] Customer
      - [x] Customer data
      - [x] Authentication based on session token
   - [x] CMS
      - [x] Pages
      - [x] Blocks
   - [x] Store Config
- [x] Framework
   - [x] Queries
   - [x] Mutations
   - [x] Resolvers
   - [x] URL Resolution
# 2.3.1 
- [ ] Coverage
   - [ ] Checkout
      
   - [ ] Products 
      - [x] Absolute image paths for products and extended image info
      - [x] URL rewrites for products
      - [x] Fields that support WYSIWYG are rendered by default​
   - [ ] Customer
      - [x] Create customer account
   - [x] CMS
      - [x] Return rendered content for product, category fields
   - [ ] My Account
      - [x] Change account information
      - [x] Change Newsletter subscription
      - [x] Manage address book
      - [x] Downloadable products
      - [x] My Orders
      - [x] Change password
      - [x] Wishlist
   - [x] Store Config
      - [x] Extend store config coverage
- [ ] Framework
   - [x] Authentication
   - [x] Generate/revoke customer token
   - [x] Query complexity limiting 
   - [ ] Object input types as variables in Query
# 2.3.2 (~Q3 2019)
- [ ] Coverage
   - [ ] Basic Checkout end-to-end flow
      - [x] Set Billing Address on Cart
      - [x] Manage Shipping Methods on Cart
      - [x] Manage Payment Methods on Cart
      - [x] Place order
      - [x] Create empty Cart
      - [x] Fetch guest/registered shopper Cart
      - [x] Add simple product to Cart
      - [x] Add/Remove Coupons to/from Cart
      - [x] Set Shipping Address on Cart
## Performance Track
### [GraphQL Caching](https://github.com/magento/graphql-ce/issues/5)
Implement caching in GraphQL with the goal of increasing overall round-trip request-response performance, and considering both server-side and client-side (mainly for 3rd party tools) aspects. 
  
# 2.3.3 (~Q4 2019)
- [ ] Framework 
   - [x] URL Resolution
      - [x] Return SEO-friendly URLs
- [ ] Coverage
   - [x] MyAccount
        - [x] Address management 
        - [x] Customer order list
        - [x] Downloadable products
        - [x] Billing agreements
   - [x] Product
        - [x] MSI support
             -[x] Only X left in stock
             -[x] Stock status
        - [x] Custom product options
   - [x] Checkout
      - [x] Expanded support for payment methods
           - [x] Authorize.net (Accept.js)
           - [x] PayPal 
           - [x] Gift Cards
           - [x] Store Credit
      - [ ] Expanded support for shipping methods
           - [x] USPS
           - [x] UPS 
           - [x] DHL
           - [x] Free Shipping
           - [x] Table Rates
      - [ ] Expanded support for product types
           - [x] Simple Product
           - [x] Configurable Product
           - [x] Virtual Product
           - [x] Gift Card

# 2.3.4 (~Q1 2020)
- [ ] Coverage
   - [ ] MyAccount
        - [ ] Order details by order number
        - [ ] Invoice details by order number
        - [ ] Shipping details by order number
        - [ ] Refund details by order number
        - [ ] My rating & reviews
        - [ ] Compare lists
   - [ ] Product
        - [ ] Root category ID
        - [ ] Product Discount data ($ off & % off)
        - [ ] Swatch color code/image data
        - [ ] Product pricing redesign
        - [ ] Category filtering
   - [ ] Cart
      - [ ] Cart discounts (item level & cart level)
      - [ ] Expanded support for product types
           - [ ] Bundled Product
           - [ ] Grouped Product
           - [ ] Downloadable Product
# Long term


### [Persistence Layer](https://github.com/magento/graphql-ce/issues/68)
Persistence layer provides flexible and performant data retrieval and a persistence-agnostic way to declare and store entities. 

## Coverage Track
### [Checkout Coverage](https://github.com/magento/graphql-ce/issues/1)
Provides an ability for a developer to create a checkout experience that is completely GraphQL-based. This includes cart manipulations and retrieval, as well as working with payment and shipping methods. 
### [My Account](https://github.com/magento/graphql-ce/issues/35)
GraphQL needs to provide sufficient information for a developer to build out the storefront My Account experience for a shopper. This includes being able to fetch, for the logged in customer, My Orders, wishlists, stored payment methods, gift cards, rewards balance, gift registries, product reviews, etc. 
### [Catalog product coverage](https://github.com/magento/graphql-ce/issues/29)
This work is intended to improve the coverage of the products query for GraphQL and will be a mixture of bugs and new enhancements. More details in the link above. 
### [Catalog category coverage](https://github.com/magento/graphql-ce/issues/22)
This work is intended to improve the capabilities of the Category query by adding things like filtering, more efficient ways to fetch category parents/children, and exposing category-product relationships. 

## Framework Track
### [Extensibility](https://github.com/magento/graphql-ce/issues/36)
Making it easy and convenient to extend the GraphQL framework and customize it for the needs of extension developers and solution integrators (SIs).
### [Framework Improvements](https://github.com/magento/graphql-ce/issues/30)
There are several improvements we can make to the framework, including partial automation of docs and extensibility of tests