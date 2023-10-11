# Graph Model

## Overview

A DAO can have an upvote election, which can be in one of 3 states - upcoming, ongoing, previous

All elections (historic) can be found with the edge "election"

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

