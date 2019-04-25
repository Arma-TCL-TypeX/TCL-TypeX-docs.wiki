# Very basic using

See [FAQ](https://github.com/Arma-TCL-TypeX/TCL-TypeX/wiki/FAQ#how-do-i-use-tcl-typex-) for the most straightforward usage

# T.C.L TypeX A.I. group types

Tactical Combat Link allows you to set up specific A.I. Group Types which make A.I. group(s) behave in different ways.

## Combat A.I. Groups

### Usage and behavior
Combat A.I. Groups are the default Tactical Combat Link A.I. group(s) which will be used by default and which use the full range of Tactical Combat Link features. They can request reinforcement(s) and can be requested as reinforcement. Also Combat A.I. Groups may leave their position after detecting gunfire or explosions.

### How to set up ?

## Hold A.I. Groups:​ ( TCL_Hold )

### Usage and behavior

Hold A.I. Groups are used to protect or secure a specific area or object. They can NOT be requested as reinforcement but can request other NONE Hold A.I. Groups asreinforcement(s).

Also Hold A.I. Groups will NOT leave their position even after detecting gunfire or explosions.

Hold A.I. Groups are NOT allowed to leave their position.

By default Hold A.I. Groups movement range will be limited to 50 x 50 meters.

### How to set up ?
You can modify ( increase / decrease ) the default Hold A.I. Groups movement range by creating a trigger and write `TCL_Hold​` into the **trigger text field** and set the trigger area ( range ) to whatever you like. Place the A.I. group(s) which should be initialized as Hold A.I. Groups within the trigger area. Hold A.I. Groups are only allowed to interact with objects which are within the Hold A.I. group movement range.
