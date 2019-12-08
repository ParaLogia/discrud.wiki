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
        "is_private": false,
        "channel_ids": [1, 2, 4]
      },
      "2": {
        "id": 2,
        "name": "Memes",
        "description": "Lorem ipsum dolor",
        "owner_id": 3,
        "is_private": false,
        "channel_ids": [3, 5]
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
        "description": "Lorem ipsum",
        "message_ids": [1, 2, 4, 8]
      },
      "2": {
        "id": 2,
        "server_id": 1,
        "name": "ruby",
        "description": "Lorem ipsum dolorem",
        "message_ids": [3, 5, 11]
      },
      "4": {
        "id": 4,
        "server_id": 1,
        "name": "javascript",
        "description": "Lorem ipsum dolor",
        "message_ids": [6, 7, 10, 13]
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
    "modal": {
      
    },
    "loading": false,
    "currentServer": 1,
    "currentChannel": 2,
    "onlineUsers": [2, 3]
  },
  "errors": {
    "session": [],
    "serverForm": [],
    "channelForm": [],
    "chat": []
  }
}
```

## Notes
  + To save space, the entities in front end state will be limited to:
    + Servers of which the current user is a member
    + Channels in the current server
    + Messages in the current channel
    + Users that are members of the current server
  + Unsure whether `currentServer` and `currentChannel` belong under `ui`, `entities`, or some other key
  + Possible modal views:
    + Confirmation popup for joining a server
    + Confirmation popup for deleting a server/channel/message
    + User popup (with link to start a DM)
    + Message/channel context menu: Edit, Delete
    + Server context menu: Leave
    + Server/channel create/edit forms
    + Message edit form (alternative: edit messages in-line like the real Discord--might be a mini-bonus)
    + User context menu: Kick, Assign Role (bonuses only)
  + I haven't accounted for DMs yet