---
title: CustomerEvent
second_title: Aspose.Email for Java API Reference
description: Represents a personal event of a contact such as a birthday or a wedding anniversary.
type: docs
weight: 133
url: /java/com.aspose.email/customerevent/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Comparable, com.aspose.ms.System.IEquatable
```
public class CustomerEvent implements Comparable<CustomerEvent>, System.IEquatable<CustomerEvent>
```

Represents a personal event of a contact, such as a birthday or a wedding anniversary.

An event pairs a date with an [EventCategory](../../com.aspose.email/eventcategory) that says what the date stands for. The events of a contact are kept in [Contact.getEvents()](../../com.aspose.email/contact\#getEvents--), which also exposes the birthday and the wedding anniversary directly.

Events are compared and sorted by their date, so a list of them can be ordered chronologically.

```

 Contact contact = new Contact();

 CustomerEvent birthday = new CustomerEvent();
 birthday.setCategory(EventCategory.getBirthday());
 birthday.setDate(new java.util.GregorianCalendar(1980, java.util.Calendar.MAY, 17).getTime());
 contact.getEvents().add(birthday);

 CustomerEvent graduation = new CustomerEvent();
 graduation.setCategory(new EventCategory("Graduation"));
 graduation.setDate(new java.util.GregorianCalendar(2003, java.util.Calendar.JUNE, 20).getTime());
 contact.getEvents().add(graduation);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [CustomerEvent()](#CustomerEvent--) |  |
## Methods

| Method | Description |
| --- | --- |
| [compareTo(CustomerEvent obj)](#compareTo-com.aspose.email.CustomerEvent-) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [equals(CustomerEvent obj)](#equals-com.aspose.email.CustomerEvent-) | Determines whether the specified event is equal to the current one. |
| [equals(CustomerEvent x, CustomerEvent y)](#equals-com.aspose.email.CustomerEvent-com.aspose.email.CustomerEvent-) | Determines whether the specified events are considered equal. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getCategory()](#getCategory--) | Gets the category of the event. |
| [getClass()](#getClass--) |  |
| [getDate()](#getDate--) | Gets a date and time for an event. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [hashCode(CustomerEvent obj)](#hashCode-com.aspose.email.CustomerEvent-) | Returns a hash code for the specified event. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(CustomerEvent a, CustomerEvent b)](#op-Equality-com.aspose.email.CustomerEvent-com.aspose.email.CustomerEvent-) | Determines whether the specified events are equal. |
| [op_Inequality(CustomerEvent a, CustomerEvent b)](#op-Inequality-com.aspose.email.CustomerEvent-com.aspose.email.CustomerEvent-) | Determines whether the specified events are not equal. |
| [setCategory(EventCategory value)](#setCategory-com.aspose.email.EventCategory-) | Sets the category of the event. |
| [setDate(Date value)](#setDate-java.util.Date-) | Sets a date and time for an event. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CustomerEvent() {#CustomerEvent--}
```
public CustomerEvent()
```


### compareTo(CustomerEvent obj) {#compareTo-com.aspose.email.CustomerEvent-}
```
public int compareTo(CustomerEvent obj)
```


Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

Only \#getDate().getDate() is taken into account, so two events of different categories that fall on the same date compare as equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [CustomerEvent](../../com.aspose.email/customerevent) | An object to compare with this instance, or  null . |

**Returns:**
int - A value less than zero when this event is earlier than  obj , zero when both fall on the same date, and a value greater than zero when this event is later or  obj  is  null .
### equals(CustomerEvent obj) {#equals-com.aspose.email.CustomerEvent-}
```
public final boolean equals(CustomerEvent obj)
```


Determines whether the specified event is equal to the current one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [CustomerEvent](../../com.aspose.email/customerevent) | The event to compare with the current one. |

**Returns:**
boolean -  true  if both events have the same category and date; otherwise,  false .
### equals(CustomerEvent x, CustomerEvent y) {#equals-com.aspose.email.CustomerEvent-com.aspose.email.CustomerEvent-}
```
public final boolean equals(CustomerEvent x, CustomerEvent y)
```


Determines whether the specified events are considered equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| x | [CustomerEvent](../../com.aspose.email/customerevent) | The first event to compare. |
| y | [CustomerEvent](../../com.aspose.email/customerevent) | The second event to compare. |

**Returns:**
boolean -  true  if the events are considered equal, or both are  null ; otherwise,  false .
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
boolean -  true  if  obj  is a [CustomerEvent](../../com.aspose.email/customerevent) with the same category and date; otherwise,  false .
### getCategory() {#getCategory--}
```
public final EventCategory getCategory()
```


Gets the category of the event.

**Returns:**
[EventCategory](../../com.aspose.email/eventcategory) - An [EventCategory](../../com.aspose.email/eventcategory) that says what the date stands for, such as [EventCategory.getBirthday()](../../com.aspose.email/eventcategory\#getBirthday--).
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDate() {#getDate--}
```
public final Date getDate()
```


Gets a date and time for an event.

**Returns:**
java.util.Date - The date the event falls on. The time part is usually left unset.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returns a hash code for this object.

**Returns:**
int - A hash code calculated from the date of the event.
### hashCode(CustomerEvent obj) {#hashCode-com.aspose.email.CustomerEvent-}
```
public final int hashCode(CustomerEvent obj)
```


Returns a hash code for the specified event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [CustomerEvent](../../com.aspose.email/customerevent) | The event for which a hash code is to be returned. |

**Returns:**
int - A hash code calculated from the date of the event.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(CustomerEvent a, CustomerEvent b) {#op-Equality-com.aspose.email.CustomerEvent-com.aspose.email.CustomerEvent-}
```
public static boolean op_Equality(CustomerEvent a, CustomerEvent b)
```


Determines whether the specified events are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [CustomerEvent](../../com.aspose.email/customerevent) | The first event to compare. |
| b | [CustomerEvent](../../com.aspose.email/customerevent) | The second event to compare. |

**Returns:**
boolean -  true  if both events have the same category and date, or both are  null ; otherwise,  false .
### op_Inequality(CustomerEvent a, CustomerEvent b) {#op-Inequality-com.aspose.email.CustomerEvent-com.aspose.email.CustomerEvent-}
```
public static boolean op_Inequality(CustomerEvent a, CustomerEvent b)
```


Determines whether the specified events are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [CustomerEvent](../../com.aspose.email/customerevent) | The first event to compare. |
| b | [CustomerEvent](../../com.aspose.email/customerevent) | The second event to compare. |

**Returns:**
boolean -  true  if the events differ in category or date; otherwise,  false .
### setCategory(EventCategory value) {#setCategory-com.aspose.email.EventCategory-}
```
public final void setCategory(EventCategory value)
```


Sets the category of the event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EventCategory](../../com.aspose.email/eventcategory) | An [EventCategory](../../com.aspose.email/eventcategory) that says what the date stands for, such as [EventCategory.getBirthday()](../../com.aspose.email/eventcategory\#getBirthday--). |

### setDate(Date value) {#setDate-java.util.Date-}
```
public final void setDate(Date value)
```


Sets a date and time for an event.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date the event falls on. The time part is usually left unset. |

### toString() {#toString--}
```
public String toString()
```


Returns a string that represents the current object.

**Returns:**
java.lang.String - The category of the event and its date, separated by a colon.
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

