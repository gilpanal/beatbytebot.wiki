In case you want to deploy and test in a public domain.
More info: https://devcenter.heroku.com/articles/getting-started-with-nodejs?singlepage=true

#### Standar commands:

>     $ cd bunchofsongs_bot
>     $ heroku login
>     $ mkdir heroku_dev (if this folder it's not created)
>     $ cd heroku_dev
>     $ heroku git:clone -a "herokureponame" (or `heroku create` for the first time)

Manual process (this will be executed via script in the future):
- Copy and paste files for the new version to be deployed. From rot folder to `heroku_dev/herokureponame`
- Check the value of environment variable MODE at `.env`
- Modify `.gitignore` if necessary to not exclude `.env` and `account.json`

To finish:

>    $ git add .
>    $ git commit -am "make it better"
>    $ git push heroku master
