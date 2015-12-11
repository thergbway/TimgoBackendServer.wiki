Welcome to the timgo-server wiki!

# REST API

* **Get User**  
    ***invocation***: GET /user?id=:id  
    ***path variables***:  
    * id - required - user id  

   ***response***
   ```
    {
        "id": 146,
        "first_name": "Jim",
        "last_name": "Johnson",
        "photo_100_url": "/content/user/pic100?userId=1",
        "vk_url": "https://vk.com/id1",
        "about": "Hello. I am a good volleyball player. And I live in Saint Petersburg."
    }
   ```

* **Get Publications**  
    ***invocation***: GET /publications

   ***response***
   ```
    [
        {
            "id": 7,
            "title": "Title example",
            "role": "Guitar player",
            "photo_100_url": "/content/user/pic100?userId=1",
            "is_team": false,
            "details_url": "/details/some_url",
            "posted_timestamp": 1449433140
        }
    ]
   ```