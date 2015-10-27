Command Line

echo "# ruby-learnings" >> README.md
git init
git add README.md
git commit -m "First commit"
git remote add origin https://github.com/ourAwesomeLife/ruby-learnings.git
git push -u origin master

git commit -A
git commit -am "Message here"

git status
git push

git checkout master
git checkout -b new-branch-name



/////////////////////////////////////////////

rails server -b $IP -p $PORT

bundle exec rake test