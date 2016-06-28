Currently have

    Game
      gameId:     WorldCup2018:42
      projectId:  WorldCup2018
      gameNumber: 42

    GameTeam
      gameTeamId: WorldCup2018:42:1
      gameId:     WorldCup2018:42
      projectId:  WorldCup2018
      gameNumber: 42
      teamSlot:   1 # 1 = Home, 2 = Away

Would like to get rid of GameId and GameTeamId as they are redundant.

1. Verify that foreign key cascade operations will allow updating the game numbers as well as deleting in a clean fashion.
2. Verify mysql supports WHERE (projectId,gameNumber) IN ((x,y),(x,z))

Absolutely need the ability to easily use composite keys in IN clauses.

3. Hack Doctrine DBAL to provided composite key IN clauses.  This will be messy but it should work.

4. Make GameId GameTeamId classes with toString methods to support arrays and maybe even parsing if ever needed.  Almost like domain driven design.

The end result should be a bit better database design.  Is it worth it?

Really need to map out a complete database schema and see what other problems crop up.
