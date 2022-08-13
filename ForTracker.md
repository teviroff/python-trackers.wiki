## General
**ForTracker** helps to track the progress of execution of for loop by providing current iteration index and, if possible, the length of the iterable that has been provided and the elapsed time since start of loop execution.
## Use-case
Imagine you have some loop with `Iterable` object:
```python
for i in iterable: ...
```
In order to track progress of this loop execution, you should wrap `Iterable` with `ForTracker`
```python
for i in ForTracker('loop', iterable): ...
# (1/10) loop - 1.08s or
# (1) loop - 1.08s if iterable is not sized
```
There is also an optional `enumQ` argument, that implements built-in `enumerate` functionality. 
```python
for i, val in ForTracker('loop', enumerate(iterable)): ... # Error
for i, val in ForTracker('loop', iterable, True): ... # Good
```
## Implementation
Current implementation of **ForTracker** may be accessed with this [link](https://github.com/teviroff/python-trackers/blob/master/src/trackers/trackers.py#L59) 
## Version history
* [v1.0.0](https://github.com/teviroff/python-trackers/releases/tag/v1.0.0) - Introduction