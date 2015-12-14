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
            "posted_timestamp": 1449433140
        }
    ]
   ```


* **Get Publication Details**  
    ***invocation***: GET /publication?id=:id  
    ***path variables***:  
    * id - required - publication id  

   ***response***
   ```
    [
        {
            "id": 7,
            "title": "Alexander F",
            "role": "Bass",
            "photo_100_url": "/content/user/pic100?userId=1",
            "is_team": false,
            "posted_timestamp": 1449433140,
            "skill": 80,
            "goal": Business,
            "description": "Sample description",
            "is_active": true
        }
    ]
   ```