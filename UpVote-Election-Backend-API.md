# Graph Model

## Overview

A DAO can have an upvote election, which can be in one of 3 states - upcoming, ongoing, previous

All elections (historic) can be found with the edge "election"

When there is an upcoming election, members can sign up for it by signing up for the "Delegate" badge. 

All members with delegate badge participate in the start round of the upcoming election.

Winners are given either chief delegate badges (1 - 10) or a head delegate badge (1)

## Election Model

An election has rounds - start round, current round

And these fields
- seed
- start date
- end date
- duration - how long until the next election, e.g. 13 weeks
- status (finished or not)

## Election Round

Election round has groups - 3 - N groups

- start date
- end date

Winners of each group advance to the next

## Election Group

Election group has between 4 and 6 members

Members vote for a winner

- winner

## Last round

In the last round, defined by there being 11 or fewer members, the system randomly chooses a head delegate. 

Then assigns chief delegate badges to all chief delegate members, and head delegate badge to the head delegate. 

These badges expire in the duration of the election, meaning, if the election has a 13 week duration these badges will expire in 13 weeks. 

## Diagrams

### An Upvote Election

![image](https://github.com/hypha-dao/dao-contracts/assets/65412/085cc158-87c3-486e-9f5f-7fc4729ddd9a)


### Edges for querying

![image](https://github.com/hypha-dao/dao-contracts/assets/65412/879763f3-62cf-4ddd-ac65-4495a1a86c0b)

### Badges

![image](https://github.com/hypha-dao/dao-contracts/assets/65412/4a5f31ed-074d-480b-9e63-498c33ef7d29)

