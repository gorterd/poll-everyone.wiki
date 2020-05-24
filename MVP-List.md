# MVP List

Poll Everyone, a clone of [Poll Everywhere](https://www.polleverywhere.com/), is a live polling and multi-question survey web application that allows:
* participants to answer from their own devices via a custom link or by texting in their answer
* audiences and presenters to view results in real time
* presenters to generate custom reports based on poll and survey data

Below are the features necessary for a Minimum Viable Product (MVP), along with bonus features that add to the core functionality of the application.

### 1. Hosting on Heroku 
### 2. New account creation (sign up), login/logout, guest login (demo)
* Users can sign up, login, and logout
* Users can demo the site via guest login
* Users can view and update their account settings via a `My settings` page
* Certain pages are only accessible by logged-in users (`my polls`, `my settings`, poll view)
### 3. Questions
* Users can create multiple-choice polls, with a title and any number of answer choices
* Users can select one or more answer choices as being correct
* Users can edit, duplicate, and delete polls they have created
* Users can edit title, and add, edit, or delete answer choices while creating or editing the poll
* User can select multiple polls to bulk delete them
* Polls are automatically categorized into the `Default` group
### 4. Web URL for participants to answer poll
* Users have a custom url where participants can respond to any activated poll of said user
* Users can activate and deactivate polls on their my polls page
* Participants only see a poll at the response URL when it is activated
* Participants are prompted to provide a screen name, and can edit their screen name at any time
* Participants can select one or more answer choices, and can clear their response
### 5. Live-updated view of poll results
* User can access poll view for any poll they have created
* Poll view displays live-updated results from poll responses in the form of a bar graph
* User can activate or deactivate poll in the poll view
* User can clear responses
* User can lock the poll (prevent additional responses)
* User can display results in full screen
* User can move onto next and previous poll
* User can configure and test the poll in poll view
    1. Configure: 
    * User can make participants anonymous (no screen name)
    * User can limit participants to one answer choice
    * User can prevent participants from changing their answer choice
    2. Test
    * User can interact with the poll as a participant from the poll view page
    * User does not provide screen name in test view
### 6. Group/ungroup questions
* All polls belong to a group, and by default belong to the 'Default' group
* User can create, rename, duplicate, and delete groups
* User can select a group for a poll while creating the poll
* User can move a poll from one group to another
* User can select multiple polls and bulk group (create new group and move items to said new group) or ungroup (move to Default group) them
### 7. Production README
### Bonus: Text to answer poll
* Users can text a custom number to join a poll, then text their response, or use keyword to clear their response
### Bonus: Reports
### Bonus: Additional question types, surveys
### Bonus: Drag & drop