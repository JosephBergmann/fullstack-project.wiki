#sample state

```javascript
{
    entities: {
       questions: {
       1: {
          id: 1,
          title: "fix my code",
          posterId: 4,
          body: "my code broke pls help"
        },
        2: {
            id: 2,
            title: "help",
            posterId: 8,
            body: "help me write my sample state!!!!"
        }
      },
      answers: {
        1: {
            id: 1,
            posterId: 8,
            questionId: 1,
            body: "please stop flooding this forum with nonsense"
        },
        2: {
            id: 2,
            posterId: 4,
            questionId: 2,
            body: "ever hear of bluebird?"
        }
      },
      users: {
        1:{
            id: 4,
            username: "MLKZinator_2600",
            email: "khachapuritan4029@gmail.com"
        },
        2:{
            id: 8,
            username: "the_bergmanator",
            email: "joseph.g.bergmann@gmail.com"
        }
      }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        questionForm: ["Question title/body can't be blank"],
    },
    session: { currentUserId: 8}
  }
```