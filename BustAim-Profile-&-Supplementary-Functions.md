## Player Profile Functions

### GetPlayerWeaponProfile
Gets a player's weapon profile

**Definition:**BustAim::GetPlayerWeaponProfile(playerid,weaponid,&allshots,&hitshots,&max_cont_shots,&out_of_range_warns,&random_aim_warns,&proaim_tele_warns,&backward_shot_warns)

**Parameters:**
* playerid is the playerid whose profile is needed
* weaponid is the id of the weapon.Player has a profile for each weapon.
* allshots is the number of shots the player fired since the last profile reset
* hitshots is the number of shots that has hit players since the last profile reset
* max_cont_shots is the number of shots that were fired which hit a moving player continuously.This gives the player's best record of the given weapon id.
* out_of_range_warns is the Out Of Range Warnings that were issued for the player with the given weapon
* random_aim_warns is the number of times the player was detected for randomly aimed shots with the given weapon
* proaim_tele_warns  is the number of times the player was detected for proaim teleport warnings with the given weapon
* backward_shot_warns is then number of times the player was detected for backward shots with the given weapon

**Returns:**Returns 1 if an invalid weapon id is passed else returns 0

**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server

### ResetPlayerWeaponProfile
Resets a player's profile for a particular weapon

**Definition:**BustAim::ResetPlayerWeaponProfile(playerid,weaponid)

**Parameters:**
* playerid is the id of the player whose profile must be reset
* weaponid is the id of the weapon whose profile must be reset

**Returns:**Returns 1 if an invalid weapon id is passed else returns 0

**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server

### GetPlayerProfile
Gets a player's overall profile

**Definition:**BustAim::GetPlayerProfile(playerid,&shotsfired,&shotshit,&max_cont_shots,&out_of_range_warns,&random_aim_warns,&proaim_tele_warns,&backward_shot_warns)

**Parameters:**
* playerid is the playerid whose profile is needed
* allshots is the number of shots the player fired since the last profile reset
* hitshots is the number of shots that has hit players since the last profile reset
* max_cont_shots is the number of shots that were fired which hit a moving player continuously.This gives the player best record.
* out_of_range_warns is the Out Of Range Warnings that were issued for the player with all weapons
* random_aim_warns is the number of times the player was detected for randomly aimed shots with all weapons
* proaim_tele_warns  is the number of times the player was detected for proaim teleport warnings with all weapons
* backward_shot_warns is then number of times the player was detected for backward shots with with all weapons

**Returns:**Does not return any specific value

**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server

### ResetPlayerProfile
Resets all weapon profiles

**Definition:**BustAim::ResetPlayerProfile(playerid)

**Parameters:**
* playerid is the id of the player whose profile must be reset

**Returns:**Does not return any specific value

**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server

**Example Code showing how these functions can be used.**
```
COMMAND:profile(playerid,params[])
{
	new id;
    if(sscanf(params, "u",id))
	{
	    return SendClientMessage(playerid, 0xFF0000AA, "Usage:/profile [PlayerID/Name]");
	}
    new allshots,hitshots,max_cont_shots,out_of_range_warns,random_aim_warns,proaim_tele_warns,backward_shot_warns;
    BustAim::GetPlayerProfile(id,allshots,hitshots,max_cont_shots,out_of_range_warns,random_aim_warns,proaim_tele_warns,backward_shot_warns);
	new str[144],name[MAX_PLAYER_NAME];
	GetPlayerName(id,name,MAX_PLAYER_NAME);
	format(str,144,"BustAim Profile of %s(%d):Complete Profile:Stats of all weapons",name,id);
	SendClientMessage(playerid,COLOR_GREEN,str);
	format(str,144,"Fired:%d Hits:%d Hit(%%):%.2f MaxContinousShots:%d Bullets OutOfRangeWarns:%d RandomAimWarn:%d TeleportWarns:%d BackwardShotWarns:%d",allshots,hitshots,((hitshots*100.0)/allshots),max_cont_shots,out_of_range_warns,random_aim_warns,proaim_tele_warns,backward_shot_warns);
	SendClientMessage(playerid,COLOR_GREEN,str);
	return 1;
}
COMMAND:wprofile(playerid,params[])
{
    new id,wid;
    if(sscanf(params, "ui",id,wid))
	{
	    return SendClientMessage(playerid, 0xFF0000AA, "Usage:/wprofile [PlayerID/Name] [WeaponID]");
	}
    new allshots,hitshots,max_cont_shots,out_of_range_warns,random_aim_warns,proaim_tele_warns,backward_shot_warns;
    BustAim::GetPlayerWeaponProfile(playerid,wid,allshots,hitshots,max_cont_shots,out_of_range_warns,random_aim_warns,proaim_tele_warns,backward_shot_warns);
	new str[144],name[MAX_PLAYER_NAME],wname[32];
	GetPlayerName(id,name,MAX_PLAYER_NAME);
	GetWeaponName(wid,wname,32);
	format(str,144,"BustAim Weapon Profile of %s(%d):Stats of Weapon %s(%d)",name,id,wname,wid);
	SendClientMessage(playerid,COLOR_GREEN,str);
	format(str,144,"Fired:%d Hits:%d Hit(%%):%.2f MaxContinousShots:%d Bullets OutOfRangeWarns:%d RandomAimWarn:%d TeleportWarns:%d BackwardShotWarns:%d",allshots,hitshots,((hitshots*100.0)/allshots),max_cont_shots,out_of_range_warns,random_aim_warns,proaim_tele_warns,backward_shot_warns);
	SendClientMessage(playerid,COLOR_GREEN,str);
	return 1;
}
COMMAND:reset(playerid,params[])
{
    BustAim::ResetPlayerProfile(playerid);
    SendClientMessage(playerid,COLOR_GREEN,"Your profile has been reset for all weapons");
	return 1;
}
COMMAND:wreset(playerid,params[])
{
	new tmp;
	if(sscanf(params, "i",tmp))
	{
	    return SendClientMessage(playerid, 0xFF0000AA, "Usage:/wprofile [WeaponID]");
	}
    BustAim::ResetPlayerWeaponProfile(playerid,tmp);
    SendClientMessage(playerid,COLOR_GREEN,"Your weapon profile has been reset.");
	return 1;
}
```

