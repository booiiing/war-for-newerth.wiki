# Current state
There is a prelimiary version uploaded at http://xflx.gf-soft.net/ keep in mind that it's on its early stages of development and expect it to fail, be ugly or dont working at all.

# General design / examples
How the site should look?.

A savage 2 league site: http://www.coilonline.org/

The s2 clan site: http://www.savage2clans.com/

# Use cases / sections
Sections and what will they be used for.

# Content
Graphics, style examples and all the beautifull things.

savage2-fansite-kit: http://savage2.com/en/fansitekit.php

a map-generator (until we get a real map): http://greenfish.extra.hu/downloads.php

general purpose resources http://openclipart.org/

---
Comment by project member booii...@gmail.com, May 30, 2009  
i think we should use the fan-kit from s2games as a general start. this will help keeping the site matching the savage2-design and integrate it well :)

we should also use css for the layout, as much of a pain as it may be, it's still better than table layout.

---
Comment by project member xf3...@gmail.com, May 30, 2009  
@css of course, tables are a 20th century thing ;D

---
Comment by project member 4k1r4.ru...@gmail.com, May 31, 2009  
but i still like tables, it was much nicer :)

---
Comment by project member xf3...@gmail.com, Jun 4, 2009  
I will need to know the map size in pixels and it would be cool if you could find an image to use (with permission, under cc or any other free license)

I was thinking in something arround 500px wide, but i'll need to know for the markup design.

---
Comment by project member booii...@gmail.com, Jun 5, 2009  
just tell me the width. a friend of mine is making a map right now and it will probaly be high-res. so we can scale it down to whatever we want.

---
Comment by project member xf3...@gmail.com, Jun 5, 2009  
I've arranged the layout for the map to be arround 500x350px, but i can adapt it to be any size you want (if you find that to be smaller/bigger than you expected)

With a bit of luck, I'll upload the first pre-ultra-incomplete version so you can check the results and give me feedback on things to change

---
Comment by project member xf3...@gmail.com, Jun 5, 2009  
Anyway we can still have the high res version as master

---
Comment by project member xf3...@gmail.com, Jun 5, 2009  
Finally, i have deployed a prototype, don't expect anything facy nor functional, the foundations are there :D

http://xflx.gf-soft.net

What works User registration works (even as permissions are dissabled by now) Clan registration works Territory creation/edit works (sort of, i have to throw a couple of hours on it yet :S )

---
Comment by project member xf3...@gmail.com, Jun 5, 2009  
And.. it's for firefox/opera/safari now, i'll work out ie7 compatibility later

---
Comment by project member 4k1r4.ru...@gmail.com, Jun 5, 2009  
Heh, map editor a little bit buggy :)

---
Comment by project member xf3...@gmail.com, Jun 6, 2009  
it is a litle bit tricky to use, you have to click on the map to stop mooving a territory and save it for the changes to take place, i'm thinking in another way to do this.

You actually move territories center, so the blue dots shouldn't be too close to each other there will be 15 to 20 of them.

---
Comment by project member 4k1r4.ru...@gmail.com, Jun 6, 2009  
well it possible to place them one on another...

---
Comment by project member booii...@gmail.com, Jun 7, 2009  
looks awesome!

---
Comment by project member xf3...@gmail.com, Jun 11, 2009  
Just uploaded some updates. Fixed a couple of bugs on the map editor. The main page map is not a <canvas> object anymore, but a generated image that will be an imagemap soon to allow hovers, linkings and all the actions that the map will hold.

I had to wipe out the db, so clans, users and territories have to be created again, now each clan should choose a color to shade the map with it