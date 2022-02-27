### API : [GET] User by id
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| GET  | /user/:id  | get user detail by id  | 

### example response
```json
{
    "data": {
        "id": 1,
        "firstName": "first",
        "lastName": "last",
        "shippingAddress": [
            {
                "id": 0,
                "address": "address2",
                "postcode": "22222",
                "district": "district2",
                "province": "province2"
            }
        ],
        "baskets": null,
        "orders": []
    },
    "message": "Success"
}
```
---
### API : [GET] Search Product by name
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| GET  | /product?name=  | get product by name | 

### example response
```json
{
    "data": [
        {
            "id": 1,
            "name": "product 1",
            "brand": "brand 1",
            "detail": "detail 1",
            "totalPrice": 1000.0,
            "percentSalePrice": 20.0,
            "amount": 10,
            "saleEndDate": "2022-02-27T15:33:19.638+00:00",
            "pictureProducts": [
                "image1.png",
                "image2.png"
            ],
            "sizeProducts": [
                "size 1",
                "size 2"
            ]
        }
    ],
    "message": "Success"
}
```
---
### API : [GET] Product by id
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| GET  | /product/:id  | get product by id | 

### example response
```json
{
    "data": {
        "id": 1,
        "name": "product 1",
        "brand": "brand 1",
        "detail": "detail 1",
        "totalPrice": 1000.0,
        "percentSalePrice": 20.0,
        "amount": 10,
        "saleEndDate": "2022-02-27T15:33:19.638+00:00",
        "pictureProducts": [
            "image1.png",
            "image2.png"
        ],
        "sizeProducts": [
            "size 1",
            "size 2"
        ]
    },
    "message": "Success"
}
```
---
### API : [GET] All Payment channel
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| GET  | /payment_channel  | get all payment channel | 

### example response
```json
{
    "data": [
        {
            "id": 1,
            "name": "Credit"
        }
    ],
    "message": "Success"
}
```
---
### API : [POST] Add basket item
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| POST  | /basket  | add product to basket and basket item |
 
### example request
```json
{
    "qty":1,
    "userId": 1,
    "productId": 2
}
```

### example response
```json
{
    "data": {
        "id": 1,
        "totalPrice": 1400.0,
        "user": {
            "id": 1,
            "firstName": "first",
            "lastName": "last",
            "shippingAddress": [
                {
                    "id": 1,
                    "address": "address2",
                    "postcode": "22222",
                    "district": "district2",
                    "province": "province2"
                }
            ]
        },
        "basketItems": [
            {
                "id": 2,
                "qty": 1,
                "createdAt": "2022-02-27T15:45:26.909+00:00",
                "updatedAt": "2022-02-27T15:45:26.909+00:00",
                "productDTO": {
                    "id": 2,
                    "name": "product 2",
                    "detail": "detail 2",
                    "brand": "brand 2",
                    "totalPrice": 2000.0,
                    "percentSalePrice": 30.0,
                    "amount": 100,
                    "pictureProducts": [
                        "image1.png",
                        "image2.png"
                    ],
                    "sizeProducts": [
                        "size 1"
                    ],
                    "saleEndDate": "2022-02-27T15:33:19.638+00:00"
                }
            }
        ],
        "createdAt": "2022-02-27T15:45:26.909+00:00",
        "updatedAt": "2022-02-27T15:45:26.909+00:00"
    },
    "message": "Success"
}
```
---
### API : [GET] Basket by id
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| GET  | /basket/:id  | get basket and basket item by id |

### example response
```json
{
    "data": {
        "id": 1,
        "totalPrice": 1400.0,
        "user": {
            "id": 1,
            "firstName": "first",
            "lastName": "last",
            "shippingAddress": [
                {
                    "id": 0,
                    "address": "address2",
                    "postcode": "22222",
                    "district": "district2",
                    "province": "province2"
                }
            ]
        },
        "basketItems": [
            {
                "id": 2,
                "qty": 1,
                "createdAt": "2022-02-27T15:45:26.909+00:00",
                "updatedAt": "2022-02-27T15:45:26.909+00:00",
                "productDTO": {
                    "id": 2,
                    "name": "product 2",
                    "detail": "detail 2",
                    "brand": "brand 2",
                    "totalPrice": 2000.0,
                    "percentSalePrice": 30.0,
                    "amount": 100,
                    "pictureProducts": [
                        "image1.png",
                        "image2.png"
                    ],
                    "sizeProducts": [
                        "size 1"
                    ],
                    "saleEndDate": "2022-02-27T15:33:19.638+00:00"
                }
            }
        ],
        "createdAt": "2022-02-27T15:45:26.909+00:00",
        "updatedAt": "2022-02-27T15:45:26.909+00:00"
    },
    "message": "Success"
}
```
---
### API : [POST] Confirm order
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| POST  | /confirm/order  | confirm order |
 
### example request
```json
{
    "userId": 1,
    "basketId": 1
}
```

### example response
```json
{
    "data": {
        "id": 3,
        "totalPrice": 1400.0,
        "user": {
            "id": 1,
            "firstName": "first",
            "lastName": "last",
            "shippingAddress": [
                {
                    "id": 0,
                    "address": "address2",
                    "postcode": "22222",
                    "district": "district2",
                    "province": "province2"
                }
            ]
        },
        "orderItems": [
            {
                "id": 4,
                "qty": 1,
                "createdAt": "2022-02-27T15:47:16.762+00:00",
                "updatedAt": "2022-02-27T15:47:16.762+00:00",
                "product": {
                    "id": 2,
                    "name": "product 2",
                    "detail": "detail 2",
                    "brand": "brand 2",
                    "totalPrice": 2000.0,
                    "percentSalePrice": 30.0,
                    "amount": 100,
                    "pictureProducts": [
                        "image1.png",
                        "image2.png"
                    ],
                    "sizeProducts": [
                        "size 1"
                    ],
                    "saleEndDate": "2022-02-27T15:33:19.638+00:00"
                }
            }
        ],
        "createdAt": "2022-02-27T15:47:16.760+00:00",
        "updatedAt": "2022-02-27T15:47:16.760+00:00"
    },
    "message": "Success"
}
```