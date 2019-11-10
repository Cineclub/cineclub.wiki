# Basic description

A group of friends (**_users_**), which can comprise as few as two persons, registers individually in the application, and forms a **_team_**. Their goal is to start watching more _movies_. They define the fixed _period of each round_ (`team.round_duration`) for their team, which means that, after defining who will be the first to _pick a movie the rest of the team must see_ and he or she choosing the movie they want, the clock starts ticking until the deadline. At that point, ideally, all of them would have seen the chosen movie and, by some _criteria of order_ (could be alphabetically by name or surname), the next one on the list will pick a new movie to be seen by the rest of the team in the next round. In the meanwhile, there is a place for _rating_ and posting _commentaries_ about the watched films.

A round has a duration of `created_at(r id=2)`-`created_at(r id=1)` and finishes when the next one begins.

# Data model

## List of entity sets on the application

* user
* team
* round
* rating
* comment
* movie
* director

## Sample schema

> **Bold** attributes are required.

### Country

* **name**
* **code**

### User

* **email**
* **first_name**
* last_name
* country_id
* birthdate

### Director

* **name**
* country_id

### Movie

* **title**
* **year**
* **country_id**
* **directors**


### Team

* **name**
* **round_duration**

### Round

* **created_at** (represents the beginning of the round)
* **movie_id**
* **membership_id** (user and team) as: picker of the film

### Viewings

* **user_id** (the user who "registered" this viewing of the film in the context of a round)
* **round_id** (the round for which this viewing is being registered)
* rating

### Comments

* **viewing_id**

## Associations

### Users and Teams

* a `User` `has_many :teams, through :membership`
* a `Team` `has_many :users, through :membership`
* a `Membership` `belongs_to :user` and `belongs_to :team`
* a `Round` `belongs_to :movie` and `belongs_to :membership` (as "picker of the movie")
* a `Viewing` `belongs_to :user` and `belongs_to :round` and `has_many :comments`
* a `Comment` `belongs_to :viewing`