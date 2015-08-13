This is a step-by-step guide to set up your own "Envelope Fundraiser".
===

***

## Setting up the app
#### 1. Download the repo and open the directory in a terminal window

#### 2. Download all the gems you need
`$ bundle install`

***

## Creating database

#### 1. Create a PostgreSQL database
If you do not already have a PostgreSQL server running, I recommend downloading [Postgres.app](http://postgresapp.com/) (Mac only). Postgres.app comes with some command line tools you can read about in their documentation. What we need is `$ createdb`.  
  
In `database.rb` you will see where a database is named 'mydb' (on line 8). You can change that to whatever you want.  
  
Run `$createdb mydb`, replacing 'mydb' with whatever you choose to call your database. It doesn't really matter so long as you can recall it if you need to down the road.

#### 2. Seed the database
Open Interactive Ruby (IRB)  
`$ irb`  
Require `app.rb`  
`$ require './app.rb'`  
Seed the database
`$ Database.seed_data`
That's it. You can quit IRB by typing `quit` and pressing enter.

***

## Run the app locally
#### 1. Use the shotgun gem to run the app
`$ shotgun app.rb`
##### 2. Browse to [port 9393](http://localhost:9393) on your machine and you will see the app.

***

## Setting up proper keys

***

## Deploying to Heroku