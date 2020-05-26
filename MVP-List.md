# MVP List

Below are the features necessary for a Minimum Viable Product (MVP), along with bonus features that I'll add if I have enough time. Dates shown are when each feature should be completed by.

### 1. Hosting on Heroku -- _2 June 2020_ (1 day)
### 2. Sign Up; Login/Logout; Demo Login -- _4 June 2020_  (1.5 days)
* Users can sign up, login, and logout
* Users can demo the site via guest login
* Users can view and update their account settings via a `My settings` page
* Certain pages / features are only accessible by logged-in users (`My polls`, `My settings`, poll view)
### 3. Questions -- _5 June 2020_ (1.5 days)
* Users can create multiple-choice polls, with a title and any number of answer choices
* Users can select one or more answer choices as being correct
* Users can edit, duplicate, and delete polls they have created
* Users can edit title, and add, edit, or delete answer choices while creating or editing the poll
* User can select multiple polls to bulk delete them
* Polls are automatically categorized into the `Default` group
### 4. Web URL for Poll Responses -- _8 June 2020_ (1 day)
* Users have a custom url where participants can respond to any activated poll of said user
* Users can activate and deactivate polls on their my polls page; only 1 can be active at a time
* Participants only see a poll at the response URL when it is activated
* Participants are prompted to provide a screen name, and can edit their screen name at any time
* Participants can select one or more answer choices, and can clear their response
### 5. Live-Updated View of Poll Results -- _10 June 2020_ (2 days)
* User can access live poll view for any poll they have created
* Poll view displays live-updated results from poll responses in the form of a bar graph
* User can activate or deactivate poll in the poll view
* User can clear responses
* User can toggle locking the poll (prevent additional responses)
* User can toggle showing the correct response
* User can display results in full screen
* User can move onto next and previous poll
* User can configure and test the poll in poll view
    1. Configure: 
    * User can make participants anonymous (no screen name)
    * User can allow participants to give more than one response
    * User can prevent participants from changing their answer choice
    2. Test
    * User can interact with the poll as a participant from the poll view page
    * User does not provide screen name in test view
### 6. Group/Ungroup Questions -- _11 June 2020_ (1 day)
* All polls belong to a group, and by default belong to the 'Default' group
* User can create, rename, duplicate, and delete groups
* User can select a group for a poll while creating the poll
* User can move a poll from one group to another
* User can select multiple polls, individually or by selecting the group, and in bulk: move them, lock/unlock them, create a new group containing them, or ungroup them (move them to the Default group)
### 7. Production README -- (0.5 days - _12 June 2020_)
### Bonus: Text to answer poll
* Users can join a presentation (active poll session) by texting the presenter's username to a Poll Everyone number
* Users can interact with a presentation by using certain keywords:
    * `LEAVE` to leave a presentation
    * `A`/`B`/etc to select answer choice A, B, etc
    * `CLEAR`/`UNDO` to clear their response(s)
* Presenter can test a text message response in poll view (as an addition to testing a web response)
* Presenter can configure a poll to only accept web responses, only accept text message responses, or both
### Bonus: Reports
* Users can see the number of responses to a poll in the `my polls` view, clicking this brings a user to the poll's results view
* Results view includes the following information about the poll's responses (current run):
    * Summary: each answer choice and how many people selected it
    * Individual responses: table of each response, with answer choice, screen name of respondent, & time of submission
* When user clears results, doing so archives all responses as a `run` and is viewable in the polls' results view 
* Users can also generate reports for one or more polls
* To generate report, user selects which polls to include, gives report a name, and (additional bonus) selects the type of report to generate (initially will only be Executive Summary)
* Executive Summary report includes:
    * Overview information: # participants, # polls, avg responses, avg engagement (%)
    * Individual summary for each poll: results thumbnail, table of [answer choices | number who chose it | correct / incorrect | percentage who chose it], percent engagement, number of responses
* In report view, user can add or remove polls & toggle showing all runs vs current run
* User can see list of all reports on the Reports page, with title, type, # polls, time of most recent response, time since last updated
* User can create, delete, and sort reports (by title, type, and last updated) on Reports page
### Bonus: Additional question types, surveys
* User can create other poll (`activity`) types: open ended questions (participants submit their own text response), Q&A questions (answers can be upvoted or downvoted), word clouds (open ended, duplicate answers appear larger and form a word cloud), and clickable images (user maps particular regions in the image to answer choices, responses are mapped to answer choices by the region in which the participant clicked / tapped)
* Live poll view displays results according to poll type: text boxes (open ended), answer list with net upvotes (Q&A), word cloud, and image with pins (clickable image)
* Users can create surveys: a collection of polls that are taken in sequence by participants. Live survey view shows each finished submission as a green bar, number of submissions, and number underway
* Users can convert groups to surveys and vice versa