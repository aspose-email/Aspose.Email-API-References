---
title: EventCategory
second_title: Aspose.Email for Java API Reference
description: Represents a category for a personal event of a contact such as Birthday Anniversary or Custom.
type: docs
weight: 186
url: /java/com.aspose.email/eventcategory/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class EventCategory implements System.IEquatable<EventCategory>
```

Represents a category for a personal event of a contact, such as Birthday, Anniversary, or Custom.

This class provides predefined category values (Birthday, Anniversary) and supports custom categories through the constructor. Use the [CustomerEvent.getCategory()](../../com.aspose.email/customerevent\#getCategory--) property to specify the category of an event in a contact.

The events of a contact are kept in [Contact.getEvents()](../../com.aspose.email/contact\#getEvents--), which also exposes the birthday and the wedding anniversary directly.

```

 Contact contact = new Contact();

 // Add the birthday of the contact
 CustomerEvent birthday = new CustomerEvent();
 birthday.setCategory(EventCategory.getBirthday());
 birthday.setDate(new java.util.GregorianCalendar(1980, java.util.Calendar.MAY, 17).getTime());
 contact.getEvents().add(birthday);

 // Add an event of a custom kind
 CustomerEvent firstWorkingDay = new CustomerEvent();
 firstWorkingDay.setCategory(new EventCategory("First working day"));
 firstWorkingDay.setDate(new java.util.GregorianCalendar(2015, java.util.Calendar.SEPTEMBER, 1).getTime());
 contact.getEvents().add(firstWorkingDay);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [EventCategory(String description)](#EventCategory-java.lang.String-) | Initializes a new instance of the [EventCategory](../../com.aspose.email/eventcategory) class with the 'Custom' category and the specified description. |
## Fields

| Field | Description |
| --- | --- |
| [ANNIVERSARY_VALUE](#ANNIVERSARY-VALUE) | The string value for the 'Anniversary' category. |
| [BIRTHDAY_VALUE](#BIRTHDAY-VALUE) | The string value for the 'Birthday' category. |
| [CUSTOM_VALUE](#CUSTOM-VALUE) | The string value for the 'Custom' category. |
## Methods

| Method | Description |
| --- | --- |
| [equals(EventCategory other)](#equals-com.aspose.email.EventCategory-) | Determines whether the specified category is equal to the current one. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getAnniversary()](#getAnniversary--) | Gets the category of the wedding anniversary of the contact. |
| [getBirthday()](#getBirthday--) | Gets the category of the birthday of the contact. |
| [getClass()](#getClass--) |  |
| [getCustom()](#getCustom--) | Gets the 'Custom' category with an empty description. |
| [getDescription()](#getDescription--) | Gets the description for the 'Custom' category of an event. |
| [getValue()](#getValue--) | Gets the category of an event. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(EventCategory a, EventCategory b)](#op-Equality-com.aspose.email.EventCategory-com.aspose.email.EventCategory-) | Determines whether the specified categories are equal. |
| [op_Inequality(EventCategory a, EventCategory b)](#op-Inequality-com.aspose.email.EventCategory-com.aspose.email.EventCategory-) | Determines whether the specified categories are not equal. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EventCategory(String description) {#EventCategory-java.lang.String-}
```
public EventCategory(String description)
```


Initializes a new instance of the [EventCategory](../../com.aspose.email/eventcategory) class with the 'Custom' category and the specified description.

Use this constructor for a kind of event that neither \#getBirthday().getBirthday() nor \#getAnniversary().getAnniversary() covers, for example "Graduation".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| description | java.lang.String | The description for the 'Custom' category of an event. |

### ANNIVERSARY_VALUE {#ANNIVERSARY-VALUE}
```
public static final String ANNIVERSARY_VALUE
```


The string value for the 'Anniversary' category.

### BIRTHDAY_VALUE {#BIRTHDAY-VALUE}
```
public static final String BIRTHDAY_VALUE
```


The string value for the 'Birthday' category.

### CUSTOM_VALUE {#CUSTOM-VALUE}
```
public static final String CUSTOM_VALUE
```


The string value for the 'Custom' category.

### equals(EventCategory other) {#equals-com.aspose.email.EventCategory-}
```
public boolean equals(EventCategory other)
```


Determines whether the specified category is equal to the current one.

Two 'Custom' categories are equal only when their descriptions are also equal, since the description is part of the string representation of an event category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [EventCategory](../../com.aspose.email/eventcategory) | The category to compare with the current one. |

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
boolean -  true  if  obj  is a [EventCategory](../../com.aspose.email/eventcategory) with the same string representation as this one; otherwise,  false .
### getAnniversary() {#getAnniversary--}
```
public static EventCategory getAnniversary()
```


Gets the category of the wedding anniversary of the contact.

**Returns:**
[EventCategory](../../com.aspose.email/eventcategory) - An [EventCategory](../../com.aspose.email/eventcategory) whose \#getValue().getValue() is "Anniversary".
### getBirthday() {#getBirthday--}
```
public static EventCategory getBirthday()
```


Gets the category of the birthday of the contact.

**Returns:**
[EventCategory](../../com.aspose.email/eventcategory) - An [EventCategory](../../com.aspose.email/eventcategory) whose \#getValue().getValue() is "Birthday".
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCustom() {#getCustom--}
```
public static EventCategory getCustom()
```


Gets the 'Custom' category with an empty description.

To give the custom category a name of its own, create an instance with [EventCategory](../../com.aspose.email/eventcategory) instead.

**Returns:**
[EventCategory](../../com.aspose.email/eventcategory) - An [EventCategory](../../com.aspose.email/eventcategory) whose \#getValue().getValue() is "Custom".
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the description for the 'Custom' category of an event.

**Returns:**
java.lang.String - The name given to a custom category, or an empty string for one of the predefined categories.
### getValue() {#getValue--}
```
public final String getValue()
```


Gets the category of an event.

**Returns:**
java.lang.String - "Birthday", "Anniversary", or "Custom" for a category created with [EventCategory](../../com.aspose.email/eventcategory).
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




### op_Equality(EventCategory a, EventCategory b) {#op-Equality-com.aspose.email.EventCategory-com.aspose.email.EventCategory-}
```
public static boolean op_Equality(EventCategory a, EventCategory b)
```


Determines whether the specified categories are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [EventCategory](../../com.aspose.email/eventcategory) | The first category to compare. |
| b | [EventCategory](../../com.aspose.email/eventcategory) | The second category to compare. |

**Returns:**
boolean -  true  if both categories have the same string representation, or both are  null ; otherwise,  false .
### op_Inequality(EventCategory a, EventCategory b) {#op-Inequality-com.aspose.email.EventCategory-com.aspose.email.EventCategory-}
```
public static boolean op_Inequality(EventCategory a, EventCategory b)
```


Determines whether the specified categories are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [EventCategory](../../com.aspose.email/eventcategory) | The first category to compare. |
| b | [EventCategory](../../com.aspose.email/eventcategory) | The second category to compare. |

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

