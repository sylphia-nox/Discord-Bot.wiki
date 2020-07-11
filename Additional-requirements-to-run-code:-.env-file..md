# The .env file
The bot code uses a variety of environment variable to store sensitive information as well as channel, role, and user codes.
This is where you will store your bot token as well as your DB information.  
## Create the file
Create a text file in the same location as the main bot code and call it .env  Replace each `<value>` with the correct value.  Do not keep the `<>`.

```sh
# .env

DB_HOST = "<DB Host>"
DB_USER = "<DB User>"
DB_PASSWD = "<passord>"
DATABASE = "<DB name>"

BOT_TOKEN = <bot token>
SERVER_TOKEN = '<server name>'

SUN_CHAN_CODE = <channel code>
RAID_CHAN_CODE = <channel code>
TEST_RAID_CHAN = <channel code>
ADMIN_ROLE_CODE = <role code>
BOT_ADMIN_CODE = <user code>
```
## Variable information
- DB_HOST: the host name for the machine hosting your MySQL database, recommend using FQDN or IP but just machine name can work.
- DB_USER: the user for accessing your MySQL DB
- DB_PASSWD: the password for your DB_USER
- DATABASE: the name of your MySQL DB

- BOT_TOKEN: the token for your bot
- SERVER_TOKEN: the exact name of your Discord server

- SUN_CHAN_CODE: this channel is used for information messages from Sundance about itself
- RAID_CHAN_CODE: channel in which to post raid posts
- TEST_RAID_CHAN: secondary channel that can be used in testing since the code pings `@here` whenever it creates a raid post
- ADMIN_ROLE_CODE: role code for users that will have access to admin commands
- BOT_ADMIN_CODE: user code to send error messages to



