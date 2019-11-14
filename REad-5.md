Read 05 Heroku Deployment :
Heroku Deployment
Deploying app to Heroku will create a git remote (called heroku) that is associated with your local git repository.
Heroku generates a random name (in this case sharp-rain-871) for your app, or you can pass a parameter to specify your own app name.
Heroku treats logs as streams of time-ordered events aggregated from the output streams of all your app and Heroku components, providing a single channel for all of the events.
Procfile is a text file in the root directory of your application. It explicitly declares what command should be executed to start your app. (ex. web: node index.js)
By default, your app is deployed on a free dyno. Free dynos will sleep after a half hour of inactivity (unless you upgrade to premium of course)
Since Heroku is node based, it will recognize an app as Node.js by the existence of a package.json file in the root directory.
You may use 'heroku local web' to run it in local environment.
Heroku lets you externalise configuration - storing data such as encryption keys or external resource addresses in config vars.
The add-on marketplace has a large number of data stores, from Redis and MongoDB providers, to Postgres and MySQL.

Before starting deployment you need: 
1)Heroku account
2)Node.js installed 
3)npm installed 
4)heroku installed 
5)be logged into heroku locally

To start deployment:
Make sure your codebase is an active repo on github
add heroku remote to your git remote connections --run: heroku create inside your repo directory --confirm by: git remote -v (you will see heroku remote url)
Add a Procfile --in your repo's root directory add a text file Procfile with no file extention --touch Procfile --Procfile tells heroku what commands to run to start your app --web: node app.js --web process tells heroku to start your app by running node app.js --web is special. it is the only process that can recieve HTTP traffic
Listen on correct port --on heroku you must specify which specific port to listen to --make sure the port number in your environment (.env) file is set and that you are using that port
Do not write to local file system in your app --use a database/api
Now we are ready to deploy
Deploying your code --deploy: git push heroku :
master check it out! --heroku open (opens the heroku in your browser)
View the heroku logs to see a stream of all events associated with your app 
1)heroku logs --tail (shows your remote's logs in the command line) 
2) press Control+C to stop streaming the logs


