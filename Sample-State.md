```js
{
  entities: {
    users: {
      1 : {
        id : 1,
        email : "email@email.com",
        password_digest : "password",
        session_token : "hashed string",
        reviews : ["review1", "review2"],
        cart : 1
      }
    },
    carts : {
      1 : {
        id: 1,
        user : 1,
        products : [1, 2, 3, 3]
      }
    },
    products : {
      1 : {
        id : 1,
        title : "fur boots",
        description: "Clem Cashmere Scarf",
        category : "Accessories",
        size : "One Size",
        color : 'Red',
        price : 65,
        cart_id : 1,
        reviews : [1, 2, 3, 3]
      }
    },
    reviews: {
      1 : {
        id : 1,
        title : "Cashmere scarf",
        body : "I bought two of the cashmere scarfs for Christmas presents. One for my daughter and one for my Granddaughter.. they were the biggest hits of Christmas!! The quality of the cashmere is the best I've been able to find!!",
        rating : 5,
        user_id : 1,
        product_id : "product123"
      }
    },
  },
  ui : {
    loading : true / false,
  },
  errors : {
    login : ["Incorrect username/password combination"],
    reviewForm : ["Review body cannot be blank"]
  },
  session : {
    currentUser : { currentUserId: 25 }
  }
}

```