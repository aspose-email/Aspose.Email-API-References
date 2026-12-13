---
title: EventList
second_title: Aspose.Email for Java API Reference
description: A collection of  objects for a contact.
type: docs
weight: 187
url: /java/com.aspose.email/eventlist/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericList
```
public class EventList implements System.Collections.Generic.IGenericList<CustomerEvent>
```

A collection of [CustomerEvent](../../com.aspose.email/customerevent) objects for a contact.

This class provides a strongly-typed list of personal events with convenience properties for the two most common ones, \#getBirthday().getBirthday() and \#getAnniversary().getAnniversary(). Any other kind of event is added as a [CustomerEvent](../../com.aspose.email/customerevent) with a category of its own.

Use [Contact.getEvents()](../../com.aspose.email/contact\#getEvents--) to access the events of a contact.

```

 Contact contact = new Contact();

 // Set the birthday and the wedding anniversary
 contact.getEvents().setBirthday(new java.util.GregorianCalendar(1980, java.util.Calendar.MAY, 17).getTime());
 contact.getEvents().setAnniversary(new java.util.GregorianCalendar(2005, java.util.Calendar.AUGUST, 2).getTime());

 // Add an event of a custom kind
 CustomerEvent graduation = new CustomerEvent();
 graduation.setCategory(new EventCategory("Graduation"));
 graduation.setDate(new java.util.GregorianCalendar(2003, java.util.Calendar.JUNE, 20).getTime());
 contact.getEvents().add(graduation);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [EventList()](#EventList--) |  |
## Methods

| Method | Description |
| --- | --- |
| [add(CustomerEvent value)](#add-com.aspose.email.CustomerEvent-) | Adds an event to the end of the list. |
| [addItem(CustomerEvent value)](#addItem-com.aspose.email.CustomerEvent-) |  |
| [clear()](#clear--) | Removes all items from the list. |
| [contains(CustomerEvent value)](#contains-com.aspose.email.CustomerEvent-) | Determines whether the list contains a specific value. |
| [containsItem(CustomerEvent value)](#containsItem-com.aspose.email.CustomerEvent-) |  |
| [copyTo(CustomerEvent[] array, int index)](#copyTo-com.aspose.email.CustomerEvent---int-) | Copies the elements to an array, starting at a particular array index. |
| [copyToTArray(CustomerEvent[] array, int index)](#copyToTArray-com.aspose.email.CustomerEvent---int-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAnniversary()](#getAnniversary--) | Gets the wedding anniversary of the contact. |
| [getBirthday()](#getBirthday--) | Gets the birthday of the contact. |
| [getClass()](#getClass--) |  |
| [get_Item(int index)](#get-Item-int-) | Gets the element at the specified index. |
| [hashCode()](#hashCode--) |  |
| [indexOf(CustomerEvent value)](#indexOf-com.aspose.email.CustomerEvent-) | Determines the index of a specific item in the list. |
| [indexOfItem(CustomerEvent value)](#indexOfItem-com.aspose.email.CustomerEvent-) |  |
| [insert(int index, CustomerEvent value)](#insert-int-com.aspose.email.CustomerEvent-) | Inserts an item to the list at the specified index. |
| [insertItem(int index, CustomerEvent value)](#insertItem-int-com.aspose.email.CustomerEvent-) |  |
| [isReadOnly()](#isReadOnly--) | Gets a value indicating whether the list is read-only. |
| [iterator()](#iterator--) | Returns an iterator that iterates through a collection. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(CustomerEvent value)](#remove-com.aspose.email.CustomerEvent-) | Removes the first occurrence of a specific event from the list. |
| [removeAt(int index)](#removeAt-int-) | Removes the list item at the specified index. |
| [removeItem(CustomerEvent value)](#removeItem-com.aspose.email.CustomerEvent-) |  |
| [setAnniversary(Date value)](#setAnniversary-java.util.Date-) | Sets the wedding anniversary of the contact. |
| [setBirthday(Date value)](#setBirthday-java.util.Date-) | Sets the birthday of the contact. |
| [set_Item(int index, CustomerEvent value)](#set-Item-int-com.aspose.email.CustomerEvent-) | Sets the element at the specified index. |
| [size()](#size--) | Gets the number of elements contained in the collection. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EventList() {#EventList--}
```
public EventList()
```


### add(CustomerEvent value) {#add-com.aspose.email.CustomerEvent-}
```
public final void add(CustomerEvent value)
```


Adds an event to the end of the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) | The event to add to the list. |

### addItem(CustomerEvent value) {#addItem-com.aspose.email.CustomerEvent-}
```
public void addItem(CustomerEvent value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) |  |

### clear() {#clear--}
```
public final void clear()
```


Removes all items from the list.

### contains(CustomerEvent value) {#contains-com.aspose.email.CustomerEvent-}
```
public final boolean contains(CustomerEvent value)
```


Determines whether the list contains a specific value.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) | The object to locate in the list. |

