## Reducer

 - sessionReducer
 - productReducer
 - cartReducer
 - reviewReducer
 - categoryReducer
 - Bonus: orderReducer

### productReducer Example
 - GET_PRODUCTS
 - GET_PRODUCT
 - ADD_PRODUCT
 - EDIT_PRODUCT
 - DELETE_PRODUCT
 
### Redux State Example
```
users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
  },

 productslist: {
      1: {
         id: 1,
         title: "Chores",
         description: "",
         price: 100
         quantity: 5
         image: ""
         categoryId: 
         userId
         createdAt:
         updatedAt:
      },
      2: {
         id: 1,
         title: "Chores",
         description: "",
         price: 100
         quantity: 5
         image: ""
         categoryId: 
         userId
         createdAt:
         updatedAt:
      },


   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },

   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
},
```