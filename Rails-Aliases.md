```
## Rails shortcuts
alias be='bundle exec'                                                              # bundle exec
alias bi='bundle install'                                                           # bundle install
alias rc='bundle exec rails console'                                                # rails console
alias rs='bundle exec rails server'                                                 # rails server
alias dbc='bundle exec rake db:create'                                              # create db
alias dbct='RAILS_ENV=test bundle exec rake db:create'                              # create test db
alias dbsl='bundle exec rake db:structure:load'                                     # load db structure
alias dbslt='RAILS_ENV=test bundle exec rake db:structure:load'                     # load db structure in test env
alias dbm='bundle exec rake db:migrate'                                             # migrate db
alias dbm='bundle exec rake db:migrate'                                             # migrate db
alias dbmt='RAILS_ENV=test bundle exec rake db:migrate'                             # migrate test db
alias dbs='bundle exec rake db:seed'                                                # seeds db
alias dbr='be rake db:drop db:create db:migrate db:seed'                            # ALL THE THINGS!
alias makedbr='be rake db:drop db:create db:structure:load db:migrate db:seed'      # MAKE: ALL THE THINGS!
alias newdb='ddb && dbc && dbm && dbmt && dbs'                                      # drops & recreates db
alias ddb='bundle exec rake db:drop RAILS_ENV=development'                          # drops dev db
alias ddbt='bundle exec rake db:drop RAILS_ENV=test'                                # drops test db
alias rr='bundle exec rake routes'                                                  # show routes
alias rg='bundle exec rails generate'                                               # setup rails g ...
alias rgmi='bundle exec rails generate migration'                                   # generate new migration
alias rgmo='bundle exec rails generate model'                                       # generate new model
alias gsi='git submodule init'                                                      # grabs non-gem libs
alias gsu='git submodule update'                                                    # updates non-gem libs
alias cpsamples='for i in *.sample.yml; do cp "$i" "${i%.sample.yml}.yml"; done'    # copies all .sample.yml files to .yml
alias rsp='zeus rspec'                                                              # run rspec
alias zst='zeus start'                                                              # mind == blown