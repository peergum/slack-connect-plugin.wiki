# Jenkins instructions

1. Get a Slack account: https://slack.com/
2. Configure the Jenkins integration: https://my.slack.com/services/new/jenkins-ci
3. Install this plugin on your Jenkins server
4. Go to Jenkins general settings and add your slack team name, API token, preferred notification channel(s) and desired notification settings
5. Go to each job you want to notify about, go to the configuration, add a Post Build step and configure a specific team, API token and channel(s) if necessary, otherwise default values will be used.
