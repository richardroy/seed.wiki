# Seed

Seed is going to be a bot that runs within Slack. An admin user will be able to start tournaments and their workspaces users can sign themselves up, a draw will be generated and users will be notified of their challenger.

### Definitions
  
**Tournament**  
This is the main feature of the bot. Only a single tournament can be active at any time. It can have 1 to * rounds, depending on the number of users that sign up.  

**Draw**  
Draw refers to the way that the tournament was generated. Once a tournament is kicked off a draw is generated, this will be the sequence that the players will compete against each other.
  
**Round**  
A round refers to each layer of the tournament. Each player will have either a single set or a bye depending on where they ended up within the Draw.  
  
**Set**  
A set is played for each pair of players competiting within a round. At the end of the set on of the players will be a winner. Each set could consist of 1 or many games depening on the tournament rules. e.g. winner of a set could be decided by the best of 3 games.  

# Bot Functionality
### Post
This is when the bot initialises a message in a public Channel.
* Tournament Started. Gives the users a description of the tournament and the ability to signup by clicking a specific emoticon
* Tournament Kicked Off. This is when an admin has kicked off the tournament, the draw has been generated and is posted to the public Channel.
* Round Started. Each time a new round is initialised the bot will post to the public channel with the new draw. 
* Tournament Completed. Once a tournament has been resolved the bot will post the result to the channel
  
### Direct Message
#### To User
* On Signup. Your sent a confirmation that you have entered the draw
* On Round kicked off. You are sent a message on who your competitor is.
* Confirm Result. If your opponent logs your sets result, you get the chance to mark it as true or false.
* Confirm Result Denied. If you logged the result and your opponent disagrees, you will be notified that an admin now has to resolve the result

#### To admin
* Resolve Result. If one user logged the result of a set and the competitor denied the outcome, admin will be notified to mark the winner.

#### To bot
* Start Tournament. This will prompt the user for some information on the tournament. Once information is previewed and confirmed it will be posted to the public channel.
* Kickoff. After a tournament has been started there will be a period of time to allow users to signup for the tournament. You should give potential competitors time before kicking off the tournament. A kickoff will generate the draw and inform users who they are competing against.
* Status. prompting the bot for tournament status will return the number of competitors total, number of competitors left in the tournament, sets left in round, etc
* Resolve Round. A user can mark their set as complete, this will prompt their competitor to confirm the result.

### Icon Event
* Signup. On the start tournament post a default icon will be displayed. When a user clicks this they are nnow signed up into the tournament.
* Confirm Result. When a competitor logs the sets result you get the chance to mark it as true or false. Green Check or Red Cross
* Resolve Conflict. Admin will have to resolve a conflict when two competitors in a set disagree on the result.

### Comment
Each time a Set is confirmed resolved, the bot should post a comment on the latest Round Started post with the result.

# Tech
Seed will be a node web app using the express framework.

# Outstanding Questions
* How to store data for the bot?
* Do I need to host it?
* How to test with Multiple Slack Users?
* How to generate draw?
* Best way to display draw?
* How to release the bot to slack?
* What framework to use within NPM?

