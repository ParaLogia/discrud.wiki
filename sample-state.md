# Sample State

```json
{
  "entities": {
    "servers": {
      "1": {
        "id": 1,
        "name": "Programming Hangout",
        "description": "Lorem ipsum",
        "owner_id": 1,
        "is_private": false
      },
      "2": {
        "id": 2,
        "name": "Memes",
        "description": "Lorem ipsum dolor",
        "owner_id": 3,
        "is_private": false
      }  
    },
    "users": {
      "1": {
        "id": 1,
        "username": "Doggyon"
      },
      "2": {
        "id": 2,
        "username": "Minimini"
      },
      "3": {
        "id": 3,
        "username": "Halfwynn"
      }
    },
    "channels": {
      "1": {
        "id": 1,
        "server_id": 1,
        "name": "general",
        "description": "Lorem ipsum"
      },
      "2": {
        "id": 2,
        "server_id": 1,
        "name": "ruby",
        "description": "Lorem ipsum dolorem"
      },
      "4": {
        "id": 4,
        "server_id": 1,
        "name": "javascript",
        "description": "Lorem ipsum dolor"
      }
    },
    "messages": {
      "3": {
        "id": 3,
        "channel_id": 2,
        "author_id": 2,
        "body": "I love rubies",
        "created_at": "2019-12-02 14:32:19.435"
      },
      "5": {
        "id": 5,
        "channel_id": 2,
        "author_id": 1,
        "body": "You rube",
        "created_at": "2019-12-02 14:39:19.511"
      },
      "11": {
        "id": 11,
        "channel_id": 2,
        "author_id": 3,
        "body": "lol",
        "created_at": "2019-12-02 14:41:19.757"
      },
    }
  },
  "ui": {
    "currentServer": 1,
    "currentChannel": 2,
    "onlineUsers": [
      2, 
      3
    ]
  },
  "errors": {
    "session": []
  }
}
```

## Notes
+ To save space, the entities in front end state will be limited to:
    + Servers of which the current user is a member
    + Channels in the current server
    + Messages in the current channel
    + Users that are members of the current server
+ Unsure whether `currentServer` and `currentChannel` belong under `ui` or `entities` or another key
+ I have not accounted for DMs yet