## HTML
* `GET /` `StaticPagesController#root`

## API

### session
* `POST /api/session` -- login
* `DELETE /api/session` -- logout

### users
* `POST /api/users` -- create account
* `PATCH /api/users/:user_id` -- update account
* `GET /api/users/:user_id` -- get groups, polls, surveys

### unregistered_participants
* `POST /api/unregistered_participants` -- create pseudo-account
* `DELETE /api/unregistered_participants/:unregistered_participant_id` -- delete pseudo-account

### presentation_participants
* `POST /api/users/:user_id/presentation_participants` -- create user-presenter join with optional screen name
* `PATCH /api/presentation_participants/:presentation_participant_id` -- update (screen name)
* `DELETE /api/presentation_participants/:presentation_participant_id` -- delete link

### polls
* `POST /api/polls` -- create poll
* `GET /api/polls/:poll_id` -- get complete poll info, with answer_options
* `PATCH /api/polls/:poll_id` -- update poll
* `DELETE /api/polls/:poll_id` -- delete poll
* `GET /api/users/:user_id/polls` -- get all user's polls, limited info
* `GET /api/groups/:group_id/polls` -- get all group's polls, limited info
* `GET /api/reports/:report_id/polls` -- get all report's polls, limited info
--note: no endpoint for all survey's polls, since it'll be with surveys#show - there's no reason to fetch survey without them

### answer_options
* `POST /api/polls/:poll_id/answer_options` -- create answer_option for poll
* `PATCH /api/answer_options/:answer_option_id` -- update answer_option
* `DELETE /api/answer_options/:answer_option_id` -- delete answer_option
--no need for get, comes with polls#show route

### surveys
* `POST /api/surveys` -- create survey
* `GET /api/surveys/:survey_id` -- get complete survey info, with polls
* `DELETE /api/surveys/:survey_id` -- delete survey
* `GET /api/users/:user_id/surveys` -- get all user's surveys, limited info
* `GET /api/groups/:group_id/surveys` -- get all group's surveys, limited info

### responses
* `POST /api/polls/:poll_id/responses` -- create response to poll
* `DELETE /api/responses/:response_id` -- delete response
* `GET /api/polls/:poll_id/responses` -- get all poll's responses, with option for just current_run
* `GET /api/runs/:run_id/responses` -- get all run's responses
* `GET /api/polls/:poll_id/users/:user_id/responses` -- get users responses as a participant to a poll

### groups
* `POST /api/groups` -- create group
* `PATCH /api/groups/:group_id` -- update group
* `DELETE /api/groups/:group_id` -- delete group
* `GET /api/users/:user_id/groups` -- get all user's groups with polls

### reports
* `POST /api/reports` -- create report
* `PATCH /api/reports/:report_id` -- update report
* `DELETE /api/reports/:report_id` -- delete report
* `GET /api/reports/:report_id` -- get complete report info
* `GET /api/users/:user_id/reports` -- get all user's reports, limited info

_### Add votes, runs if time (bonus)_
