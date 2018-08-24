# Introduction
Here you find a detailed page of all the commands the bot is available to execute. 

A command starts with a token, the token on this bot is `!`. Your message must start with this token, or the bot will not be called.

In the command section you will see `< >`, these indicate a parameter name. If the parameter name starts with a `+`, this means the parameter is required for a successful completion of the command.

* This is an required parameter: `<+required>`
* This is an optional parameter: `<optional>`

_Required commands will always come first._

## Commands
`!gametime` = Shows the gametime (in UTC)

## Future Commands 
_(for version 1.0)_

`!Host <+boss> <+date> <+time> <limit>` = Creates a session on the set date and time. The user that typed this command is registered as host. It's possible to set a limit on how many people can join. If the limit is reached, no other person can join.

`!Join <+boss> <role> <date> <time>` = Lets a player join the session based on the time and date. If no time and date is specified, the bot will look for the closest session in the near future. If there is none, the bot will notify the user. If no role is specified, the user will be assigned as dps.


`!Leave <+boss> <date> <time>` = Lets a player leave the session based on the time and date. If no time and date is specified, the bot will look for the closest session in time and let the user leave. If the user is not in a session, then the bot will notify this.


