```javascript 
{
 entities: {
    users: {
     1: {
       id: 1,
       username: "sunny01",  
       first_name: "Sunny",
       last_name: "ly", 
       email: "sunny01@gmail.com"
     },
     2: {
       id: 2,
       username: "asianGirlKim",  
       first_name: "Kim",
       last_name: "Truong", 
       email: "lilazngrlkim@gmail.com"
     },
   },
   comments: {
        1: {
           id: 1, 
           product_name: "body cream",
           rating: 3,
           date: '11/11/22',
           userId: 1,
        }
    },
    cart_items: {
         1: {
            id: 1,
            session_id: 1,
            product_id: 1,
            quantity: 1
        }
    },
    shopping_session: {
          1: {
             id: 1,
             user_id: 1,
             total: '100'
        }
    },
    product: {
          1: {
             id: 1,
             name: 'lotion',
             category: 'body',
             price: '25'
        }
    },
    payment_details: {
           1: {
              id: 1,
              product_name: 'lotion',
              balance: '25',
              payment_type: 'visa',
              user_id: 1
        }
    },

    ui: {
        loading: true/false,
        modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    userForm: ["username or password is invalid"],
    paymentForm: ["Payment details are invalid"],
    cartForm: ["unable to add item to cart"]
  },
  session: { currentUserId: 1 }
}