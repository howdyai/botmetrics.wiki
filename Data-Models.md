Botmetrics uses Postgres as its main data store and here are the different models that it uses:

* [User](https://github.com/botmetrics/botmetrics/blob/master/app/models/user.rb): A User is a [Devise](https://github.com/platformatec/devise) backed model that deals with user authentication.
* [BotCollaborator](https://github.com/botmetrics/botmetrics/blob/master/app/models/bot_collaborator.rb): BotCollaborator is a join table used to form a relationship between a [Bot](https://github.com/botmetrics/botmetrics/blob/master/app/models/bot.rb) and a User. A user can invite other users as collaborators to view metrics on the same bot and each time that happens a new `BotCollaborator` entry is created. (A User `has_many` Bots `through` BotCollaborators).
* [Bot](https://github.com/botmetrics/botmetrics/blob/master/app/models/bot.rb): A Bot is the model that backs a new "bot project" that a user might create. If you have Facebook, Slack and Kik bots, you will create three separate bots for each.

