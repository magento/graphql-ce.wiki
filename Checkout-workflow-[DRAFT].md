1) Create empty cart
Request:
```
mutation {
  createEmptyCart
}
```

Response:
```
{
  "data": {
    "createEmptyCart": "vpLKDPvz0F2P2J3ksx97ZcSHUA95a8PX"
  }
}
```

2) Add Product to Cart
```
mutation {
  addSimpleProductsToCart(
    input: {
      cart_id: "vpLKDPvz0F2P2J3ksx97ZcSHUA95a8PX", 
      cartItems: [
        {
          data: {
            sku: "Simple-1", 
            qty: 2
          }          
        }
      ]
    }
  ) {
    
    cart {
      items {
        id
        qty        
        product {
          sku          
        }
      }
    }    
  }
}
```

Response:
```
{
  "data": {
    "addSimpleProductsToCart": {
      "cart": {
        "items": [
          {
            "id": "1",
            "qty": 2,
            "product": {
              "sku": "Simple-1"
            }
          }
        ]
      }
    }
  }
}
```

3) Set Shipping Address
Request:
```
mutation {
  setShippingAddressesOnCart(
    input: {
      cart_id: "vpLKDPvz0F2P2J3ksx97ZcSHUA95a8PX"
      shipping_addresses: [
        {
          address: {
            firstname: "test firstname"
            lastname: "test lastname"
            company: "test company"
            street: ["test street 1", "test street 2"]
            city: "test city"
            region: "test region"
            postcode: "887766"
            country_code: "US"
            telephone: "88776655"
            save_in_address_book: false
          }
        }
      ]
    }
  ) {
    cart {
      addresses {       
        postcode
        address_type
        selected_shipping_method {
          code
          label
        } 
        available_shipping_methods {
          code
          label
        }
      }      
    }
  }
}
```

Response:
```
{
  "data": {
    "setShippingAddressesOnCart": {
      "cart": {
        "addresses": [
          {
            "postcode": "887766",
            "address_type": "SHIPPING",
            "selected_shipping_method": {
              "code": null,
              "label": null
            },
            "available_shipping_methods": [
             {
               "code": 'free',
               "label": 'Free Shipping'
             }
            ]            
          },
          {
            "postcode": null,
            "address_type": "BILLING",
            "selected_shipping_method": {
              "code": null,
              "label": null
            },
            "available_shipping_methods": null            
          }
        ]
      }
    }
  }
}
```

4) Set Billing Address
Request:
```
mutation {
  setBillingAddressOnCart (
    input: {
      cart_id: "vpLKDPvz0F2P2J3ksx97ZcSHUA95a8PX"
      address: {
            firstname: "test firstname"
            lastname: "test lastname"
            company: "test company"
            street: ["test street 1", "test street 2"]
            city: "test city"
            region: "test region"
            postcode: "887766"
            country_code: "US"
            telephone: "88776655"
            save_in_address_book: false
      }
    }
  ) {
    cart {
      addresses {       
        postcode
        address_type
        selected_shipping_method {
          code
          label
        } 
        available_shipping_methods {
          code
          label
        }
      }      
    }
  }
}
```

Response:
```
{
  "data": {
    "setShippingAddressesOnCart": {
      "cart": {
        "addresses": [
          {
            "postcode": "887766",
            "address_type": "SHIPPING",
            "selected_shipping_method": {
              "code": null,
              "label": null
            },
            "available_shipping_methods": [
             {
               "code": 'free',
               "label": 'Free Shipping'
             }
            ]            
          },
          {
            "postcode": 887766,
            "address_type": "BILLING",
            "selected_shipping_method": {
              "code": null,
              "label": null
            },
            "available_shipping_methods": null
          }
        ]
      }
    }
  }
}
```