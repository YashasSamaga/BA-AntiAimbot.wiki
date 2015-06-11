## Administrator's Guide
BustAim is designed to work with online administrators.It is never safe to allow a server to ban a player based on warnings.There should be an administrator to confirm it.BustAim will only help administrators by providing warnings when it suspects of a player to be using aimbot.It also provides profiling functions which will give further information about the player.

There are 5 types of warnings currently supported out of which only 4 are genuine warnings.The Continous Shot warning is only to back up BustAim's claims since it is very likely that a player using an aimbot will be able to shoot bullets that hit a player continuously.

**What should you do when you receive a warning?**

When BustAim triggers a warning, it means that there is something unusual with the player for whom the warning was triggered.You have to immediately spectate the player and watch for signs for possible aimbot.Try checking if the player is desynced or is lagging heavily.If he is desynced or lagging heavily then kick the player.

A common mistake which administrators make is banning the player if the bullets deviate from their normal straight line path. Remember that bullets can deviate from the gun when a player shoots.This happens due to lagcomp and is NOT aimbot.Of course, if it happens when lagcomp is disabled then the player could be using an aimbot.

If the player who has been suspected has a ping above 200 or so then you might sometimes observe the player shooting another player backwards (even this happens due to lagcomp).This doesn't necessarily mean that he is using aimbot.Shooting a player who is behind him is possible using proaim.If you see a player shooting another player who is behind him or receive a Backward Shot warning, you should expect a proaim teleport warning within few seconds or minutes.Proaim teleport warnings are accurate.

Do not take action when you see a warning.Wait for some more time because if a player is really using an aimbot, then there is a high chance that the warnings will be triggered again.The warnings might as well get spammed.

Also note that BustAim doesn't detect all types of aimbots.It can detect only proaim and few other aimbots which trigger random aim warnings.It cannot detect Skin Aimbot and other similar aimbots.But the continous shots warning and the profiling functions will help you deal with those players.

**How to interpret WSTATS?**

Warning Stats, WSTATS, is a BustAim Feature which packs and sends some additional information about the warning which was triggered.

Range Stats gives you the distance b/w the shooter and the victim for the last 3 shots when the warning was triggered.You can ask your owner to add the normal range along with this warning so that you'll have something to compare with.

Teleport Stats gives you Bullet to Victim Distance.If a bullet hits a player then you would expect that the bullet's hit co-ordinates should coincide with the victim's position or at least be close to each other.But this is not true always.If a player uses proaim then this distance offset can range from 10 to even hundreds of units.When a player shoots another player using proaim, the victim is teleported in front of the shooters screen to shoot.So the bullet actually stops at the teleported position of the player.Using the bullet's stop position and comparing it with the victim's actual position we can find out if a player is using proaim.

Normal Bullet to Victim distances range from 0.1 to 0.5.If this distance turns out to be 10,50,100 then the player is using proaim.The higher the value, you can be more certain that the player is using proaim.

Aim Stats gives you how off the shooters aim was from the victim when he shot.To get an idea about what these numbers really mean, we'll see how these numbers are calculated.A virtual straight line (in direction in which the shooter is aiming) is drawn from the shooter's weapon and extends to infinity.The player is treated as a point whose co-ordinates are his position co-ordinates.The perpendicular distance from the line to the point is called aim offset.This distance is what is given by Aim Stats.Anything above 2 is not normal.The larger this value the more bad was the shooter's aim.

**How to use profile functions?**

If you owner is good then he will probably have installed commands to get profile information(example code has been given in this thread). There are two types of profiles, namely Weapon Profile and Overall Profile.These profiles contain information which are listed below:

* Number of shots fired by a player using a particular weapon
* Number of shots which hit another player
* Number of times player was detected for proaim
* Number of times the player was detected for random aim shots
* Number of times the player was detected for Out of range shots
* Number of times the player was detected for backward shots


Weapon Profile has the above information for a particular weapon.You can check the above information for a particular weapon only.

Overall Profile is the sum of Weapon Profiles.The total shots fired by all weapons, total shots that hit irrespective of which weapon was used, number of times specific warnings were detected irrespective of the weapon,etc are the information which comes with Overall Profile.