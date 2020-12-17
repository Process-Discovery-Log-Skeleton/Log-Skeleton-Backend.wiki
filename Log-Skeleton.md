<h1 align="center">Log-Skeleton algorithm</h1>

In this page the implementation of the log-skeleton algorithm is documented.

##### Goto
- [`src.components.logic.relationships`](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Backend/wiki/Log-Skeleton#srccomponentslogicrelationships)
- [`src.components.logic.log_skeleton`](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Backend/wiki/Log-Skeleton#srccomponentslogiclog_skeleton)
- [Relationship class](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Backend/wiki/Log-Skeleton#relationship)

### General

The implementation of the algorithm is based in the `src.components.logic` package. There are two modules `relationships`and `log_skeleton`.

#### `src.components.logic.relationships`

This module contains the implementation of the relationships for the Log-Skeleton algorithm. The module provides the following classes:

- `Relationship`
- `NonReflexiveRelationship`
- `Next_One_Way`
- `Next_Both_Ways`
- `Never_Together`
- `Equivalence`
- `Always_Before`
- `AlwaysAfter`
- `Counter`

##### `Relationship`

The `Relationship` class provides an abstract superclass to implement the relationship algorithms. It provides a variety of methods that can be used to analyze the traces.

##### General

The class is designed in a way that the actual implementation of the relationship only provides the condition whether a pair _(a, a')_ is 
related or not. The rest, in detail: generate the superset for the relationship, apply the condition for a pair of activities to the traces, etc. is all handled by the superclass. Most algorithm implementation only override the `activity_pair_matches(self, trace, activity1, activity2)` function.

An example usage of the relationship class:
```python
class Never_Together (Relationship):

    def activity_pair_matches(self, trace, activity1, activity2):

        projection1 = self.project_trace(trace, [activity1])
        projection2 = self.project_trace(trace, [activity2])

        return (self.is_empty(projection1) or self.is_empty(projection2))
```

##### Constructor
```python
def __init__(self, log, all_activities=None, noise_threshold=0.0, mode=Mode.FORALL, include_extenstions=False)
```

###### Parameters
`log`

The `log` parameter is where the traces are passed into the relationship. The format of the traces should be a list containing
lists of activities. The outer list is considered the _log_ and the inner lists the _traces_.

`all_activities`

In the `all_activities` parameter a list of all activities occuring in the log should be provided.

**Hint:**
The class can also handle a tuple containing the list of traces and the list of actitivies as the value for the `log` parameter.

```python
# Example
importer = XES_Importer()

# Returns tuple containing imported traces and a list of all activities
event_log, all_activities = importer.import_file('path/to/XES/file')

relationship = Relationship(event_log, all_activities)

# Returns tuple containing imported traces and a list of all activities
log = importer.import_file('path/to/XES/file')

# Create relationship by passing the tuple of event_log and activities.
relationship = Relationship(log)

```

`noise_threshold`

The noise_threshold provides a way of loosening the constraints of the relationships. It only accepts values between `0`and `1`.
The way it works it that e.g. `noise_threshold=0.1` causes that the conditions of the relationships only have to be true in 90% of the traces.
Meaning the higher the threshold the more activity pairs will be in the final result.

`mode`

The mode sets the type of relationship. There are the values `FORALL`and `EXITS`. They correspond to the mathematical quantifiers.

`include_extenstions`

The include_extenstions parameter sets whether the trace extension activities will be included in the final result.

##### Methods

###### `activity_concept_name(activity)`
```python
def activity_concept_name(self, activity) -> str:
```
This method extracts the `concept:name` field from the activity.
  
###### `is_start(activity)`
```python
def is_start(self, activity) -> bool:
```
This method determines whether a given activity name is the `TRACE_START` provided in the XES_Importer as the trace extension. 

###### `is_end(activity)`
```python
def is_end(self, activity) -> bool:
```
This method determines whether a given activity name is the `TRACE_END` provided in the XES_Importer as the trace extension. 

###### `is_extension_activity(activity)`
```python
def is_extension_activity(self, activity) -> bool:
```
This method determines whether a given activity name is either `TRACE_START`or `TRACE_END` provided in the XES_Importer as the trace extension. 

###### `is_empty(trace)`
```python
def is_empty(self, trace) -> bool:
```
This method determines whether a given trace is empty or not.

###### `project_trace(trace, elements)`
```python
def project_trace(self, trace, elements):
```
This method filters a given trace to a set of activities. For example project_trace(['a1', 'a1', 'a2', 'a3'], ['a1']) would result in ['a1', 'a1'].

###### `first(trace)`
```python
def first(self, trace):
```
Returns the first activity in the trace.

###### `last(trace)`
```python
def last(self, trace):
```
Returns the last activity in the trace.

###### `count(trace)`
```python
def count(self, trace):
```
Returns the amount of activities in the trace.

###### `create_relation_superset() `
```python
def create_relation_superset(self):
```
Creates the cross product of the activity set. The subclass `NonReflexiveRelationship`overrides this method and filters out all
pairs of the form (x, x).

###### `apply()`
```python
def apply(self):
```
The `apply` method is where the algorithm gets applied to the event log. It applies the condition of the realtionship to all 
pairs of activities given by `create_relation_superset` to all traces by using the `apply_to_trace` to it.

###### `apply_to_trace(trace, a1, a2)`
```python
def apply_to_trace(self, trace, a1, a2) -> bool:
```
This method is used in the `apply` method to determine wheather the condition of the realtionship is true for a given trace and pair of activities.

###### `activity_pair_matches(trace, activity1, activity2)`
```python
def activity_pair_matches(self, trace, activity1, activity2) -> bool:
```
This method is not implemented in the Relationship class. It is required to be overridden by the subclass.
It should determine if the condition for the relationship matches for a given a pair of activities and trace.


```python
class Never_Together (Relationship):

    def activity_pair_matches(self, trace, activity1, activity2):

        projection1 = self.project_trace(trace, [activity1])
        projection2 = self.project_trace(trace, [activity2])

        return (self.is_empty(projection1) or self.is_empty(projection2))
```

In this example it returns the condition for the never-together relationship.


#### `src.components.logic.log_skeleton`

The `src.components.logic.log_skeleton` only provides the `Log_Skeleton` class. This class combines all the relationship algorithm implementations into one class.

###### Constructor

```python
def __init__(self, log, all_activities, noise_threshold, include_trace_extensions=False):
```

The constructor usage of the class is similar to the one of the Relationship class. `log` is the event log containing the traces.
`all_activities`contains a set of the activities occuring in the log. `noise_threshold` provides a way to loosen the constraints whether a 
activity pair is included or not. `include_trace_extensions` decides whether the TRACE_START and TRACE_END provided by the XES_Importer
will be included in the final result.

###### `apply()`
The apply method applies all the relationship algorithms to the event log. It returns a dictionary keyed by the names of the relationship.
At each key a list of acitvity pairs will be provided indicating the relationship.
Further a list of all occurring activities will be returned.

```python
# Example
importer = XES_Importer()

# Returns tuple containing imported traces and a list of all activities
event_log, all_activities = importer.import_file('path/to/XES/file')

lsk_algorithm = Log_Skeleton(event_log, allactivites)

# Apply the log-skeleton algorithm
model = lsk_algorithm.apply()

```


