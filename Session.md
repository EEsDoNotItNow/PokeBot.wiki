# Game States to Track


## Offline Tasks
### Idle
    Nothing to track

### Breeding
    Nothing to track (use top two Pokes)

### Hatching
    Nothing to track

### Resting
    Nothing to track

### Training
    Nothing to track

### Working (earn monz)
    Nothing to track


## Trveling Tasks
### Flying
    Destination

### Teleporting
    Destination

### Walking
    Destination

### Biking
    Destination

### Running
    Destination

### Regional Transition
    Destination


## Battle Tasks
### Encounter (Option to run?)
    Wild Poke

### Battle
    Enemy Trainer

### Post Battle
    The idea here is that unresolved actions can be handle when the session becomes active. We simply don't close out a level up event. 


## Interaction Tasks
### Trading
    None, trades that don't complete will timeout

### Shopping
    None, when closing out we invalidate the player to the pokecenter

### Someones PC
    None, the last saved state is recorded and we invalidate the player back to the pokecenter

