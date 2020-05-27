```javascript
{
   entities: {
      users: {
         3: {
            id: 3,
            username: "bojack_horseman98",
            email: "horsinaround@gmail.com",
            presentationUrl: "/presentations/bojack_horseman98",
            activatableType: "poll",
            activatableId: 12,
            groups: [2, 64],
            reports: [3, 8, 9],
            presentationParticipants: [13,18,19]
         },
         7: {
            id:
            username:
            email:
         }
      },
      polls: {
         12: {
            id: 12
            title: "Where is the missing letter supposed to be?",
            ord: 1,
            type: "multiple_choice",
            locked: false,
            allowChanges: false,
            allowAnonymous: false,
            numResponsesAllowed: 1,
            answerOptions: [2,4,7],
            runs: [95, 167],
            imageUrl: "/assets/images/hollywoo.png",
            currentRunId: 167
         },
      },
      answerOptions: {
         2: {
            id: 2,
            key: "A",
            body: "after the O",
            correct: true,
            region: "150, 150, 200, 200",
          },
      },
      responses: {
         4: {
            id: 4,
            answerOptionId: 2,
            presentationParticipantId: 13,
            body: "after the O",
            createdAt: 2020-05-26 22:14:23 -0400
          },
      },
      groups: {
         2: {
            id: 2,
            title: "Default"
            polls: [12, 24],
            surveys: [15, 18]
         },
      },
      unregisteredParticipants: {
         55: {
            id: 55,
            presentationParticipants: [13,18,19]
         },
         68: {
            id: 68,
            presentationParticipants: [21,26,79]
         },
      },
      presentationParticipants: {
         13: {
            id: 13,
            screenName: "PrincessCaroline",
            presenterId: 3,
            activatableType: "poll",
            activatableId: 12,
            responses: [33],
            updatedAt: 2020-05-26 22:14:23 -0400
         },
      },
      pollReports: {
         44: {
            pollId: 78,
            reportId: 37
         }
      },
      reports: {
         66: {
            id: 66,
            polls: [9,14,44],
            userId: 3,
            type: 'executiveSummary',
            title: 'birthday party',
            allRuns: false,
            updatedAt: 2020-05-26 22:14:23 -0400
         },
      },
      surveys: {
         22: {
            id: 22
            title: "facts about mr peanut butter",
            ord: 4,
            locked: false,
            allowAnonymous: false,
            numResponsesAllowed: 1,
            polls: [12,14,117],
         },
      },
      runs: {
         96 {
            id: 96,
            responses: [19,24,42],
            pollId: 12,
            title: 'Run 2',
            createdAt: 2020-05-26 22:14:23 -0400
         },
      },
      votes: {
         16 {
            id: 16,
            value: 1,
            responseId: 18
         },
      }
   },
   ui: {
      loading: false,
      modal: "createPoll"
   },
   errors: {
      login: ['Invalid username and/or password'],
      signup: ['Password must be at least 6 characters'],
      pollForm: ['Please enter a title a title'],
   },
   session: {
      currentType: 'registeredUser',
      currentId: 3
   }
}
```