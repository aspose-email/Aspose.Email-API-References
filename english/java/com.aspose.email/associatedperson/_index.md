---
title: AssociatedPerson
second_title: Aspose.Email for Java API Reference
description: Represents a person associated with a contact such as a spouse partner or assistant.
type: docs
weight: 61
url: /java/com.aspose.email/associatedperson/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Comparable, com.aspose.ms.System.IEquatable
```
public class AssociatedPerson implements Comparable<AssociatedPerson>, System.IEquatable<AssociatedPerson>
```

Represents a person associated with a contact, such as a spouse, partner, or assistant.

This class stores information about people associated with a contact. Use \#getCategory().getCategory() to specify the relationship type (e.g., Spouse, Partner, Assistant) and \#getName().getName() to store the person's name.

Use [Contact.getAssociatedPersons()](../../com.aspose.email/contact\#getAssociatedPersons--) to access the associated persons collection of a contact.

```

 Contact contact = new Contact();
 contact.setGivenName("John");
 contact.setSurname("Doe");

 // Add spouse
 AssociatedPerson spouse = new AssociatedPerson();
 spouse.setName("Jane Doe");
 spouse.setCategory(AssociatedPersonCategory.getSpouse());
 contact.getAssociatedPersons().add(spouse);

 // Add assistant
 AssociatedPerson assistant = new AssociatedPerson();
 assistant.setName("Bob Smith");
 assistant.setCategory(AssociatedPersonCategory.getAssistant());
 contact.getAssociatedPersons().add(assistant);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [AssociatedPerson()](#AssociatedPerson--) |  |
## Methods

| Method | Description |
| --- | --- |
| [compareTo(AssociatedPerson obj)](#compareTo-com.aspose.email.AssociatedPerson-) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [equals(AssociatedPerson obj)](#equals-com.aspose.email.AssociatedPerson-) | Determines whether the specified Object is equal to the current Object. |
| [equals(AssociatedPerson x, AssociatedPerson y)](#equals-com.aspose.email.AssociatedPerson-com.aspose.email.AssociatedPerson-) | Determines whether the specified object instances are considered equal. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified Object is equal to the current Object. |
| [getCategory()](#getCategory--) | Gets the category of this entry. |
| [getClass()](#getClass--) |  |
| [getName()](#getName--) | Gets the name of the associated person. |
| [getPrefered()](#getPrefered--) | Gets a value which defines whether this entry is the preferred one of its category. |
| [hashCode()](#hashCode--) |  hashCode  returns a hash function for this object. |
| [hashCode(AssociatedPerson obj)](#hashCode-com.aspose.email.AssociatedPerson-) |  hashCode  returns a hash function for specified object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(AssociatedPerson a, AssociatedPerson b)](#op-Equality-com.aspose.email.AssociatedPerson-com.aspose.email.AssociatedPerson-) | Determines whether the specified objects are equal. |
| [op_Inequality(AssociatedPerson a, AssociatedPerson b)](#op-Inequality-com.aspose.email.AssociatedPerson-com.aspose.email.AssociatedPerson-) | Determines whether the specified objects are not equal. |
| [setCategory(AssociatedPersonCategory value)](#setCategory-com.aspose.email.AssociatedPersonCategory-) | Sets the category of this entry. |
| [setName(String value)](#setName-java.lang.String-) | Sets the name of the associated person. |
| [setPrefered(boolean value)](#setPrefered-boolean-) | Sets a value which defines whether this entry is the preferred one of its category. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AssociatedPerson() {#AssociatedPerson--}
```
public AssociatedPerson()
```


### compareTo(AssociatedPerson obj) {#compareTo-com.aspose.email.AssociatedPerson-}
```
public int compareTo(AssociatedPerson obj)
```


Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [AssociatedPerson](../../com.aspose.email/associatedperson) | An object to compare with this instance, or  null . |

**Returns:**
int - A value less than 0 if this is less than  obj ; 0 if this is equal to  obj ; a value greater than 0 if this is greater than  obj .
### equals(AssociatedPerson obj) {#equals-com.aspose.email.AssociatedPerson-}
```
public final boolean equals(AssociatedPerson obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [AssociatedPerson](../../com.aspose.email/associatedperson) | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### equals(AssociatedPerson x, AssociatedPerson y) {#equals-com.aspose.email.AssociatedPerson-com.aspose.email.AssociatedPerson-}
```
public final boolean equals(AssociatedPerson x, AssociatedPerson y)
```


Determines whether the specified object instances are considered equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| x | [AssociatedPerson](../../com.aspose.email/associatedperson) | The first object to compare. |
| y | [AssociatedPerson](../../com.aspose.email/associatedperson) | The second object to compare. |

**Returns:**
boolean -  true  if the objects are considered equal; otherwise,  false . If both  x  and  y  are  null , the method returns  true .
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### getCategory() {#getCategory--}
```
public final AssociatedPersonCategory getCategory()
```


Gets the category of this entry.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - A [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) that says what this entry is for, such as a home or a work one.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getName() {#getName--}
```
public final String getName()
```


Gets the name of the associated person.

**Returns:**
java.lang.String - The name of the person, for example "Jane Doe".
### getPrefered() {#getPrefered--}
```
public final boolean getPrefered()
```


Gets a value which defines whether this entry is the preferred one of its category.

The convenience properties of the containing list return the preferred entry of each category.

**Returns:**
boolean -  true  when this is the entry to use before the others of the same category; otherwise,  false .
### hashCode() {#hashCode--}
```
public int hashCode()
```


 hashCode  returns a hash function for this object.

**Returns:**
int - Returns a hash function for this object.
### hashCode(AssociatedPerson obj) {#hashCode-com.aspose.email.AssociatedPerson-}
```
public int hashCode(AssociatedPerson obj)
```


 hashCode  returns a hash function for specified object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [AssociatedPerson](../../com.aspose.email/associatedperson) | The Object for which a hash code is to be returned. |

**Returns:**
int - Returns a hash function for specified object.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(AssociatedPerson a, AssociatedPerson b) {#op-Equality-com.aspose.email.AssociatedPerson-com.aspose.email.AssociatedPerson-}
```
public static boolean op_Equality(AssociatedPerson a, AssociatedPerson b)
```


Determines whether the specified objects are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [AssociatedPerson](../../com.aspose.email/associatedperson) | First object to compare. |
| b | [AssociatedPerson](../../com.aspose.email/associatedperson) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are equal, otherwise  false .
### op_Inequality(AssociatedPerson a, AssociatedPerson b) {#op-Inequality-com.aspose.email.AssociatedPerson-com.aspose.email.AssociatedPerson-}
```
public static boolean op_Inequality(AssociatedPerson a, AssociatedPerson b)
```


Determines whether the specified objects are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [AssociatedPerson](../../com.aspose.email/associatedperson) | First object to compare. |
| b | [AssociatedPerson](../../com.aspose.email/associatedperson) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are not equal, otherwise  false .
### setCategory(AssociatedPersonCategory value) {#setCategory-com.aspose.email.AssociatedPersonCategory-}
```
public final void setCategory(AssociatedPersonCategory value)
```


Sets the category of this entry.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) | A [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) that says what this entry is for, such as a home or a work one. |

### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Sets the name of the associated person.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the person, for example "Jane Doe". |

### setPrefered(boolean value) {#setPrefered-boolean-}
```
public final void setPrefered(boolean value)
```


Sets a value which defines whether this entry is the preferred one of its category.

The convenience properties of the containing list return the preferred entry of each category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  true  when this is the entry to use before the others of the same category; otherwise,  false . |

### toString() {#toString--}
```
public String toString()
```


Returns a string that represents the current object.

**Returns:**
java.lang.String - Returns a string that represents the current object.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

