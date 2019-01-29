# Sample State

```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "This place has great food and service. Super busy during dinner time on the weekends, make reservations ahead of time.",
        rating: 5,
        authorId: 11,
        businessId: 3,
        reactionIds: [1]
      },
      2: {
        id: 2,
        body: "Best boba in the city! Would recommend getting the KFT green milk tea for a hot drink and the grapefruit yogurt for a cold/fruity drink.",
        rating: 4,
        authorId: 25,
        businessId: 5,
        reactionIds: [4, 10],
      },
      3: {
        id: 3,
        body: "Came here for lunch on the weekend and the wait was horrible. Once seated, it took forever for our server to come take our order and even longer for the food to come out. When the food came out it was not hot and wasn't anything special. Would no recommend or come again.",
        rating: 1,
        authorId: 11,
        businessId: 19,
        reactionId: [2, 5, 7]
      },
      4: {
        id: 4,
        body: "Great brunch spot! Has brunch specials with $1 mimosas and bloody marys from 9 am - 1 pm on Saturdays. Has a big variety of brunch foods from eggs benedict and chicken & waffles. Ordered the chicken & waffles which were yummy and my friends got the eggs benedict and pancakes which they really enjoyed. Will definitely come again for brunch!",
        rating: 5,
        authorId: 8,
        businessId: 3,
        reactionIds: [15]
      },
    },
    users: {
      11: {
        id: 11,
        firstName: "Christine",
        lastName: "Kim",
        authoredReviewIds: [1, 3],
        bookmarkIds: [1],
        reactionIds: [4]
      },
      25: {
        id: 25,
        firstName: "Blake",
        lastName: "Lively",
        authoredReviewIds: [2],
        bookmarkIds: [2, 3],
        reactionIds: [1, 2, 15]
      },
      8: {
        id: 8,
        firstName: "Emma",
        lastName: "Watson",
        authoredReviewIds: [4],
        bookmarkId: [],
        reactionIds: [5, 7, 10]
      }
    },
    businesses: {
      3: {
        id: 3,
        name: "Clinton St. Bakery",
        address: "213 Name St.",
        city: "New York",
        state: "NY",
        zipcode: "12345",
        latitude: 40.123,
        longitude: -74.231,
        reviewIds: [1, 4]
      },
      5: {
        id: 5,
        name: "Kung Fu Tea",
        address: "985 Street Dr.",
        city: "New York",
        state: "NY",
        zipcode: "12345",
        latitude: 43.103,
        longitude: -74.211,
        reviewIds: [2]
      },
      19: {
        id: 19,
        name: "Bad",
        address: "653 Avenue Ln.",
        city: "New York",
        state: "NY",
        zipcode: "12345",
        latitude: 42.123,
        longitude: -73.987,
        reviewIds: [3]
      }
    },
    reactions: {
      1: {
        id: 1,
        reaction: "Useful",
        reviewId: 1,
        userId: 25
      },
      2: {
        id: 2,
        reaction: "Useful",
        reviewId: 3,
        userId: 25
      },
      4: {
        id: 4,
        reaction: "Useful",
        reviewId: 2,
        userId: 11
      },
      5: {
        id: 5,
        reaction: "Useful",
        reviewId: 3,
        userId: 8
      },
      7: {
        id: 7,
        reaction: "Funny",
        reviewId: 3,
        userId: 8
      },
      10: {
        id: 10,
        reaction: "Cool",
        reviewId: 2,
        userId: 8
      },
      15: {
        id: 15,
        reaction: "Cool",
        reviewId: 4,
        userId: 25
      },
    },
    bookmarks: {
      1: {
        id: 1,
        userId: 11,
        businessId: 5
      },
      2: {
        id: 2,
        userId: 25,
        businessId: 3
      },
      3: {
        id: 3,
        userId: 25,
        businessId: 19
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Invalid email or password"],
    reviewForm: ["Review body/rating cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```