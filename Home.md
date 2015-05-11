Welcome to the BustAim Wiki!

BustAim is an feature rich include which tries to detect players with aimbots.It by itself cannot be for sure if the player is using aimbot.It is designed to trigger warnings and provide administrators with vital information about the suspect.BustAim tries its level best to detect players who are using aimbots.This include while detecting players for aimbots sometimes also detects some miscellaneous hacks such AFK Ghost(Randomly Aimed Shots) or modified weapon.dat(Out Of Weapon Range Shots).

##Features

* Efficient
* Lot of Configurable Options
* Detects the teleport caused by proaim
* Reports if a player is aiming in the wrong direction and the bullets still hit
* Reports a player if he shoots another player who is outside the shooting weapon's maximum range
* Checks if a player shoots a player who is behind him
* Keeps a count of number of warnings that were issued
* Provides functions to profile player shots
* Takes care of packet loss,high ping,players surfing on vehicles,players in vehicle and much more before suspecting a player for aimbot

##How does it work?
When a player shoots, the OnPlayerWeaponShot callback is called.The include checks if the players involved(shooter and the victim) are NPCs or if any of the two(or both) is in some vehicle or if any of them is surfing(or both) or if someone(or both) has a packet loss percentage over the maximum allowed limit or if the shooter was using a weapon which has been blacklisted from aimbot checks or if any of the player has a very high ping.It skips the aimbot checks if any of these turn out to be true.First it checks if the victim was moving and then increments the continuous shots fired count if so.Then it checks if the shot was fired within the maximum range of the weapon if not so it increments a counter.Now the check is for proaim where server compares the distances between the two players,victim's position and the location where the bullet hit using the information provided by GetPlayerLastShotVectors and keeps a track of number of times it suspects for proaim.Another check is done here to see if the player shot a player who was behind him which is also kind of teleport usually caused by proaim.Lastly it checks if the shooter was aiming at the victim when the bullet hit.If he wasn't aiming then it increments another counter which keeps a the number of times these randomly aimed shots happen.If any of these counters exceed the their respective limits then OnPlayerSuspectedForAimbot is called. 
