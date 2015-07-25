# Rules for the War

* Attack frequency  
Each clan can attack any territory with at least one side in common with a territory that they control, once per day. Each clan have only 1 round to defend/attack the ground but, they should have a chance to fight it back. We have to implement a comeback system that will allow to fight this territory abck within a hour.

* Simultaneous attacks  
A Clan with more than one territory under attack can defer a match as much as one week between matches at their will, or an undefined amount of time if both, the attacker and the defender agree. The system must provide a mechanism to allow this communications between clans.

* Match deadline  
Once a match is scheduled, any team must notify its absence at least two hours before the match. Failing to do this implies a free victory for the other team. The system must provide an automatic notification mechanism to remind clan managers to attend the match or notify their absence.

# Rules for each Battle

* time for matches  
 * minimum time (to allow teams to prepare for the match)  
Each match should be announced with enough time for both teams to prepare a roster (days?). This time starts to count after the attacked team recieves an attack notification.
 * maximum time  
The attacked team will be able delay the match for one week without agreement or for longer times if both clans agree. The system must provide a mechanism to allow clan managers to comunicate this decisions to other clans.

* map-choice  
A fixed map will be choosen based on the territory being attacked.

---

Fight schema: Idea for "last ground" fight. Original clansystem is good for the "regular" fights. But, in fight for territories clans should and will claim grounds that already belongs to another clans. In case of clan attacking another clan which have the last piece of grounds the fight shouldn't be so easy as fights before (1 map for CW). The attacking clan will have to attack the enemy on custom maps, and the CW will be 3 rounds. (that reminds me that we need a mapmakers) The idea here is 3 maps which represent a path to main SH on the last piece of ground. The first and second maps could be original, but the third one is mod in which the main point for attackers is to destroy the SH with lack of resources but with more advanced tech from begining of the round.Defenders should defend their base for some amount of time, like 30 minutes or destroying enemies.

Here we getting some different situations.

1. Attackers win all rounds - win.
1. Attackers wins first/second round + destroying SH - win
1. Attackers wins first/second round but kicked from SH - loose
1. Attackers loose both rounds but win SH - noone gets nothing.
1. Attackers loose 2 rounds loosing at SH - The kicked out of enemy grounds and loose the territory they were attacked from.
1. Attackers loose both fights and loosing their SH (that shouldn't be easy to defenders) - They loose the ground they attacked from + one of the territories near.

That's way it'll be harder to kick clans out of their grounds, but keep it still possible.

---
Comment by project member booii...@gmail.com, May 23, 2009  
@deadline: built-in clan-system already does that for us.

---
Comment by project member xf3...@gmail.com, May 24, 2009  
Nice, we have to ask merc if the built-in system can manage more than 2 clans on the same match (setting 4 matches at the same time/same server, for a 2v2) if not, alliances will be more a player lending from one clan to another or non-agression agreements.

On the number of matches per cw, you are right, 4 might be too much (like 2.5 or 3 hours of play), 2 should be enough. One on each side of the same map, maybe?

---
Comment by project member 4k1r4.ru...@gmail.com, May 24, 2009  
Added comments, check out ^

---
Comment by project member booii...@gmail.com, May 24, 2009  
@more clans in one match: not possible with the current system

@alliances: they are nothing more than an agreement to attack each other. no help whatsoever (KISS - keep it simple, stupid)

@number of rounds: again: KISS. internal clanmatch-system has one round per match and we should not burden players to set up several matches for one territory. also, horde/human-stats are easier to track with one round only.

---
Comment by project member xf3...@gmail.com, May 24, 2009  
@alliances: this would limit the maps that can effectively be played, xroads, bunker, willow and other big maps are terrible to play on 5v5 or even 7v7 and now is dificult to get together 7 clanmates of any clan, i though that alliances in form of lended players of a clan playing for another could ease this out, allowing 11v11 or more on these bigger maps, but it's true, we should stick to the simplest case (maybe using only smaller maps) for starters and iterate over this if it works and we get enough players.

@number of rounds / comeback system: it can be a litle unfair play a territory on a single fight, but again, it would be a matter of seeing how it works first and changing it later if the players dont feel confortable with it.

@comment on attack freq. This was intended as somewhat attack spam control. Imagine that you own a single territory and you attack on the same day all the others that you can, it can be tweakable ^^

@Simultaneous attacks. Given the current activity of cw's the idea is to keep it easy for clans to gather their members and make a roster, if you have to play 4 matches on the same week, chances are that most of your clanmates woldnt be able to attend some of them even if they wanted to (we all have a real life). The idea is that if your clan has more than a match on the same week, your clan would have the right to move the rest of the matches forward on the schedule.

@match deadline: the idea was like an email notification to clan managers or something unharmful, again, real life can make you forget about a cw scheduled and you should have the chance to norify that you wont attend

@maximum time: it can't be as a real war, it wont be fun if it's just RISK, you should give the contenders the chance to gather a roster, and you know how difficult is to get people together

@map choice: I thought that in the map each territory represented an in-game map, so if your clan is fighting to control Morning, you should be playing on "morning"

Let's try to keep the comments on the comments section, please :P it would be easier to read the rules

---
Comment by project member booii...@gmail.com, May 24, 2009  
@number of players: official matches are 9v9, maybe additional options will be added, but i doubt that

@notifier: cool idea, but then i would send it one day in advance, not only half an hour ;)

