## General
**WhileTracker** helps to track the progress of execution of while loop by providing current iteration index and by showing an indicator, that updates each cycle iteration.
## Use-case
Imagine you have some while loop:
```python
while condition: ...
```
In order to track this loop execution, you should wrap condition with `WhileTracker`:
```python
while WhileTracker('loop', condition): ...
# (20) \ loop - 1.08s, where \ is progress indicator,
# that will cycle trough ['-', '/', '|', '\']
```
## Implementation
Current implementation of **WhileTracker** may be accessed with this [link](https://github.com/teviroff/python-trackers/blob/master/src/trackers/trackers.py#L143)
## Version history
* [v1.0.0](https://github.com/teviroff/python-trackers/releases/tag/v1.0.0) - Introduction