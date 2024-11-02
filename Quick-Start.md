## Basic Usage

```python
from box import Box

my_box = Box(key="value")

print(my_box.key) 
# value
```

That is the equivalent of the following dictionary:

```python
my_dict = dict(key="value")

print(my_dict["key"])
# value
```

Keep in mind, at any time you can also access or modify the `Box` in the same manor as a dictionary. 

```python
print(my_box["key"])
# value
```

## Sub Boxes

```python
my_box = Box({"team": {"red": {"leader": "Sarge", "members": []}}})
print(my_box.team.red.leader)
# Sarge
```

Any time a dict or list is added to the `Box`, it is also updated to a `Box` or `BoxList`

```python 
my_box.team.blue = {"leader": "Church", "members": []} 

print(repr(my_box.team.blue))
# <Box: {'leader': 'Church', 'members': []}>
```

## Access Boxes Inside Lists 

```python
my_box.team.red.members = [
    {"name": "Grif", "rank": "Minor Junior Private Negative First Class"},
    {"name": "Dick Simmons", "rank": "Captain"}
]

print(my_box.team.red.members[0].name)
# Grif
```

# How it works

Make sure to check out the [limitations](https://github.com/cdgriffith/Box/wiki/Limitations) and [how Box handles conversions](https://github.com/cdgriffith/Box/wiki/How-Box-Handles-Conversions) to understand what edge cases may affect you! 
