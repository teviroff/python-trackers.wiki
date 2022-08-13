## General
**FuncTracker** helps to track the progress of execution of function by placing flags at certain places at code and showing variable values and execution time.
## Use-case
Imagine you have some function `foo(a, b)`:
```python
def foo(a, b): ...
```
In order to track this function execution you should decorate it with `FuncTracker` and add primary-positioned tracker argument:
```python
@FuncTracker(name='bar', call_msg='Some call message', exit_msg='Done!')
def foo(tracker, a, b):
    ...
# bar | Some call message
# bar | Done! - 1.08s
```
All of the `FuncTracker` arguments are optional, so if you don't want to print call or exit message, or want to use function name from code, you can do this with zero-arguments form of `FuncTracker` decorator.  
***
If you want to include other flags this is done with `tracker.flag` method.
```python
@FuncTracker
def foo(tracker, a, b):
    tracker.flag('some additional flag') 
    ... 
# foo | some additional flag - 0.67s
```
If you want to remove time stamp from flag message, you should provide optional `timeQ` argument. (by default `timeQ = True`)  
Also, if you want to track variable values at some flag, you can do this by providing 
kwargs to the `tracker.flag` method:
```python
@FuncTracker
def foo(tracker, a, b):
    tracker.flag('some flag', first_arg=a, second_arg=b)
    ...
# foo | some flag - 0.89s | first_arg=1, second_arg=2
```
## Implementation
Current implementation of **FuncTracker** may be accessed with this [link](https://github.com/teviroff/python-trackers/blob/master/src/trackers/trackers.py#L179)
## Version history
* [v1.1.0](https://github.com/teviroff/python-trackers/releases/tag/v1.1.0) - Introduction