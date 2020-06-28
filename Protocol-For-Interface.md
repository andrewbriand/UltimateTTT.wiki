UTI means **U**niversal Ultimate **T**ic-tac-toe **P**rotocol by the way.

The engine should always be ready to receive and respond to commands, regardless if it is searching.

## UTI to Engine
* `uti` - Tells the engine that it should get ready for UTI. Engine should respond with "utiok" once it's ready.
* `id` - Tells the engine to identify itself. See "myid".
* `pos` - Set the *current position* of the engine followed by a subcommand on the same line.
    * `pos start` - Set to starting position
    * `pos bgn <bgn_string>` - Set the position using BGN format from bgn_string
    * `pos moves [m1] [m2] ...` - Make the given moves on the *current position`

* `search` - Search on the current position followed by a subcommand on the same line.
    * `search free <xtime> <otime>` - The engine decides on how much time it wants to spend searching, with remaining time for X and remaining time for O given (in miliseconds). This should be used in a game with time control
    * `search forever` - Search until `stopsearch` is sent
    * `search depth <x>` - Search until depth x. E.g. depth 1 means evaluate all positions reached after one move.
    * `search nodes <x>` - Search x nodes and stop
    * `search time <x>` - Search for x miliseconds and stop
* `stopsearch` - Stop searching if the engine is searching.

## Engine to UTI

* `utiok` - As response to "uti".
* `myid name=<name> version=<version>` - As response to "id".
* `info` - Sent to the UI after the engine has stopped searching. This is followed by a list of key/value pairs on the same line separated by senicolons (e.g. `info bestmove=14;eval=150.12`). Below are the possible keys:
    * `best_move` - The best move found by the engine. An integer index
    * `eval` - The score given by the engine to the current position. Positive if better for X and negative if better for O.

## TODOs

* UCI to engine: `newgame`, `id`.
* UCI to engine: set time control parameters. E.g. set increment time, and time awarded after x moves.
* engine to UCI: more stuff sent in `info`.