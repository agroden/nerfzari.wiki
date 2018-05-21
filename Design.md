# Nerfzari Design
These are design notes for Nerfzari. Currently still a work in progress, this is just documenting design ideas, libraries, and methods so that they are all present in one place. Eventually, when we roll to a cleaner product, this will zero in on truth... hopefully well written truth.

## Nerfzari server
Nerfzari server is a [Paramiko](http://docs.paramiko.org/en/2.4/) server hosting on an unusual port (currently 4040). Once a user connects, it dumps them into a (very) tightly controlled shell managed by the [cmd](https://docs.python.org/3/library/cmd.html?highlight=cmd#module-cmd) module. This should allow anyone with an SSH client to connect, and keeps things clean server side, though I didn't think this through well enough to realize I'd be handling [vt100 codes](https://vt100.net/docs/tp83/appendixb.html) in the cmd. Honestly, I would have just bit the bullet and used web.py or something had I known what a _pain_ handling vt100 codes would be using the [cmd](https://docs.python.org/3/library/cmd.html?highlight=cmd#module-cmd) module, but its so far along I'd rather just finish it now.

## Nerfzari configuration
Nerfzari is currently using JSON with schema for correctness / default handling. Using a configuration store to manage the various configs enables individual modules to only care about their configs while allowing for the main thread of Nerfzari to load and validity check the configs before we get too far into execution (so we can bail out more quickly if something is wrong).

## Nerfzari game manager
The game manager should be capable of managing arbitrary game types, from team assassin to zombie survival. I'd really like to look into adding something like [TrueSkill](https://en.wikipedia.org/wiki/TrueSkill) for player ranking.

## Nerfzari database management
Should be flexible enough that retooling from one database to another doesn't break the whole system. Currently looking at the [Records](https://github.com/kennethreitz/records) library.

## Use-cases
I'll fill these in when I have time.

### New user logs on for the first time

### User starts a new game

### User joins a game

### Game starts

### User scores a point

### User checks status

### User leaves game

### User checks leader board
