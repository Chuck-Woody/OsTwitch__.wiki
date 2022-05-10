```js
{
  entities: {
    VODs: {
      1: {
        id: 1,
        title: "Tyler 1 gets challenger in all roles",
        description: 11,
        views: 3000
      },
    },
    users: {
      11: {
        id: 11,
        username: "LOLTyler1",       
      },
    },
    Subscribers: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    },
 Followers: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
  },
  ui: {
    modal: true/false,
    darkMode: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    VOD_Form: ["VOD title cannot be blank"],

  },
  session: { currentUserId: 42 }
}
```