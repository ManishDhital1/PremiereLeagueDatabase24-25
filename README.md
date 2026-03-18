# Premier League SQL Database (2024–25 Season)

## Overview
This project designs and implements a relational SQL database
modelled on the English Premier League (2024/25 season).

The database includes clubs, players, managers, historical transfers,
and performance statistics. While the structure is realistic,
some statistics are hypothetical and used for learning purposes.

## Database Design
The database includes the following main tables:
- CLUBS
- CLUBS_STATS
- PLAYER
- PLAYER_STATS
- PLAYER_HISTORY
- MANAGER
- MANAGER_HISTORY

Primary and foreign keys are used to enforce referential integrity,
with appropriate cascade and restrict constraints.

## Key Features
- Fully normalised relational schema
- Use of primary keys, foreign keys, and composite keys
- Realistic football data modelling
- Player and manager history tracking
- Clear separation of entities and statistics

## Files
- premier_league_database.sql – full schema creation and data inserts

## Notes
This project was completed as part of a university SQL assessment.
Data is inspired by the Premier League but includes hypothetical values.
``
