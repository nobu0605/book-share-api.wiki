Install libraries<br/>
<br/>
Gemfile<br/>
gem 'devise'<br/>
gem 'devise_token_auth'<br/>
gem 'rack-cors'<br/>
<br/>
Install devise<br/>
`rails g devise:install`<br/>
<br/>
`rails g devise_token_auth:install User auth`<br/>
<br/>
Remove unnecessary columns or changes in the migration file.<br/>
In this case, I removed nickname column and changed name to username.<br/>
<br/>
`rails db:migrate`<br/>

If you want to add authentication to a controller, you need to write `before_action :authenticate_api_user!`<br/>
https://qiita.com/tu-kun/items/38cb953df0d6c2c7167c