## General
**ForTracker** helps to track the progress of execution of for loop by providing current iteration index and, if possible, the length of the iterable that has been provided and the elapsed time since start of loop execution.
## Use-case
Imagine you have some loop with `Iterable` object:
```
for i in iterable: ...
```
In order to track progress of this loop execution, you should wrap `Iterable` with `ForTracker` 
```
for i in ForTracker('name', iterable): ...
```
The output produced by this action will look like this:  
`(1/10) name - 1.08s` or `(1) name - 1.08s` depending on ability to get iterable length.  

Also, if you want to use enumerate, you can provide optional `enum` argument.
```
for i, val in ForTracker('name', iterable, True): ...
```
## Implementation
Current implementation of **ForTracker** may be accessed with this [link](https://github.com/teviroff/python-trackers/blob/master/src/trackers/trackers.py#L53) 