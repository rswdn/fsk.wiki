# Welcome to FSK

![](https://media.sproutsocial.com/uploads/2018/10/Fantasy-Sports.svg)

1. [What is FSK](#what)
2. [Getting Started](#installing)
3. [Further Installs](#further)
4. [Setting Up](#setup)
5. [Adding Tables](#addingtables)
6. [Adding bot token](#token)
7. [Populating Player Table](#players)
8. [Running the bot](#running)


# What is FSK?<a name="what"></a>
FSK(Fantasy Sidekick) is the core for a discord bot that displays data provide by the Sleeper API. Once installed it is an easy to use way of displaying stats from you league on discord. FSK is a self-hosted bot, meaning you will need to maintain your own instance.

FSK can be used under any Discord bot name you want, just simple add the bot token to the .env file and the bot will handle the rest.

# Getting started<a name="installing"></a>

This setup assumes you already have the bot & token setup on discord, if not please refer to this document on how to setup a bot

[Discord bot setup](https://www.digitaltrends.com/gaming/how-to-make-a-discord-bot/)

## Installing from git
 ``` git clone https://github.com/RyanSowden/fsk ```

## Installing the required packages

Once installed, you need to install the packages that are required to be able to run the bot:

``` pip install -r requirements.txt ```

You will also need to install one more package, the sleeper wrapper that the bot uses:

``` git clone https://github.com/RyanSowden/sleeper-api-wrapper ```

# Further installs<a name="further"></a>

FSK uses Postgresql as the database engine, if you want to use your own engine feel free to modify the db_connect file.

If you would like to use the default code then you will need to install Postgres by following the below method:

[Installing Postgres Linux](https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart)

# Setting up<a name="setup"></a>

Next step is to edit a couple of the database files to match the database you setup in the previous step:

``` cd fsk ```

You will then need to use a command line txt editor, this tutorial will be using VIM but there are a number of them out there:

``` vi db_connect.py ```

You will then need to change the following 

``` user - this is your PostgreSQL username. 
 password - this is your PostgreSQL password.
 host - you should probably leave this if using a self hosted server, otherwise you will need to find the IP address of the server. 
 port - this should be left alone as it is the default port for Postgres 
database - this is the database that you created, the fault is 'FSK' 
```

You can then save and close the file:
``` :wq ```

You will need to also change the db_connect.py file inside the 'data' file.

# Adding the tables<a name="addingtables"></a> 

To setup the tables you will need to change into the 'data' directory:

``` cd data ```

You then want to run the following commands:

``` python3 create_league_table.py ```
``` python3 create_player_table.py ```

After running each command you should receive a "Table successfully created" message, if not please make sure you followed the installation guide.

# Adding bot token<a name="token"></a>

To add the bot token, you first want to get your bot token off discord, you the want to enter the following command:

``` vi .env ```

From there you want to paste your bot token and put the following prefix before it:

``` DISOCRD_TOKEN ```

# Populating Player Table<a name="player">

Now that you have both the tables setup, you need to add the 'Sleeper_Player_Name.csv' to the database. To do this simply run:

``` python3 add_entries.py ```

# Running the bot<a name="running"></a>

At this point you are ready to run the bot, to start the bot first make sure you are in the main directory and run:

``` python3 bot.py ```

If all went well you should receive a successfully connection bot message.







 





 
