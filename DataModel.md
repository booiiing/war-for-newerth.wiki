# Data model design
Here we will describe the entities that will conform the data model.

On the svn folder wiki/DataModel there is a Dia diagram with the preliminary model that you can download and modify.

The curren state of the model is



We will define the following entities

* Clan  
Defining a clan identified by the clan name and and tag. Might have other attributes in the future like personal clan webpage.

* Alliance  
Relationship between 0 or more Clan s

* User  
Each user of the system, registered by a login and a password. Each user will belong to a single Clan .

* Territory  
A territory on the map, defined by its shape (or some other geometry type) and the corresponding map name. Each territory belongs to one or none Clan .

* Match  
A fight for a territory. Each match will belong to two or more (only 2 in practice) Clan s, will have one or none Clan as winner (depending on the number of games per match, we have to specify this), and a roster of User s

---
Comment by project member 4k1r4.ru...@gmail.com, May 25, 2009  
wtf oO :D

---
Comment by project member xf3...@gmail.com, May 25, 2009  
that's more or like what or database will look :P at the start, it helps to see it drawn before coding it ^^

---
Comment by project member 4k1r4.ru...@gmail.com, May 25, 2009  
could you plz explain this to me? :) cant get the top part of the graph :)

---
Comment by project member 4k1r4.ru...@gmail.com, May 25, 2009  
btw in svn theres no wiki/...

---
Comment by project member xf3...@gmail.com, May 25, 2009  
it's on https://war-for-newerth.googlecode.com/svn/wiki/ or http://war-for-newerth.googlecode.com/svn/wiki/ for public access

---
Comment by project member 4k1r4.ru...@gmail.com, May 27, 2009  
Alliance - 2 or more clans. If Alliance != 2 then Alliance disband...

---
Comment by project member xf3...@gmail.com, May 27, 2009  
can't you be in an alliance alone?

the army of myself!

---
Comment by project member 4k1r4.ru...@gmail.com, May 28, 2009  
Nope, alliance is merge fo 2 or more clans. Clans us bunch of ppl. 1 man is... well actually very fast dead man :) So no clan of 1 man, 2 or more. No alliance of 1 clan, 2 or more. This way actually we can get 4 ppl to fight :)