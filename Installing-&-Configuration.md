##Installing
To install BustAim, you need to first download the include and then paste it in the pawno/includes folder. To use the anti-aimbot, you need to include BustAim.inc and then add the following callback to your script.

```
public OnPlayerSuspectedForAimbot(playerid,hitid,weaponid,type)
```

## Configuration:
BustAim provides lot of configurable options. You must define the a configurable setting with an appropriate value before including the script or else the default value will be assumed. Note that it is not compulsory to define every option/setting.

Setting	| Default | Description
------- | ------- | -----------
BUSTAIM_MAX_PL_PERCENTAGE | 2.5 by default | If either the victim or the shooter has a Packet Loss Percentage above this limit then the checks are skipped.
BUSTAIM_MAX_PING | 400 by default | The checks are done only if the player has a ping lesser than this limit.
BUSTAIM_SKIP_WEAPON_IDS	| Minigun(38) by default | List of blacklisted weapons ids where each id is delimited by a comma.Checks won't be done if a player is using any weapon which has been blacklisted.
BUSTAIM_DEFAULT_PLAYER_FLAGS | Will perform all available checks on the player | Refer SetPlayerFlags for more information
BUSTAIM_MAX_CONTINOUS_SHOTS | 10 by default | Number of shots that must hit a player moving player continuously before BustAim issues a warning.
BUSTAIM_OUT_OF_RANGE_PROBES | 4 by default | How many times a player can shoot another player continuously who is out of the weapon's range.
BUSTAIM_PROAIM_TELEPORT_PROBES | 5 by default | Number of times a player can teleport another player to shoot before BustAim issues a warning.
MAX_B2V_DEVIATION | 20 SA Units | If the distance between the bullet hit position and the affected player is larger than this limit then it will be counted as a teleport
BUSTAIM_RANDOM_AIM_PROBES | 5 by default | Number of times a player can shoot without aiming before BustAim issues a warning.
MIN_DIST_FOR_AIM_CHECKS	| 10 SA Units | The players have to be MIN_DIST_FOR_AIM_CHECKS apart for Random Aim Checks to be done.
BUSTAIM_PLAYER_SPHERE_RADIUS | 3 SA Units | The radius of a virtual sphere around which if a player shoots is a valid shoot.
BUSTAIM_WSTATS_SHOTS | 3 | Number of shot information that must be stored before issuing a warning(WSTATS is supported only for Teleport,Aim and Range Warnings)
BUSTAIM_DISABLE_PROFILING | NOT DEFINED | Will disable shots profiling 
BUSTAIM_DISABLE_WSTATS | NOT DEFINED | Will disable shot information recording before issuing a warning(WSTATS is supported only for Teleport,Aim and Range Warnings)
BUSTAIM_IS_PAUSED_FUNCTION | NOT DEFINED | If you already have a AFK detection system, then set this define to the function name which tells if a player is AFK or not.

**Examples:**

```
#define BUSTAIM_IS_PAUSED_FUNCTION IsPlayerPaused //BustAim will pass the player id as argument
#define BUSTAIM_MAX_PING 500
#define BUSTAIM_SKIP_WEAPON_IDS 38,37,36

#include <BustAim>
```
Make sure that you define the settings before including BustAim.
