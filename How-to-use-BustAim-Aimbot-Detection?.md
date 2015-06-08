#How to use BustAim Aimbot Detection?
BustAim provides a callback "OnPlayerSuspectedForAimbot" which is called when BustAim feels that the player has aimbot.BustAim will trigger the callback when any of the warnings which are listed below exceed their detection probes.

* WARNING_OUT_OF_RANGE_SHOT
* WARNING_RANDOM_AIM
* WARNING_BACKWARD_SHOT
* WARNING_CONTINOUS_SHOTS
* WARNING_PROAIM_TELEPORT

**WARNING_OUT_OF_RANGE_SHOT**
Every bullet weapon in GTA:SA has a maximum range within which the weapon can be fired.If the player somehow manages to shoot another player beyond this limit then this warning will be issued after it happens a couple of times.This can be due to player having custom weapon.dat or an aimbot or some other hack.

**WARNING_RANDOM_AIM**
If one wants to shoot another player, he has to first aim at the player.If the player doesn't aim at the player but still the bullets hit the victim, this warning is triggered.

**WARNING_BACKWARD_SHOT**
This warning is issued if a player shoots another player couple of times who is behind him.

**WARNING_CONTINOUS_SHOTS**
This warning is issued when each and every bullet shot by player hits another player who is moving.

**WARNING_PROAIM_TELEPORT**
This warning is raised if a player teleports a player and shoots.The teleport must happen a few times continuously before the warning is raised.

##OnPlayerSuspectedForAimbot
**Definition:**OnPlayerSuspectedForAimbot(playerid,hitid,weaponid,warnings)

**Description:**This callback is called whenever BustAim has warnings to be issued

**Parameters:**
* playerid is the player who is suspected to be using the hack
* hitid is the player who was affected
* weaponid is the weapon which the suspect used to cause damage
* warnings has bits which are turned on to indicate the warnings for which the callback was called

**Return:**Returning any non-zero number will disable the aimbot checks for the player.

####How to use the warnings parameter?
This parameter has bits turned on to indicate the warnings for which the callback was fired.

Every variable is essentially just a combination of bits where a particular arrangement of bits represents a particular number.Each bit of the warning parameter represents a warning.You have to check individual bits to know for which warnings the callback was called.This system is similar to keys and therefore you must check OnPlayerKeyStateChange wiki page at wiki.sa-mp.com if you have no idea about the bit testing.

If you wanted to know if the callback was called for RANDOM AIM then you need to use the following code
```
if(warnings & WARNING_RANDOM_AIM)
{
        //Random Aim
}
```

Do not use the following code to check warnings
```
if(warnings == WARNING_RANDOM_AIM)
{
        //Random Aim
}
```
This will only work when the callback was exclusively called for RANDOM AIM Warning.If more warnings are combined along with RANDOM AIM Warning then this check will fail.

To check for multiple warnings, just use the following code
```
if(warnings & WARNING_RANDOM_AIM && warnings & WARNING_PROAIM_TELEPORT)
{
      //Callback was triggered for both teleport as well as random aim
}
```

**Example Code:**
```
public OnPlayerSuspectedForAimbot(playerid,hitid,weaponid,warnings)
{
	new str[144],nme[MAX_PLAYER_NAME],wname[32],Float:Wstats[BUSTAIM_WSTATS_SHOTS];
	
	ids[playerid]++;
	GetPlayerName(playerid,nme,sizeof(nme));
	GetWeaponName(weaponid,wname,sizeof(wname));
	if(warnings & WARNING_OUT_OF_RANGE_SHOT)
	{
	    format(str,256,"[%d]%s(%d) fired shots from a distance greater than the %s's fire range(Normal Range:%f)",ids[playerid],nme,playerid,wname,BustAim::GetNormalWeaponRange(weaponid));
		SendClientMessageToAll(-1,str);
		BustAim::GetRangeStats(playerid,Wstats);
		format(str,256,"Shooter to Victim Distance(SA Units): 1)%f 2)%f 3)%f",Wstats[0],Wstats[1],Wstats[2]);
		SendClientMessageToAll(-1,str);
	}
	if(warnings & WARNING_PROAIM_TELEPORT)
	{
	    format(str,256,"[%d]%s(%d) is using proaim (Teleport Detected)",ids[playerid],nme,playerid);
		SendClientMessageToAll(-1,str);
		BustAim::GetTeleportStats(playerid,Wstats);
		format(str,256,"Bullet to Victim Distance(SA Units): 1)%f 2)%f 3)%f",Wstats[0],Wstats[1],Wstats[2]);
		SendClientMessageToAll(-1,str);
	}
	if(warnings & WARNING_RANDOM_AIM)
	{
	    format(str,256,"[%d]%s(%d) is suspected to be using aimbot(Hit with Random Aim with %s)",ids[playerid],nme,playerid,wname);
		SendClientMessageToAll(-1,str);
		BustAim::GetRandomAimStats(playerid,Wstats);
		format(str,256,"Random Aim Offsets: 1)%f 2)%f 3)%f",Wstats[0],Wstats[1],Wstats[2]);
		SendClientMessageToAll(-1,str);
	}
	if(warnings & WARNING_BACKWARD_SHOT)
	{
	    format(str,256,"[%d]%s(%d) shot a player behind him with %s.",ids[playerid],nme,playerid,wname);
		SendClientMessageToAll(-1,str);
	}
	if(warnings & WARNING_CONTINOUS_SHOTS)
	{
	    format(str,256,"[%d]%s(%d) has fired 10 shots continously with %s(%d)",ids[playerid],nme,playerid,wname,weaponid);
		SendClientMessageToAll(-1,str);
	}
	return 0;
}
```