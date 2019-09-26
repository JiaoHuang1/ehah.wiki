``` js
{
  entities: {
     users: {
      1: {
        id: 1,
        username: "ehah_huang",
        email: "ehuang@gmail.com",
        commentsIds: [1, 3],        
      },
      2: {
        id: 2,
        username: "ehah_ab123",
        email: "ehah_ab123@yahoo.com",
        commentsIds: [2, 4],    
      },
    },
    business: {
      11: {
        id: 11,
        business_name: "Burger Queen",
        category: "Restaurant",
        address: "110 washington st",
        city: New York,
        state: NY,
        zip: 10038,
        website: "burgerqueen.com"
        hours: {Mon: 10am-10pm, Tue: 10am-10pm, Wed: 10am-10pm, Thur: 10am-10pm, Fri: 10am-10pm, Sat: 10am-12pm, Sun: 11am-6pm}
        commentsIds: [2, 3],        
      },
      25: {
        id: 25,
        business_name: "BOB'S Roof Repair",
        category: "Home Service",
        address: "74 Bergen st",
        city: Livingston,
        state: NJ,
        zip: 07039,
        website: "bobsroofrepair.com"
        hours: {Mon: 10am-5pm, Tue: 10am-5pm, Wed: 10am-5pm, Thur: 10am-5pm, Fri: 10am-5pm, Sat: 10am-12pm, Sun: closed}
        commentsIds: [1, 4],   
      },
    },
    comments: {
      1: {
        id: 1,
        rating: 5,
        body: "bob is a very nice guy, he repaired my roof quickly, i recommend his business",
        pricing: 2, 
        user_id: 1,
        business_id: 25,       
      },
      2: {
        id: 2,
        rating: 2,
        body: "worst burger ever! don't go there!",
        pricing: 2, 
        user_id: 2,
        business_id: 11,    
      },
      3: {
        id: 3,
        rating: 3,
        body: "it was okay, to what I'm paying for",
        pricing: 1, 
        user_id: 1,
        business_id: 11,    
      },
      4: {
        id: 4,
        rating: 1,
        body: "he never showed up for quotation, if there is 0 on rating, I would give 0",
        pricing: 1, 
        user_id: 2,
        business_id: 25,    
      },
    },
  }
}
```