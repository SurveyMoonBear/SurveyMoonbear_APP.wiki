# SurveyMoonbear Guide
SurveyMoonbear provides a new way of survey services.
Login with your Google account and make your own survey from Google Sheets!

## [User Guide](User-Guide)
[Why you should use SurveyMoonbear](Competitive-product-analysis)

Survey Designers could follow the guide to make you own questionaire
- [Question Type](Question-Type)
- [How to Insert an Image](Insert-an-Image)
- [How to Insert a Video](Insert-a-Video)
- [How to make similar/same surveys for different groups without duplicating](Create-Respondents-Group-by-Survey-Link)
- [How to embedded variable into survey](Embedded-Variable)

Study Designers
* [How to create a study as a folder for survey collection](./How-to-create-a-study-as-a-folder-for-survey-collection)
* [How to create an ESM study](./How-to-create-an-ESM-study)
* [How to create a study and collect calendar event data](./How-to-create-a-study-and-collect-calendar-event-data)

Study Participants
* [How to share the calendar](./How-to-Share-the-Calendar-(For-study-particpant))
* [How to confirm to receive email notifications](./How-to-Confirm-to-Receive-Email-Notifications-(For-study-participant))

Dashboard
* Visualization 
  - [How to create a dashboard](./How-to-create-a-dashboard)
  - [How to set up each visualization](./How-to-set-up-each-visualization)
* Score 

## [Developer Guide](Developer-Guide)
Developer could folow the guide to develop SurveyMoonbear.
- If you would like to **contribute to SurveyMoonbear**, please follow these rules
  - Make sure your code quality (you could follow [Test your code](Test-Code))
  - Contribute to new branch you created
  - Make a PR to merge to `branch: develop`
  - Ask Soumya to do code review

- If you would like to **deploy new feature on Heroku**, please follow these rules
  - After testing all things, make a PR merge `branch: develop` to `branch: master`
  - Ask Soumya to do code review
  - Get remote access and update on Heroku 
    ([How to update Heroku with updating GitHub code](Update-Heroku-from-Github-master-branch))
  
- If you would like to **update document or guide**, please follow these rules
  - Contribute document or guide on the `branch: doc` and merge to `branch: master`
  - Ask Soumya to do code review

### Getting Start
- [Getting Start](Getting-Start)
- [Test your code](Test-Code)

### Architecture

* [Architecture Intro](Architecture-Intro)
* [Infrastructure](Infrastructure)
* [Services](Services)
* [Client-side browser application](Client-side-browser-application)

### Google

* [How to get Google Drive API Token](Google-API-setup)
* [How to apply Google OAuth Verification](Applying-Google-OAuth-Verification)

### AWS
* [How to get a SQS Token](AWS-SQS-setup)

### Heroku
* [How to update Heroku with updating GitHub code](heroku/update_from_github.md)
* [How to test on Heroku new stack](Test-an-app-onHeroku-new-stack)
* [pgAdmin Remote Connection](pgAdmin-Remote-Connection)
* [How to create a staging app](Heroku-staging-app-setup)

### Docker
- [How to Dockerize](Docker)

### Brainstorming
- [Upcoming Features](Upcoming-Features.md)
