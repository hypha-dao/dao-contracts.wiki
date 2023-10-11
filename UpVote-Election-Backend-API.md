# Graph Model

## Overview

A DAO can have an upvote election, which can be in one of 3 states - upcoming, ongoing, previous

All elections (historic) can be found with the edge "election"

When there is an upcoming election, members can sign up for it by signing up for the "Delegate" badge. 

All members with delegate badge participate in the start round of the upcoming election.

## Election Model

An election has rounds - start round, current round

And these fields
- seed
- start date
- end date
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

