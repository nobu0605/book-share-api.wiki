## I removed comment out
config/application.rb<br/>
`require "sprockets/railtie”`<br/>
https://qiita.com/_y_s_k_w/items/5f42a4f66de5c3d07fe6

## I made this library version down
Gemfile.lock<br/>
`sprockets (3.7.2)`<br/>
https://qiita.com/sasakura_870/items/106484f88c857bd9563e

## Edit production.rb file
config/environments/production.rb<br/>
`config.require_master_key = true`<br/>

## Set up RAILS_MASTER_KEY and SECRET_KEY_BASE on Heroku environment variables
https://qiita.com/NaokiIshimura/items/2a179f2ab910992c4d39#%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0rails_master_key<br/>

## create master key ※I'm not sure whether this is needed or not.
` heroku run -a your_app_name -e EDITOR=vim rails credentials:edit`<br/>
https://teratail.com/questions/237947

## Reference
https://qiita.com/NaokiIshimura/items/2a179f2ab910992c4d39