Post here anything that you think the application will need in form of an abstract description, a sketch (diagram or handrawn) or any reasonable way of clearly expressing your ideas, trying to avoid technical details. Long items like sketches or samples should be in a separate page with a link and optionally an description here.


## Functional requirements ##
Post here requirements about the working of the site. i.e.:
_The system must have a way to let the users register themselves_:.

  * user management:
    * registering accounts
    * changing details (password, etc)
    * deleting accounts
  * clan management:
    * "importing" a clan (script will check http://clan.savage2clans.com/roster.php and get all the members)
  * match management:
    * choosing a target to attack
    * hinting players on how to set up a match
    * getting the results of a match (merc might provide us xml-data)
  * alliance management:
    * founding alliances (needs a partner)
    * joinin alliances
    * leaving alliances (only one member -> dissolved)
  * war/map management:
    * possibility to view the map (public)
    * views:
      * clan-territories
      * territories of alliances
      * ? beast/human territories (based on which side the owning clan played in the battle for this territory)


---


## Non functional requirements ##
Post here any requirements that have nothing to do with the things that the system should do itself. i.e.:
_The system should recieve player stats and clan info from an official s2 source_ (think of anything that we can't implement ourselves like system conditions, client browser support, etc... but we will have to manage in some way)

  * we need an artist for the map (or maybe we get one from s2games?)
  * site-design/layout
  * connection to savage2-sites:
    * fetch results
    * fetch rosters
  * DetailedRules


---


## Things we require from S2Games ##

  * data of clan-match-results
    * also matches that have been canceled/forfeit/declined with details (to hand out automatic wins)
  * data of clan-members

---
Comment by project member 4k1r4.ru...@gmail.com, May 22, 2009  
# user management: (textext)

I still think we should use the existing playersDB. It's not like we need acces to spec features, its only we should recive correct GET.

About the beast/human side, if we'll devide `em they'll should play only their side or maybe the clan can still play both sides?

---
Comment by project member xf3...@gmail.com, May 22, 2009  
We could need our own logging system to store user data like email address and to store custom fields, i don't think s2 can give us that kind of information without breaking the tos

We will take from them all they can send us, but we will need at least to ask for (and store) at least that info for us

About the races, maybe we could leave it as it is played now, 4 games 2 with each race, so we can even have a draw and leave territories unocupied. We might be loosing a role playing element there, but i don't think it would be fair for a clan to play always the same race.

---
Comment by project member booii...@gmail.com, May 23, 2009  
@userdb: i doubt we get access to this, because we could harvest passwords that way.

@side-choice: clans should be able to play either side - challenged clan decides (as in current system)

@match-count: 4 matches for one territory is too much and too slow. keep it fast-paced, it will be more fun. but this belongs to DetailedRules :P

---
Comment by project member 4k1r4.ru...@gmail.com, May 24, 2009  
@userdb: ofcourse we won't have acces to udb, but we should use the verefication.

@fights/side choise: 1 fight for a map, like in real life...

@alliances - Even the last man in alliance should be able to leave it and dismiss an alliance.