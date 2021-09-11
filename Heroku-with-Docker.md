## Set up
Create an app on Heroku.<br/>

Set up ClearDB MySQL.<br/>

`heroku login `<br/>

`heroku git:remote -a book-share-app-api`<br/>

`heroku container:login`<br/>

It takes much time(more than 30 minutes)<br/>
`heroku container:push web`<br/>

`heroku container:release web`<br/>

## How to avoid blocked host error<br/>
I added this script in `config/environments/development.rb`<br/>
`config.hosts << "book-share-app-api.herokuapp.com"`<br/>

## Reference
https://devcenter.heroku.com/ja/articles/container-registry-and-runtime<br/>
https://qiita.com/fuku_tech/items/dc6b568f7f34df10cae7