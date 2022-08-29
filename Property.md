### Property is used for adding a method to an attribute to be triggered automatically. property has 3 methods consisting of a getter(@property), setter(@.setter), and deleter(@.deleter).To use property methods have to have the same name and then define which property method is on top.
```
class Person:
 def __init__(self, first_name):
 self.first_name = first_name
 # Getter function
 @property
 def first_name(self):
 return self._first_name
 # Setter function
 @first_name.setter
 def first_name(self, value):
 if not isinstance(value, str):
 raise TypeError('Expected a string')
 self._first_name = value
 # Deleter function (optional)
 @first_name.deleter
 def first_name(self):
 raise AttributeError("Can't delete attribute")
```
