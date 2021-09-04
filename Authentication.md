## Install libraries<br/>
Gemfile<br/>
gem 'devise'<br/>
gem 'devise_token_auth'<br/>
gem 'rack-cors'<br/>
<br/>
## Install devise<br/>
`rails g devise:install`<br/>
<br/>
`rails g devise_token_auth:install User auth`<br/>
<br/>
## Remove unnecessary columns or changes in the migration file.<br/>
In this case, I removed nickname column and changed name to username.<br/>
<br/>
## Migrate
`rails db:migrate`<br/>

## Edit devise_token_auth.rb
・uncomment and change true to false<br/>
config.change_headers_on_each_request = false<br/>

・uncomment<br/>
config.token_lifespan = 2.weeks<br/>

・uncomment<br/>
config.headers_names = {:'access-token' => 'access-token',<br/>
                        :'client' => 'client',<br/>
                        :'expiry' => 'expiry',<br/>
                        :'uid' => 'uid',<br/>
                        :'token-type' => 'token-type' }<br/>

## Edit application_controller.rb<br/>
class ApplicationController < ActionController::API<br/>
  include DeviseTokenAuth::Concerns::SetUserByToken<br/>
end<br/>

## Edit routes.rb<br/>
Add `api/auth/registrations`.<br/>

## Reference<br/>
https://qiita.com/mtoyopet/items/076b623ac72f4f83c5f6<br/>

## Authentication for controller
If you want to add authentication to a controller, you need to write `before_action :authenticate_api_user!`<br/>
https://qiita.com/tu-kun/items/38cb953df0d6c2c7167c

## Expose headers
https://qiita.com/minatatsu/items/2e29471e876f47b94d00