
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

