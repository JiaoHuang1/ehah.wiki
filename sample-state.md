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
        business_name: "Burger King",
        address: "110 washington st, New York, NY, 10038",
        longitude: -74.147670,
        latitude: 40.743570,
        website: "burgerking.com",
        img_url: "app/assets/image/pic1.jpg",
        pricing: 3,
        weekday_open_hours: 10:00:00,
        weekday_close_hours: 23:00:00,
        weekend_open_hours: 11:00:00,
        weekend_close_hours: 18:00:00,
        commentsIds: [2, 3],    
      },
      25: {
        id: 25,
        business_name: "Joe's Roof Repair",
        address: "111 washington st, Livingston, NJ, 07039",
        longitude: -75.147670,
        latitude: 41.743570,
        website: "joesroofrepair.com",
        img_url: "app/assets/image/pic2.jpg",
        pricing: 5,
        weekday_open_hours: 11:00:00,
        weekday_close_hours: 18:00:00,
        weekend_open_hours: closed,
        weekend_close_hours: "",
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
    categories: {
      1: {
        id: 1,
        category: "Restaurant",      
      },
      2: {
        id: 2,
        category: "Fast Food",  
      },
      3: {
        id: 3,
        category: "Home Service",  
      },
      4: {
        id: 4,
        category: "Home Improvment",  
      },
    },
    Business_categories: {
      1: {
        business_id: 1,
        category_id: 1,      
      },
      2: {
        business_id: 1,
        category_id: 2,   
      },
      3: {
        business_id: 2,
        category_id: 3,   
      },
      4: {
        business_id: 2,
        category_id: 4,   
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["you must select a rating, comment can't be blank"],
  },
  session: { currentUserId: 25 },
}
```