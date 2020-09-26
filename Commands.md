## Commands
There is only one command: **/alonsoleagues**\
\
**Aliases available are:**\
/aleagues\
/league\
/leagues\
\
Some commands supports \<hide-output> argument to mute output when using a command correctly.\
This is useful if you want to add the command as a reward command for a minigame, this will prevent\
your console being spammed by messages like: "**You added 1000 points to AlonsoAliaga.**"\
\
**Example:** /alonsoleagues addpoints AlonsoAliaga 1000 true

## Sub commands
### /alonsoleagues stats
**Description:** Check your stats\
**Permission:** none

### /alonsoleagues stats \<player>
**Description:** Check player stats. (Online player only)\
**Permission:** alonsolevels.stats.others

### /alonsoleagues addpoints \<player> \<amount>
**Description:** Add points to player\
**Permission:** alonsolevels.admin

### /alonsoleagues addrandompoints \<player> \<min> \<max>
**Description:** Add random points to player\
**Permission:** alonsolevels.admin

### /alonsoleagues removepoints \<player> \<amount>
**Description:** Remove points from player\
**Permission:** alonsolevels.admin

### /alonsoleagues setpoints \<player> \<points>
**Description:** Set points for player.\
**Permission:** alonsolevels.admin

### /alonsoleagues setleague \<player> \<league-identifier>
**Description:** Set league for player. Null to reset to No Ranked\
**Permission:** alonsolevels.admin

### /alonsoleagues resetdata \<player>
**Description:** Reset data for player. (Online player only - Console only)\
**Permission:** alonsolevels.admin

### /alonsoleagues reload
**Description:** Reload configuration and some checks. (Restart recommended)\
**Permission:** alonsolevels.admin