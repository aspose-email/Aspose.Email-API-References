---
title: InstantMessengerAddress
second_title: Aspose.Email for Java API Reference
description: Represents an instant messenger address with properties for category and preference.
type: docs
weight: 356
url: /java/com.aspose.email/instantmessengeraddress/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Comparable, com.aspose.ms.System.IEquatable
```
public class InstantMessengerAddress implements Comparable<InstantMessengerAddress>, System.IEquatable<InstantMessengerAddress>
```

Represents an instant messenger address with properties for category and preference.

This class stores instant messenger account information with properties to classify the service (e.g., Skype, ICQ, Windows Live) using \#getCategory().getCategory() and to mark the primary account using \#getPrefered().getPrefered().

Use this class to manage instant messenger contacts in contact information, particularly when working with [Contact.getInstantMessengers()](../../com.aspose.email/contact\#getInstantMessengers--) or [InstantMessengerList](../../com.aspose.email/instantmessengerlist).

```

 // Create instant messenger addresses with different categories
 InstantMessengerAddress skypeAccount = new InstantMessengerAddress();
 skypeAccount.setAddress("john.doe.skype");
 skypeAccount.setCategory(InstantMessengerCategory.getSkype());
 skypeAccount.setPrefered(true);

 InstantMessengerAddress windowsLive = new InstantMessengerAddress();
 windowsLive.setAddress("john.doe@hotmail.com");
 windowsLive.setCategory(InstantMessengerCategory.getMSN());
 windowsLive.setPrefered(false);

 // Add to contact
 Contact contact = new Contact();
 contact.getInstantMessengers().add(skypeAccount);
 contact.getInstantMessengers().add(windowsLive);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [InstantMessengerAddress()](#InstantMessengerAddress--) |  |
## Methods

| Method | Description |
| --- | --- |
| [compareTo(InstantMessengerAddress obj)](#compareTo-com.aspose.email.InstantMessengerAddress-) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [equals(InstantMessengerAddress obj)](#equals-com.aspose.email.InstantMessengerAddress-) | Determines whether the specified Object is equal to the current Object. |
| [equals(InstantMessengerAddress x, InstantMessengerAddress y)](#equals-com.aspose.email.InstantMessengerAddress-com.aspose.email.InstantMessengerAddress-) | Determines whether the specified object instances are considered equal. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified Object is equal to the current Object. |
| [getAddress()](#getAddress--) | Gets the instant messenger address. |
| [getCategory()](#getCategory--) | Gets the category of this entry. |
| [getClass()](#getClass--) |  |
| [getPrefered()](#getPrefered--) | Gets a value which defines whether this entry is the preferred one of its category. |
| [hashCode()](#hashCode--) | GetHashCode returns a hash function for this object. |
| [hashCode(InstantMessengerAddress obj)](#hashCode-com.aspose.email.InstantMessengerAddress-) | GetHashCode returns a hash function for specified object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(InstantMessengerAddress a, InstantMessengerAddress b)](#op-Equality-com.aspose.email.InstantMessengerAddress-com.aspose.email.InstantMessengerAddress-) | Determines whether the specified objects are equal. |
| [op_Inequality(InstantMessengerAddress a, InstantMessengerAddress b)](#op-Inequality-com.aspose.email.InstantMessengerAddress-com.aspose.email.InstantMessengerAddress-) | Determines whether the specified objects are not equal. |
| [setAddress(String value)](#setAddress-java.lang.String-) | Sets the instant messenger address. |
| [setCategory(InstantMessengerCategory value)](#setCategory-com.aspose.email.InstantMessengerCategory-) | Sets the category of this entry. |
| [setPrefered(boolean value)](#setPrefered-boolean-) | Sets a value which defines whether this entry is the preferred one of its category. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### InstantMessengerAddress() {#InstantMessengerAddress--}
```
public InstantMessengerAddress()
```


### compareTo(InstantMessengerAddress obj) {#compareTo-com.aspose.email.InstantMessengerAddress-}
```
public final int compareTo(InstantMessengerAddress obj)
```


Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | An object to compare with this instance, or null. |

**Returns:**
int - This method returns: a value less than 0 if this is less than value 0 if this is equal to value a value greater than 0 if this is greater than value.
### equals(InstantMessengerAddress obj) {#equals-com.aspose.email.InstantMessengerAddress-}
```
public final boolean equals(InstantMessengerAddress obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### equals(InstantMessengerAddress x, InstantMessengerAddress y) {#equals-com.aspose.email.InstantMessengerAddress-com.aspose.email.InstantMessengerAddress-}
```
public final boolean equals(InstantMessengerAddress x, InstantMessengerAddress y)
```


Determines whether the specified object instances are considered equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| x | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The first object to compare. |
| y | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The second object to compare. |

**Returns:**
boolean - true if the objects are considered equal; otherwise, false. If both objA and objB are null, the method returns true.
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
### getAddress() {#getAddress--}
```
public final String getAddress()
```


Gets the instant messenger address.

**Returns:**
java.lang.String - The identifier of the contact with the messaging service, such as a Skype name or a Jabber ID.
### getCategory() {#getCategory--}
```
public final InstantMessengerCategory getCategory()
```


Gets the category of this entry.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - A [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) that says what this entry is for, such as a home or a work one.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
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
### hashCode(InstantMessengerAddress obj) {#hashCode-com.aspose.email.InstantMessengerAddress-}
```
public final int hashCode(InstantMessengerAddress obj)
```


GetHashCode returns a hash function for specified object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The Object for which a hash code is to be returned. |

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




### op_Equality(InstantMessengerAddress a, InstantMessengerAddress b) {#op-Equality-com.aspose.email.InstantMessengerAddress-com.aspose.email.InstantMessengerAddress-}
```
public static boolean op_Equality(InstantMessengerAddress a, InstantMessengerAddress b)
```


Determines whether the specified objects are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | First object to compare. |
| b | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | Second object to compare. |

**Returns:**
boolean - Returns true if objects are equal, otherwise false.
### op_Inequality(InstantMessengerAddress a, InstantMessengerAddress b) {#op-Inequality-com.aspose.email.InstantMessengerAddress-com.aspose.email.InstantMessengerAddress-}
```
public static boolean op_Inequality(InstantMessengerAddress a, InstantMessengerAddress b)
```


Determines whether the specified objects are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | First object to compare. |
| b | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | Second object to compare. |

**Returns:**
boolean - Returns true if objects are not equal, otherwise false.
### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


Sets the instant messenger address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The identifier of the contact with the messaging service, such as a Skype name or a Jabber ID. |

### setCategory(InstantMessengerCategory value) {#setCategory-com.aspose.email.InstantMessengerCategory-}
```
public final void setCategory(InstantMessengerCategory value)
```


Sets the category of this entry.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | A [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) that says what this entry is for, such as a home or a work one. |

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