**Returns:**
boolean -  true  if the object is found in the list; otherwise,  false .
### containsItem(CustomerEvent value) {#containsItem-com.aspose.email.CustomerEvent-}
```
public boolean containsItem(CustomerEvent value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) |  |

**Returns:**
boolean
### copyTo(CustomerEvent[] array, int index) {#copyTo-com.aspose.email.CustomerEvent---int-}
```
public final void copyTo(CustomerEvent[] array, int index)
```


Copies the elements to an array, starting at a particular array index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [CustomerEvent\[\]](../../com.aspose.email/customerevent) | The one-dimensional array that is the destination of the elements copied from collections. The array must have zero-based indexing. |
| index | int | The zero-based index in array at which copying begins. |

### copyToTArray(CustomerEvent[] array, int index) {#copyToTArray-com.aspose.email.CustomerEvent---int-}
```
public void copyToTArray(CustomerEvent[] array, int index)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [CustomerEvent\[\]](../../com.aspose.email/customerevent) |  |
| index | int |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAnniversary() {#getAnniversary--}
```
public final Date getAnniversary()
```


Gets the wedding anniversary of the contact.

Setting a date replaces the anniversary already in the list and moves it to the front; assigning  null  removes it.

**Returns:**
java.util.Date - The date of the first event in the [EventCategory.getAnniversary()](../../com.aspose.email/eventcategory\#getAnniversary--) category, or  null  when the contact has none.
### getBirthday() {#getBirthday--}
```
public final Date getBirthday()
```


Gets the birthday of the contact.

Setting a date replaces the birthday already in the list and moves it to the front; assigning  null  removes it.

**Returns:**
java.util.Date - The date of the first event in the [EventCategory.getBirthday()](../../com.aspose.email/eventcategory\#getBirthday--) category, or  null  when the contact has none.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### get_Item(int index) {#get-Item-int-}
```
public final CustomerEvent get_Item(int index)
```


Gets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get. |

**Returns:**
[CustomerEvent](../../com.aspose.email/customerevent) - The element at the specified index.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(CustomerEvent value) {#indexOf-com.aspose.email.CustomerEvent-}
```
public final int indexOf(CustomerEvent value)
```


Determines the index of a specific item in the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) | The object to locate in the list. |

**Returns:**
int - The index of  value  if found in the list; otherwise, -1.
### indexOfItem(CustomerEvent value) {#indexOfItem-com.aspose.email.CustomerEvent-}
```
public int indexOfItem(CustomerEvent value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) |  |

**Returns:**
int
### insert(int index, CustomerEvent value) {#insert-int-com.aspose.email.CustomerEvent-}
```
public final void insert(int index, CustomerEvent value)
```


Inserts an item to the list at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which  value  should be inserted. |
| value | [CustomerEvent](../../com.aspose.email/customerevent) | The object to insert into the list. |

### insertItem(int index, CustomerEvent value) {#insertItem-int-com.aspose.email.CustomerEvent-}
```
public void insertItem(int index, CustomerEvent value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | [CustomerEvent](../../com.aspose.email/customerevent) |  |

### isReadOnly() {#isReadOnly--}
```
public final boolean isReadOnly()
```


Gets a value indicating whether the list is read-only.

**Returns:**
boolean -  true  if the list is read-only; otherwise,  false .
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<CustomerEvent> iterator()
```


Returns an iterator that iterates through a collection.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.CustomerEvent> - An iterator that can be used to iterate through the collection.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(CustomerEvent value) {#remove-com.aspose.email.CustomerEvent-}
```
public final boolean remove(CustomerEvent value)
```


Removes the first occurrence of a specific event from the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) | The event to remove from the list. |

**Returns:**
boolean -  true  if the event was found and removed; otherwise,  false .
### removeAt(int index) {#removeAt-int-}
```
public final void removeAt(int index)
```


Removes the list item at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

### removeItem(CustomerEvent value) {#removeItem-com.aspose.email.CustomerEvent-}
```
public boolean removeItem(CustomerEvent value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CustomerEvent](../../com.aspose.email/customerevent) |  |

**Returns:**
boolean
### setAnniversary(Date value) {#setAnniversary-java.util.Date-}
```
public final void setAnniversary(Date value)
```


Sets the wedding anniversary of the contact.

Setting a date replaces the anniversary already in the list and moves it to the front; assigning  null  removes it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date of the first event in the [EventCategory.getAnniversary()](../../com.aspose.email/eventcategory\#getAnniversary--) category, or  null  when the contact has none. |

### setBirthday(Date value) {#setBirthday-java.util.Date-}
```
public final void setBirthday(Date value)
```


Sets the birthday of the contact.

Setting a date replaces the birthday already in the list and moves it to the front; assigning  null  removes it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date of the first event in the [EventCategory.getBirthday()](../../com.aspose.email/eventcategory\#getBirthday--) category, or  null  when the contact has none. |

### set_Item(int index, CustomerEvent value) {#set-Item-int-com.aspose.email.CustomerEvent-}
```
public final void set_Item(int index, CustomerEvent value)
```


Sets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to set. |
| value | [CustomerEvent](../../com.aspose.email/customerevent) | The element at the specified index. |

### size() {#size--}
```
public final int size()
```


Gets the number of elements contained in the collection.

**Returns:**
int - The number of elements contained in the collection.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

