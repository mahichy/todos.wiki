
**PROBLEM**
### rake db:migrate
### rake aborted!
ActiveRecord::NoDatabaseError: FATAL:  database "todos" does not exist


Caused by:
PG::ConnectionBad: FATAL:  database "todos" does not exist

(See full trace by running task with --trace)

## Solution 
### rake db:reset
### rake db:drop
### rake db:create
### rake db:migrate


### **PROBLEM_02**
rspec .\spec\features\user_creates_todo_spec.rb
Migrations are pending. To resolve this issue, run:

        bin/rails db:migrate RAILS_ENV=test
No examples found.

### Solution:
rails db:migrate RAILS_ENV=test


### PROBLEM_03

C:\Users\Mahi Chowdhury\Desktop\mahi\todo_test>rake
rake aborted!
NoMethodError: undefined method `last_comment' for #<Rake::Application:0x00000000050c0e90>
C:/Users/Mahi Chowdhury/Desktop/mahi/todo_test/Rakefile:6:in `<top (required)>'
(See full trace by running task with --trace)
