## General
**WhileTracker** helps to track the progress of execution of while loop by providing current iteration index and by showing an indicator, that updates each cycle iteration.
## Use-case
Use-case
Imagine you have while loop:  
```
while condition: ...
```
In order to track this loop execution, you should wrap `condition` with `WhileTracker`  
```
while WhileTracker('name', condition): ...
```
The output, produced by this action will look like this: `(69420) \ loop - 0.02s`, where `\` is the progress indicator, that will cycle through `['-', '/', '|', '\']`
## Implementation
Current implementation of **WhileTracker** may be accessed with this [link](https://github.com/teviroff/python-trackers/blob/master/src/trackers/trackers.py#L130)