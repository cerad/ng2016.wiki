    Game

    GameTeam

    PoolTeam - different prefix is bothersome but still seems to work, might need Pool later
        projectId
        physicalTeamId
        registeredTeamId
        registeredTeamName
        points - soccerfest points

    GameOfficial
        physicalPersonId - for conflict detection
        registeredPersonId
        registeredPersonName

    GameEvent - goal scored, injury, sendoff, substitution, foul, shot

So far at least the 2016 design seems to work okay.  Will know for sure in a couple of weeks.

The GameEvent is new.  Use it to keep track of what actually happens during the game.  

    LocationSlot Reserved time slot for a particular field, may or may not make sense
