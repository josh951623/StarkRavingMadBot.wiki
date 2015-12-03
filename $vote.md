## Description
Does many operations relating to polls. There is a limit of one poll per channel at a time.

## Usage
    $say subcommand [params]

 - `subcommand` - The voting operation to preform
 - `params` - Parameters specific to the sub-command

## Sub-Commands
### start
Starts a new poll.
    $vote start [options]
 - `options` - The voting options for the poll

Example:

    Best TF2 team? $vote start red blu

### cast
Casts your vote. Only one vote per person is allowed, and you cannot re-cast it.
    $vote cast option
 - `option` - One of the voting options available when making the poll

Example:

    $vote cast red

### result
Ends the poll and displays the results
    $vote result
## Planned Features
 - Have polls end after a set time instead of ending them manually
 - Allow moderation votes such as `kick`