## Supplementary Functions
### GetAimStats
Gets last recorded Aim Warning Stats

**Definition:**BustAim::GetAimStats(playerid,Float:arr[],sz = sizeof(arr))

**Parameters:**
* playerid is the id of the player whose warning stats are needed
* arr where the warning stats must be saved
* sz the sizeof arr

**Returns:**Does not return any specific value

**Remarks:**Every player is enclosed in a virtual sphere of radius BUSTAIM_PLAYER_SPHERE_RADIUS.This function gives the perpendicular distance between the line of shot and the victim.

Greater this value , higher is the probability of the player using aimbot.
Ideal range is around 2 GTA SA Units.

**See Also**:See OnPlayerSuspectedForAimbot Callback example to know how to use

### GetTeleportStats
Gets last recorded Teleport Warning Stats

**Definition:**BustAim::GetTeleportStats(playerid,Float:arr[],sz = sizeof(arr))

**Parameters:**
* playerid is the id of the player whose warning stats are needed
* arr where the warning stats must be saved
* sz the sizeof arr

**Returns:**Does not return any specific value

**Remarks:**Gives distance between the bullet hit position and the victim for the last few shots for which the warning was triggered

Greater this value , higher is the probability of the player using proaim.
Anything above 50, I would recommend a direct ban for proaim. The warning is triggered when this number turns out to be more than MAX_B2V_DEVIATION.

**See Also:**See OnPlayerSuspectedForAimbot Callback example to know how to use

### GetRangeStats
Gets last recorded Range Warning Stats

**Definition:**BustAim::GetRangeStats(playerid,Float:arr[],sz = sizeof(arr))

**Parameters:**
* playerid is the id of the player whose warning stats are needed
* arr where the warning stats must be saved
* sz the sizeof arr

**Returns:**Does not return any specific value

**Remarks:**Gives the distance between two players for last few shots for which Range Warning for triggered

**See Also:**See OnPlayerSuspectedForAimbot Callback example to know how to use

### GetNormalWeaponRange
Gives the normal firing range for the given weapon

**Definition:**BustAim::GetNormalWeaponRange(weaponid)

**Parameters:**
* weaponid of the weapon whose normal firing range is required

**Returns:**Does not return any specific value

### SetPlayerFlags 
Set the player flags

**Definition:**BustAim::SetPlayerFlags(playerid,flags)

**Parameters:**
* playerid is the id of the player whose flags must be set
* flags is the integer after setting the appropriate bits

**Returns:**Does not return any specific value

**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server

**List of all player flags:**
* CHECK_FOR_OUT_OF_RANGE_SHOTS - Check the player for out of range shots
* CHECK_FOR_PROAIM_TELEPORT - Check the player for proaim induced teleport
* CHECK_FOR_RANDOM_AIM_SHOTS - Check the player for random aim shots
* CHECK_FOR_BACKWARD_SHOTS - Check a player if he shoots a player who is behind him
* CHECK_FOR_CONTINOUS_SHOTS - Keep track of shots that continuously hit players
* IGNORE_PLAYER - Do not check the player for anything

**Returns:**Does not return any specific value 
**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server

To create a flag, you just have to simply create a variable first.The flags are interpreted by BustAim according to the bits that are set.

To set a bit, use the following code
```
new myflags = CHECK_FOR_OUT_OF_RANGE_SHOTS;
```

To set multiple bits, use the following code
```
new myflags = CHECK_FOR_OUT_OF_RANGE_SHOTS | CHECK_FOR_CONTINOUS_SHOTS;
```

### GetPlayerFlags
Returns the player flags

**Definition:**BustAim::GetPlayerFlags(playerid,&flags);

**Parameters:**
* playerid is the id of the player whose flags must be returned
* flags is the variable where the flags have to be copied to

**Returns:**Does not return any specific value

**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server

###ResetPlayerFlags
Set the player flags to default flags

**Definition:**BustAim::ResetPlayerFlags(playerid);
**Parameters:**
* playerid is the id of the player whose flags must be set to default
[/LIST]
**Returns:**Does not return any specific value

**Remarks:**No checks are done of playerid, passing an invalid playerid may crash the server