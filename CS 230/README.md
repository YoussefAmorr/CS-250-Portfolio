# CS 230 | Draw It or Lose It

[Read the software design document (PDF)](CS230-Software-Design.pdf)

## The client and the game

The Gaming Room wanted to bring its Android game, *Draw It or Lose It*, to desktop and mobile browsers. Teams compete over four one-minute rounds, guessing what a drawing shows as it gradually appears. The web version needed to support thousands of players across multiple games, prevent duplicate registrations, and give everyone the same amount of time to play.

## What I documented well

I think my strongest work was explaining what would happen when the game grew beyond one server. In the Java prototype, a single `GameService` keeps track of games in memory. If two servers each have their own copy, both could accept the same team name at the same time. I used that example to explain why I recommended a shared PostgreSQL database with a unique constraint on the game ID and team name. I also flagged a question for the client. Should teams in different games be allowed to use the same name?

## How the design helped me code

Working through the class diagram helped me decide where each check belonged. A game has teams, and a team has players. That gave me a straightforward way to write `Game.addTeam()` and `Team.addPlayer()`. Each method searches its own collection and returns the existing entry if it finds a duplicate. I could work through those rules in Java before worrying about how a browser would display the roster.

## What I would revise

I would revisit the System Architecture View. I left it brief in the first project, but the final recommendations give me enough detail to draw how the pieces fit together. I would add a sequence diagram that follows a guess from a phone to the server, through the database, and back to both teams. I would also show what happens if the phone loses its connection and sends the same guess twice.

## Designing for players

I kept coming back to a question about fairness. If a player switches from Wi-Fi to cellular data halfway through a round, how much time should be left when they reconnect? I proposed having the server set the deadline and sending the player the current round state when they return. That way, the player can rejoin and see how much time everyone else has left. Thinking through the player's experience helped me see how a connection problem could affect the outcome for every team.

## How I would approach a similar project

I started with the rules of the game, mapped them to Java classes, and compared hosting options against the client's needs. Next time, I would walk through a sample round with the client and turn the tricky moments into acceptance tests. For example, I would simulate a lost connection right after a correct guess and verify that both teams see the same score and the points count only once.
