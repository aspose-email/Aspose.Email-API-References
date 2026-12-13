---
title: PostalAddressCategory
second_title: Aspose.Email for Java API Reference
description: Represents a category for a postal address such as Home or Work.
type: docs
weight: 609
url: /java/com.aspose.email/postaladdresscategory/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class PostalAddressCategory implements System.IEquatable<PostalAddressCategory>
```

Represents a category for a postal address, such as Home or Work.

This class provides predefined category values (Home, Work) and supports custom categories through the constructor. Use the [PostalAddress.getCategory()](../../com.aspose.email/postaladdress\#getCategory--) property to specify the category of a postal address in a contact.

The predefined categories correspond to common address types used by Microsoft Exchange and other contact management applications.

```

 // Create postal addresses with different categories
 PostalAddress workAddress = new PostalAddress();
 workAddress.setStreet("123 Main Street");
 workAddress.setCity("New York");
 workAddress.setCategory(PostalAddressCategory.getWork());

 PostalAddress homeAddress = new PostalAddress();
 homeAddress.setStreet("456 Oak Avenue");
 homeAddress.setCity("Los Angeles");
 homeAddress.setCategory(PostalAddressCategory.getHome());

 // Create a custom category
 PostalAddressCategory customCategory = new PostalAddressCategory("Vacation");
 PostalAddress vacationAddress = new PostalAddress();
 vacationAddress.setStreet("789 Beach Road");
 vacationAddress.setCity("Miami");
 vacationAddress.setCategory(customCategory);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [PostalAddressCategory(String description)](#PostalAddressCategory-java.lang.String-) | Initializes a new instance of the [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) class with the 'Custom' category and the specified description. |
## Fields

| Field | Description |
| --- | --- |
| [CUSTOM_VALUE](#CUSTOM-VALUE) | The string value for the 'Custom' category. |
| [HOME_VALUE](#HOME-VALUE) | The string value for the 'Home' category. |
| [WORK_VALUE](#WORK-VALUE) | The string value for the 'Work' category. |
## Methods

| Method | Description |
| --- | --- |
| [equals(PostalAddressCategory other)](#equals-com.aspose.email.PostalAddressCategory-) | Determines whether the specified category is equal to the current one. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getClass()](#getClass--) |  |
| [getCustom()](#getCustom--) | Gets the 'Custom' category, which marks an address that is neither a home nor a work address. |
| [getDescription()](#getDescription--) | Gets the description for the 'Custom' category of a postal address. |
| [getHome()](#getHome--) | Gets the category of the home address of the contact. |
| [getValue()](#getValue--) | Gets the category of a postal address. |
| [getWork()](#getWork--) | Gets the category of the work address of the contact. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(PostalAddressCategory a, PostalAddressCategory b)](#op-Equality-com.aspose.email.PostalAddressCategory-com.aspose.email.PostalAddressCategory-) | Determines whether the specified categories are equal. |
| [op_Inequality(PostalAddressCategory a, PostalAddressCategory b)](#op-Inequality-com.aspose.email.PostalAddressCategory-com.aspose.email.PostalAddressCategory-) | Determines whether the specified categories are not equal. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PostalAddressCategory(String description) {#PostalAddressCategory-java.lang.String-}
```
public PostalAddressCategory(String description)
```


Initializes a new instance of the [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) class with the 'Custom' category and the specified description.

Use this constructor for a kind of address that neither \#getHome().getHome() nor \#getWork().getWork() covers, for example "Holiday home".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| description | java.lang.String | The description for the 'Custom' category of a postal address. |

### CUSTOM_VALUE {#CUSTOM-VALUE}
```
public static final String CUSTOM_VALUE
```


The string value for the 'Custom' category.

### HOME_VALUE {#HOME-VALUE}
```
public static final String HOME_VALUE
```


The string value for the 'Home' category.

### WORK_VALUE {#WORK-VALUE}
```
public static final String WORK_VALUE
```


The string value for the 'Work' category.

### equals(PostalAddressCategory other) {#equals-com.aspose.email.PostalAddressCategory-}
```
public boolean equals(PostalAddressCategory other)
```


Determines whether the specified category is equal to the current one.

Two 'Custom' categories are equal only when their descriptions are also equal, since the description is part of the string representation of a postal address category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) | The category to compare with the current one. |

**Returns:**
boolean -  true  if both categories have the same string representation; otherwise,  false .
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determines whether the specified object is equal to the current object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | The object to compare with the current object. |

**Returns:**
boolean -  true  if  obj  is a [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) with the same string representation as this one; otherwise,  false .
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCustom() {#getCustom--}
```
public static PostalAddressCategory getCustom()
```


Gets the 'Custom' category, which marks an address that is neither a home nor a work address.

To give the custom category a name of its own, create an instance with [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) instead.

**Returns:**
[PostalAddressCategory](../../com.aspose.email/postaladdresscategory) - A [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) whose \#getValue().getValue() is "Custom".
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the description for the 'Custom' category of a postal address.

**Returns:**
java.lang.String - The name given to a custom category, or an empty string for one of the predefined categories.
### getHome() {#getHome--}
```
public static PostalAddressCategory getHome()
```


Gets the category of the home address of the contact.

**Returns:**
[PostalAddressCategory](../../com.aspose.email/postaladdresscategory) - A [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) whose \#getValue().getValue() is "Home".
### getValue() {#getValue--}
```
public final String getValue()
```


Gets the category of a postal address.

**Returns:**
java.lang.String - One of the predefined values, such as "Home" or "Work", or "Custom" for a category created with [PostalAddressCategory](../../com.aspose.email/postaladdresscategory).
### getWork() {#getWork--}
```
public static PostalAddressCategory getWork()
```


Gets the category of the work address of the contact.

**Returns:**
[PostalAddressCategory](../../com.aspose.email/postaladdresscategory) - A [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) whose \#getValue().getValue() is "Work".
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returns a hash code for this object.

**Returns:**
int - A hash code calculated from the string representation of the category.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(PostalAddressCategory a, PostalAddressCategory b) {#op-Equality-com.aspose.email.PostalAddressCategory-com.aspose.email.PostalAddressCategory-}
```
public static boolean op_Equality(PostalAddressCategory a, PostalAddressCategory b)
```


Determines whether the specified categories are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) | The first category to compare. |
| b | [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) | The second category to compare. |

**Returns:**
boolean -  true  if both categories have the same string representation, or both are  null ; otherwise,  false .
### op_Inequality(PostalAddressCategory a, PostalAddressCategory b) {#op-Inequality-com.aspose.email.PostalAddressCategory-com.aspose.email.PostalAddressCategory-}
```
public static boolean op_Inequality(PostalAddressCategory a, PostalAddressCategory b)
```


Determines whether the specified categories are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) | The first category to compare. |
| b | [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) | The second category to compare. |

**Returns:**
boolean -  true  if the categories have different string representations; otherwise,  false .
### toString() {#toString--}
```
public String toString()
```


Returns a string that represents the current object.

**Returns:**
java.lang.String - The value of the category, followed by the description in parentheses when the category is 'Custom' and a description was given.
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

