```javascript
let data = {
    adminUsers : 
        {
          authUserIds : [1, 2, 3, 4, 5],
        }

    userList
        {
            users: [
                {
                    userId: 1
                    name: 'Hayden Smith',
                    email: 'hayden.smith@unsw.edu.au',
                    password : 1234,
                    numSuccessfulLogins: 3,
                    numFailedPasswordsSinceLastLogin: 1,
                },
                {
                    userId: 2
                    name: 'Hayden Dmith',
                    email: 'hayden.dmith@unsw.edu.au',
                    password : 1235,
                    numSuccessfulLogins: 2,
                    numFailedPasswordsSinceLastLogin: 0,
                }
            ]
        }

    adminUserInfo:
        {
          authUserId: 1,
          name: 'Hayden Smith',
          email: 'hayden.smith@unsw.edu.au',
          password : 1234,
          numSuccessfulLogins: 3,
          numFailedPasswordsSinceLastLogin: 1,
          quizzes: [1, 2, 3, 4],
        }

    quizInfo 
        {
          quizId: 1,
          name: 'My Quiz',
          timeCreated: 1683125870,
          timeLastEdited: 1683125871,
          description: 'This is my quiz',
        }

    quizList
        {
            quiz: [
                {
                    quizId: 1,
                    name: 'My Quiz',
                    timeCreated: 1683125870,
                    timeLastEdited: 1683125871,
                    description: 'This is my quiz',
                },   
                {
                    quizId: 2,
                    name: 'My Quiz 2',
                    timeCreated: 1683125070,
                    timeLastEdited: 1623125871,
                    description: 'This is my quiz',
                }
            ]
        }


    
}
```
An array of authUserIds tracks the Ids of each admin user, the object adminUserInfo stores their name
password, email, quizzes, etc, according the the userId. quizInfo similarly stores the information
of each quiz, such as time created, time last edited, description and name and is identified using a quizId.
Each object of adminUserInfo will store an array of quizzes made by the user.
