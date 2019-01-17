# Sample State

```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "This place has great food and service. Super busy during dinner time on the weekends, make 
               reservations ahead of time.",
        rating: 5,
        authorId: 11,
        businessId: 3
      },
      2: {
        id: 2,
        body: "Best boba in the city! Would recommend getting the KFT green milk tea for a hot drink and the 
               grapefruit yogurt for a cold/fruity drink.",
        rating: 4,
        authorId: 25,
        businessId: 5
      },
      3: {
        id: 3,
        body: "Came here for lunch on the weekend and the wait was horrible. Once seated, it took forever for our 
               server to come take our order and even longer for the food to come out. When the food came out it 
               was not hot and wasn't anything special. Would no recommend or come again.",
        rating: 1,
        authorId: 11,
        businessId: 19
      },
      4: {
        id: 4,
        body: "Great brunch spot! Has brunch specials with $1 mimosas and bloody marys from 9 am - 1 pm on 
               Saturdays. Has a big variety of brunch foods from eggs benedict and chicken & waffles. Ordered the 
               chicken & waffles which were yummy and my friends got the eggs benedict and pancakes which they 
               really enjoyed. Will definitely come again for brunch!",
        rating: 5,
        authorId: 8,
        businessId: 3
      },
    },
    users: {
      11: {
        id: 11,
        username: "food4lyfe",
        authoredReviewIds: [1, 3]
      },
      25: {
        id: 25,
        username: "welping_no_more",
        authoredReviewIds: [2]
      },
      8: {
        id: 8,
        username: "welper123",
        authoredReviewIds: [4]
      }
    },
    businesses: {
      3: {
        id: 3,
        name: "Clinton St. Bakery",
        reviewIds: [1, 4]
      },
      5: {
        id: 5,
        name: "Kung Fu Tea",
        reviewIds: [2]
      },
      19: {
        id: 19,
        name: "Bad",
        reviewIds: [3]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body/rating cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```