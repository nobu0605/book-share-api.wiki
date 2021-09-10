Create an app on Heroku.<br/>

Set up ClearDB MySQL.<br/>

`heroku login `<br/>

`heroku git:remote -a book-share-app-api`<br/>

`heroku container:login`<br/>

It takes much time(more than 30 minutes)<br/>
`heroku container:push web`<br/>

`heroku container:release web`<br/>