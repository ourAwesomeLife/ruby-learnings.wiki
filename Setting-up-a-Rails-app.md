`rails new_app_name -d postgresql`  
Edit the config/database.yml file  
Edit Gemfile  
`bundle install`  
`rake db:create`  

```
git init  
git add .  
git commit -m "Initial commit"  
git remote add origin git@github.com:jbunny13/the_petite_life.git  
git push -u origin master  
```

`rails g scaffold Model name:string category:string description:text`  
`rake db:migrate`  
If not working, try `rake db:drop db:create db:migrate`  

