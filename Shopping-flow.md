## The Shopping flow system design.

### So for the RESTful API we should have resources by following.
1. Products
2. Baskets
3. Payments
4. Orders
5. Users

### APIs
| Method | Url                | Description                            | Go to reference               | 
|--------|--------------------|----------------------------------------|-------------------------------|
| POST   | /api/auth/signin   | Log in                                 | [Click](#login)               |
| GET    | /api/products      | List all products                      | [Click](#all-products)        |
| GET    | /api/products/{id} | Display product detail                 | [Click](#product-detail)      |
| POST   | /api/baskets       | Add a product into the basket          | [Click](#add-to-basket)       |
| GET    | /api/baskets       | List all products in the user's basket | [Click](#all-products-basket) |
| GET    | /api/payments      | List all payment methods               | [Click](#all-payments)        |
| POST   | /api/orders        | Create a new order                     | [Click](#new-order)           |
| GET    | /api/orders/{id}   | Display order detail                   | [Click](#order-detail)        | 



### For the work flow we have to follow the step like below.
0. User login
   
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
   "expired": "2022-03-01 22:33",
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
   "totalPages": 350,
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
   "id": 1,
   "name": "Adidas",
   "imageUrl": "https://picsum.photos/id/237/200/300",
   "imageThumbnailUrls": [
      "https://picsum.photos/id/237/200/300",
      "https://picsum.photos/id/237/200/300",
      "https://picsum.photos/id/237/200/300",
      "https://picsum.photos/id/237/200/300",
      "https://picsum.photos/id/237/200/300"
   ],
   "price": 39900,
   "netPrice": 28900,
   "rating": 4.5,
   "totalReviewer": 10,
   "promotionEndDate": "2018-02-25",
   "brand": {
      "id": 1,
      "name": "Poca Shoes"
   },
   "category": {
      "id": 1,
      "name": "สุภาพบุรุษ"
   }
}
```
   
   
5. Add product to basket

   When the user add a product to basket we have to provide the endpoint to add them into the session
   
### <a name="add-to-basket">POST /api/baskets</a>

```json  
{
   "productId": 1,
   "quantity": 1
}
```

7. Show data in basket
   And then the user can list all products that contains in thier basket
   
### <a name="all-products-basket">GET /api/baskets</a>

Response

```json
{
   "totalBaskets": 1,
   "totalAmount": 28900,
   "totalNetAmount": 28900,
   "result": [
      {
         "productId": 1,
         "name": "POCA",
         "imageUrl": "https://picsum.photos/id/237/200/300",
         "price": 39900,
         "netPrice": 28900,
         "quantity": 1,
         "additionalInfos": [
            {
               "type": "size",
               "value": "EU:40"
            }
         ],
         "brand": {
            "id": 1,
            "name": "Poca Shoes"
         }
      }
   ]
}
```

9. Checkout
   This part the user just continue to next step to add their address for shipping and payment method


10. Shipping
    For the technical part we can get the user address by user id in the token. so we don't need to provide the endpoint for them


11. Payment
    This part we provide the list of payment methods for the user. if it is credit card we have to validate the card info as well. in this case we have 3 methods (credit card, cash on delivery and direct debit)


 ### <a name="all-payments">GET /api/payments</a>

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

12. Confirm to order
    When everything is ready. we will create a new order for them


 ### <a name="new-order">POST /api/orders</a>
```json
 {
    "paymentMethod": "credit-card",
    "creditCard": {
       "cardNumber": "12345678",
       "cardName": "test",
       "expiredMonth": "02",
       "expiredYear": "25",
       "cardCcv": "123"
    }
 }
```


13. Summary
    And then the user can see the order detail that they created from the previous step.
    
### <a name="order-detail">GET /api/orders/{id}</a>
```json
 {
    "id": 1,
    "invoiceNumber": 1234,
    "totalAmount": 399,
    "payer": {
       "name": "test test",
       "tel": null
    },
    "orderDateTime": "2018-02-25 23:33",
    "paymentExpiredDate": "2018-02-28 23:33",
    "payee": {
       "name": "test test",
       "tel": "191"
    },
    "note": "test"
 }
```


