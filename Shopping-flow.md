## The Shopping flow API design.

### For the APIs we should have resources by following.
1. Products
2. Baskets
3. Payments
4. Orders
5. Users
6. Merchants

### APIs
| Method | Url                | Description                            | Go to reference               | 
|--------|--------------------|----------------------------------------|-------------------------------|
| POST   | /api/auth/signin   | Log in                                 | [Click](#login)               |
| GET    | /api/products      | List all products                      | [Click](#all-products)        |
| GET    | /api/products/{id} | Display product detail                 | [Click](#product-detail)      |
| POST   | /api/secure/baskets       | Add a product into the basket          | [Click](#add-to-basket)       |
| GET    | /api/secure/baskets       | List all products in the user's basket | [Click](#all-products-basket) |
| GET    | /api/secure/payments      | List all payment methods               | [Click](#all-payments)        |
| POST   | /api/secure/orders        | Create a new order                     | [Click](#new-order)           |
| GET    | /api/secure/orders/{id}   | Display order detail                   | [Click](#order-detail)        | 



### Shopping flow Steps
1. User login
   
    First of all we have to login to identify the user. then we can know who is using the system.

### <a name="login">POST /api/auth/signin</a>

Body

```json
{
   "username": "test",
   "password": "test"
}
```

Response

```json
{
   "expiredDate": "2022-03-01 22:33",
   "token": "ABC"
}
```

2. Search product by name

   The user can list all products to pick the item.

### <a name="all-products">GET /api/products?name=test</a>
   
Response
```json
{
   "page": 1,
   "pageSize": 50,
   "totalPages": 2,
   "totalItems": 100,
   "result": [
      {
         "id": 1,
         "name": "Adidas",
         "imageUrl": "https://picsum.photos/id/237/200/300",
         "price": 39900,
         "netPrice": 28900,
         "rating": 4.5,
         "totalReviewer": 10,
         "merchant": {
            "address": {
              "province": "ระยอง"
            }
        }
      }
   ]
}
```


3. Choose a product

   When the user choose a product they can see more detail.

4. Show product detail

   In the product detail page we provide the endpoint to display the product detail by id

### <a name="product-detail">GET /api/products/{id}</a>

Response
```json
{
    "promotionEndDate": null,
    "price": 229.8554947476503,
    "imageUrl": "https://images.com/product-1-main.png",
    "imageThumbnailUrls": [],
    "name": "Product 1",
    "rating": 58.96629,
    "netPrice": 183.88439579812024,
    "id": 1,
    "totalReviewer": 559078801,
    "category": {
        "name": "Category 1",
        "id": 1
    },
    "brand": {
        "name": "Brand 1",
        "id": 1
    }
}
```
   
   
5. Add product to basket

   When the user add a product to basket we have to provide the endpoint to add them into the session
   
### <a name="add-to-basket">POST /api/secure/baskets</a>

Body

```json  
{
   "productId": 1,
   "quantity": 1
}
```

6. Show data in basket
   And then the user can list all products that contains in thier basket
   
### <a name="all-products-basket">GET /api/secure/baskets</a>

Response

```json
{
    "totalItems": 3,
    "totalAmount": 1685.4676290382217,
    "totalNetAmount": 1348.3741032305775,
    "basketItems": [
        {
            "productId": 1,
            "name": "Product 1",
            "imageUrl": "https://images.com/product-1-main.png",
            "price": 561.8225430127405,
            "netPrice": 449.45803441019245,
            "quantity": 3,
            "additionalInfos": [],
            "brand": {
                "id": 1,
                "name": "Brand 1"
            }
        }
    ]
}
```

7. Checkout
   This part the user just continue to next step to add their address for shipping and payment method


8. Shipping
    For the technical part we can get the user address by user id in the token. so we don't need to provide the endpoint for them


9. Payment
    This part we provide the list of payment methods for the user. if it is credit card we have to validate the card info as well. in this case we have 3 methods (credit card, cash on delivery and direct debit)


 ### <a name="all-payments">GET /api/secure/payments</a>

Response

 ```json
 [
    {
       "slug": "credit-card",
       "name": "Credit card",
       "isEnabled": true
    },
    {
       "slug": "cash-on-delivery",
       "name": "Cash on delivery",
       "isEnabled": true
    },
    {
       "slug": "direct-debit",
       "name": "Direct debit",
       "isEnabled": true
    }
 ]
 ```

10. Confirm to order
    When everything is ready. we will create a new order for them


 ### <a name="new-order">POST /api/secure/orders</a>

Body

```json
 {
    "paymentMethod": "credit-card",
    "note": "test",
    "creditCard": {
       "cardNumber": "12345678",
       "cardName": "test",
       "expiredMonth": "02",
       "expiredYear": "25",
       "cardCcv": "123"
    }
 }
```


11. Summary
    And then the user can see the order detail that they created from the previous step.
    
### <a name="order-detail">GET /api/secure/orders/{id}</a>

Response

```json
 {
    "id": 1,
    "invoiceNumber": "8754f38a-6d45-4fca-95f8-573b07dc96ce",
    "totalAmount": 399,
    "orderDateTime": "2018-02-25 23:33",
    "paymentExpiredDate": "2018-02-28 23:33",
    "note": "test",
    "result": [
        {
            "id": 6,
            "name": "Product 1",
            "amount": 399,
            "quantity": 1
        }
    ]
 }
```