@map-choice: this can be discussed. however, the current clan-war-system provides the option to suggest 3 maps to the challenged clan and that clan decides between the maps. it's probably broken enough that you can suggest the same map 3 times, though ... the system should allow both options: maps linked to territories and random maps played for each territory - whichever the players like more will be used in the end.

---
Comment by project member 4k1r4.ru...@gmail.com, May 25, 2009  
@mapcontrol/mapchoise We have too few maps to fight only for them (yes i know the list is kinda huge but, is still not enough) @notifier: yeah sending by email might be good but, isn't better to leave it to clans? before our CW with HARD I sent mails to everyclan member, brought 11ppl to play (9 ingame +2 spare) and made roster... erm... It's not so hard!

@number-of-players 9... yet... as it in curent clansystem. Maybe we'll have options to choose but not yet. f1x are you officer in your clan? if you are login as clan admin and chalenge ELAV to CW (i'll refuse the invitation) so you'll understand how it works now.

@alliances/simu-attck/etc - lets follow KISS now, we need some basis to work on, this stuff will come later (imo)

---
Comment by project member xf3...@gmail.com, May 27, 2009  
Osleg, I'm going to delete the comments on the wiki, I can restore them if you want, but they belong here rather than there ^^

---
Comment by project member xf3...@gmail.com, Jun 1, 2009  
@Fight schema: I still dont see the thing, you actually don't fight for a territory in a map, but you choose the map where you are going to fight? I like it more the first way, seems like getting an anoying map will grant your clan some more time "alive". On the other hand is cool that a clan couldn't kick another clan as easy as winning a single round, but the custom biased map looks like a dificul acievement (actually, getting a mapper and placing the map on an official server so stats of the match get recorded :/ ). How about letting the defender choose 2 aditional maps, play 3 rounds, and the attacker has to win all of them to kick the defending from the leage, winning 1/3 grants your team the attacked territory, wich will make very dificult to kick a team out, actually

---
Comment by project member booii...@gmail.com, Jun 3, 2009  
you should really get in touch with the existing matchmaking-system. the intention is to use that one and modify it to the least amount possible.

---
Comment by project member xf3...@gmail.com, Jun 3, 2009  
ok, i'll ask someone in frogs to give me in-depth information on it

---
Comment by project member 4k1r4.ru...@gmail.com, Jun 5, 2009  
http://forums.savage2.com/showthread.php?t=17479

hmmm.... did I saw this ^ idea a little bit earlier in this post? Oo

---
Comment by project member xf3...@gmail.com, Jun 6, 2009  
I think so, can we talk to ER?

---
Comment by david.to...@gmail.com, Jun 24, 2009  
Idea : Each clan starts with an X ammount of troops, after a match depending on deaths the number of troops will be updated according to deaths in match (or maybe set a fixed number depending on win/loss only). After gaining a territory a Z number of troops will have to stay on a territory to maintain it, there will be also a minimum number of troops in a territory to attack, or maybe allow to risk in a match with less players than enemie team. After a ammount of time holding a territory this clan gets reinforcements on that territory.

(yes its kind a based on risk ><) MOre ideas=?

---
Comment by project member xf3...@gmail.com, Jun 24, 2009  
Hey, wellcome ^^

I like the idea of troop consuming battles, but using them as in risk could lead to more strategy (auto-winning territories) and less cws. I'd use it more as a attack spamming prevention, let me explain:

Each territory could have a "minimum troups required" condition, so a clan with less troups than that cannot attack it, when you do it, you consume all or part of those troops in the battle. Each territory owned by a clan could generate some troops per day for that clan (can be a form of territory value) so as long as you have one territory you'll just have to wait a couple of days to attack another one.

In this way you only use $RESOURCE to attack a territory, preventing a clan to attack all their neighboring territories nonstop, but you can allways defend your territories, at a troop cost too, so you can corner an almost dead clan until it gets eliminated (quicker league ending).