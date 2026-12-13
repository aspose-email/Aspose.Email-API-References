---
title: PhoneNumber
second_title: Aspose.Email for Java API Reference
description: Represents a phone number with additional properties such as category and preference.
type: docs
weight: 593
url: /java/com.aspose.email/phonenumber/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Comparable, com.aspose.ms.System.IEquatable
```
public class PhoneNumber implements Comparable<PhoneNumber>, System.IEquatable<PhoneNumber>
```

Represents a phone number with additional properties such as category and preference.

This class provides properties to classify phone numbers by category (e.g., work, home, mobile, fax) and to mark a phone number as preferred. Use \#getNumber().getNumber() to store the actual phone number and \#getCategory().getCategory() to specify its type.

Use this class to manage phone numbers in contact information, particularly when working with [Contact.getPhoneNumbers()](../../com.aspose.email/contact\#getPhoneNumbers--) or [PhoneNumberList](../../com.aspose.email/phonenumberlist).

```

 // Create phone numbers with different categories
 PhoneNumber workPhone = new PhoneNumber();
 workPhone.setNumber("+1 (555) 123-4567");
 workPhone.setCategory(PhoneNumberCategory.getWork());
 workPhone.setPrefered(true);

 PhoneNumber mobilePhone = new PhoneNumber();
 mobilePhone.setNumber("+1 (555) 987-6543");
 mobilePhone.setCategory(PhoneNumberCategory.getMobile());
 mobilePhone.setPrefered(false);

 // Add to contact
 Contact contact = new Contact();
 contact.getPhoneNumbers().add(workPhone);
 contact.getPhoneNumbers().add(mobilePhone);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [PhoneNumber()](#PhoneNumber--) |  |
## Methods

| Method | Description |
| --- | --- |
| [compareTo(PhoneNumber obj)](#compareTo-com.aspose.email.PhoneNumber-) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [equals(PhoneNumber obj)](#equals-com.aspose.email.PhoneNumber-) | Determines whether the specified Object is equal to the current Object. |
| [equals(PhoneNumber x, PhoneNumber y)](#equals-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-) | Determines whether the specified object instances are considered equal. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified Object is equal to the current Object. |
| [getCategory()](#getCategory--) | Gets the category of this entry. |
| [getClass()](#getClass--) |  |
| [getNumber()](#getNumber--) | Gets the phone number. |
| [getPrefered()](#getPrefered--) | Gets a value which defines whether this entry is the preferred one of its category. |
| [hashCode()](#hashCode--) | GetHashCode returns a hash function for this object. |
| [hashCode(PhoneNumber obj)](#hashCode-com.aspose.email.PhoneNumber-) | GetHashCode returns a hash function for specified object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(PhoneNumber a, PhoneNumber b)](#op-Equality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-) | Determines whether the specified objects are equal. |
| [op_Inequality(PhoneNumber a, PhoneNumber b)](#op-Inequality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-) | Determines whether the specified objects are not equal. |
| [setCategory(PhoneNumberCategory value)](#setCategory-com.aspose.email.PhoneNumberCategory-) | Sets the category of this entry. |
| [setNumber(String value)](#setNumber-java.lang.String-) | Sets the phone number. |
| [setPrefered(boolean value)](#setPrefered-boolean-) | Sets a value which defines whether this entry is the preferred one of its category. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PhoneNumber() {#PhoneNumber--}
```
public PhoneNumber()
```


### compareTo(PhoneNumber obj) {#compareTo-com.aspose.email.PhoneNumber-}
```
public final int compareTo(PhoneNumber obj)
```


Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [PhoneNumber](../../com.aspose.email/phonenumber) | An object to compare with this instance, or  null . |

**Returns:**
int - This method returns: a value less than 0 if this is less than value 0 if this is equal to value a value greater than 0 if this is greater than value.
### equals(PhoneNumber obj) {#equals-com.aspose.email.PhoneNumber-}
```
public final boolean equals(PhoneNumber obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [PhoneNumber](../../com.aspose.email/phonenumber) | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### equals(PhoneNumber x, PhoneNumber y) {#equals-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-}
```
public final boolean equals(PhoneNumber x, PhoneNumber y)
```


Determines whether the specified object instances are considered equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| x | [PhoneNumber](../../com.aspose.email/phonenumber) | The first object to compare. |
| y | [PhoneNumber](../../com.aspose.email/phonenumber) | The second object to compare. |

**Returns:**
boolean -  true  if the objects are considered equal; otherwise,  false . If both objA and objB are  null , the method returns  true .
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
public final PhoneNumberCategory getCategory()
```


Gets the category of this entry.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) that says what this entry is for, such as a home or a work one.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getNumber() {#getNumber--}
```
public final String getNumber()
```


Gets the phone number.

**Returns:**
java.lang.String - The phone number as it is dialled, for example "+1 555 0100".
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


GetHashCode returns a hash function for this object.

**Returns:**
int - Returns a hash function for this object.
### hashCode(PhoneNumber obj) {#hashCode-com.aspose.email.PhoneNumber-}
```
public int hashCode(PhoneNumber obj)
```


GetHashCode returns a hash function for specified object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [PhoneNumber](../../com.aspose.email/phonenumber) | The Object for which a hash code is to be returned. |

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




### op_Equality(PhoneNumber a, PhoneNumber b) {#op-Equality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-}
```
public static boolean op_Equality(PhoneNumber a, PhoneNumber b)
```


Determines whether the specified objects are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PhoneNumber](../../com.aspose.email/phonenumber) | First object to compare. |
| b | [PhoneNumber](../../com.aspose.email/phonenumber) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are equal, otherwise  false .
### op_Inequality(PhoneNumber a, PhoneNumber b) {#op-Inequality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-}
```
public static boolean op_Inequality(PhoneNumber a, PhoneNumber b)
```


Determines whether the specified objects are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PhoneNumber](../../com.aspose.email/phonenumber) | First object to compare. |
| b | [PhoneNumber](../../com.aspose.email/phonenumber) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are not equal, otherwise  false .
### setCategory(PhoneNumberCategory value) {#setCategory-com.aspose.email.PhoneNumberCategory-}
```
public final void setCategory(PhoneNumberCategory value)
```


Sets the category of this entry.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) | A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) that says what this entry is for, such as a home or a work one. |

### setNumber(String value) {#setNumber-java.lang.String-}
```
public final void setNumber(String value)
```


Sets the phone number.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The phone number as it is dialled, for example "+1 555 0100". |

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

