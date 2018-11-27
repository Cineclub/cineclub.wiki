# Basic description

A group of friends (_users_), which can comprise as few as two persons, registers individually in the application, and forms a _team_. Their goal is to start watching more movies. They define the fixed _period of each round_ for their team, which means that, after defining who will be the first to _pick a movie the rest of the team must see_ and he or she choosing the movie they want, the clock starts ticking until the deadline. At that point, ideally, all of them would have seen the chosen movie and, by some _criteria of order_ (could be alphabetically by name or surname), the next one on the list will pick a new movie to be seen by the rest of the team in the next round. In the meanwhile, there is a place for _rating_ and posting _commentaries_ about the watched films.

# Data model

## List of entity sets on the application

* user
* team
* round
* rating
* comment
* movie
* actor

### User

* name
* e-mail
* birthday

### Round

* created_at - represents the beginning of the round
* movie_id
* membership_id (user and team)

A round has a duration of `created_at(r id=2)`-`created_at(r id=1)`.

A round is finished when the next one begins.

### Team

* name
* round duration

### Users and Teams

* a `User` `has_many :teams, through :membership`
* a `Team` `has_many :teams, through :membership`
* a `Membership` `belongs_to :user` and `belongs_to :team`

# Use cases

## Main use cases

* A user registers a new account
* A user logs in with its credentials
* A user creates a team, filling the new team's details
* A user invites other users to his team, using the invitee's e-mail address
* A user begins the game
    * At this moment, the first round kicks off
* A user adds a movie to an ongoing round
* A user rates a movie of a round in which he participated

## Secondary use cases

* A user forgets and recovers the password
* A user changes the details of a team he belongs to
* A user changes its personal details (e-mail address, birthday...)
* A user deletes a team