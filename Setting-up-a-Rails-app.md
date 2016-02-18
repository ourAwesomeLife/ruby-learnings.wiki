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
If not working, try `rake db:drop db:create db:migrate` or `rake db:schema:load`  

```
git co -b <new_branch_name>
git branch
git status
git add .
git commit -m "New feature"
git push origin <new_branch_name>
git co master
git merge <new_branch_name>
git push
```

task/  
feature/  
fix/  

To delete a local branch
`git branch -d the_local_branch`
To remove a remote branch (if you know what you are doing!)
`git push origin :the_remote_branch`
`git push origin --delete branch-name`