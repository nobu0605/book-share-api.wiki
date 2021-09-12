## Set up
Create an app on Heroku.<br/>

Set up ClearDB MySQL.<br/>

`heroku login `<br/>

`heroku git:remote -a book-share-app-api`<br/>

`heroku container:login`<br/>

It takes much time(more than 30 minutes)<br/>
`heroku container:push web`<br/>

`heroku container:release web`<br/>

### Edit database.yml file<br/>
production:<br/>
    <<: *default<br/>
    database: <%= ENV['DB_DATABASE'] %><br/>
    host: <%= ENV['DB_HOST'] %><br/>
    username: <%= ENV['DB_USERNAME'] %><br/>
    password: <%= ENV['DB_PASSWORD'] %><br/>

### Set up Heroku env variables as well.<br/>
We can check Heroku variables using this command.<br/>
`heroku config`<br/>
CLEARDB_DATABASE_URL: mysql://<username>:<password>@<host name>/<database name>?reconnect=true<br/>
I needed to set the following variables.<br/>
DATABASE_URL<br/>
DB_PORT<br/>
DB_USERNAME<br/>
DB_PASSWORD<br/>
DB_HOST<br/>
DB_DATABASE ※This should be mysql2<br/>

Add these codes to production.rb file.<br/>
`config.assets.compile = true`<br/>
`config.assets.initialize_on_precompile=false`<br/>

### execute migration<br/>
`heroku run rails db:migrate RAILS_ENV=production`<br/>

## How to avoid blocked host error<br/>
I added this script in `config/environments/development.rb`<br/>
`config.hosts << "book-share-app-api.herokuapp.com"`<br/>

## Reference
Container Registry および Runtime (Docker デプロイ)<br/>
https://devcenter.heroku.com/ja/articles/container-registry-and-runtime<br/>
DockerでRailsの環境構築してHerokuへデプロイする<br/>
https://qiita.com/fuku_tech/items/dc6b568f7f34df10cae7<br/>
Herokuへのデプロイ方法【Heroku+Rails+MySQL】<br/>
https://qiita.com/murakami-mm/items/9587e21fc0ed57c803d0<br/>