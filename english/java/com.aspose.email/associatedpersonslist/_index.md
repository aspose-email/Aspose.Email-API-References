---
title: AssociatedPersonsList
second_title: Aspose.Email for Java API Reference
description: A collection of  objects for a contact.
type: docs
weight: 63
url: /java/com.aspose.email/associatedpersonslist/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericList
```
public class AssociatedPersonsList implements System.Collections.Generic.IGenericList<AssociatedPerson>
```

A collection of [AssociatedPerson](../../com.aspose.email/associatedperson) objects for a contact.

This class provides a strongly-typed list of the people related to a contact, with convenience properties for the common relations (spouse, children, parents, siblings, friend, relative, manager, assistant, referred by, partner and domestic partner). Each relation can have one preferred person, marked with [AssociatedPerson.getPrefered()](../../com.aspose.email/associatedperson\#getPrefered--) set to  true , which is the one the convenience properties return.

Use [Contact.getAssociatedPersons()](../../com.aspose.email/contact\#getAssociatedPersons--) to access the associated persons of a contact.

```

 Contact contact = new Contact();

 // Set the common relations through the convenience properties
 contact.getAssociatedPersons().setSpouse("Jane Doe");
 contact.getAssociatedPersons().setManager("Richard Roe");

 // Add a person whose relation none of the predefined categories covers
 AssociatedPerson mentor = new AssociatedPerson();
 mentor.setName("Mary Major");
 mentor.setCategory(new AssociatedPersonCategory("Mentor"));
 mentor.setPrefered(true);
 contact.getAssociatedPersons().add(mentor);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [AssociatedPersonsList()](#AssociatedPersonsList--) | Initializes a new, empty instance of the [AssociatedPersonsList](../../com.aspose.email/associatedpersonslist) class. |
## Methods

| Method | Description |
| --- | --- |
| [add(AssociatedPerson value)](#add-com.aspose.email.AssociatedPerson-) | Adds an associated person to the end of the list. |
| [addItem(AssociatedPerson value)](#addItem-com.aspose.email.AssociatedPerson-) |  |
| [clear()](#clear--) | Removes all items from the list. |
| [contains(AssociatedPerson value)](#contains-com.aspose.email.AssociatedPerson-) | Determines whether the list contains a specific value. |
| [containsItem(AssociatedPerson value)](#containsItem-com.aspose.email.AssociatedPerson-) |  |
| [copyTo(AssociatedPerson[] array, int index)](#copyTo-com.aspose.email.AssociatedPerson---int-) | Copies the elements to an array, starting at a particular array index. |
| [copyToTArray(AssociatedPerson[] array, int index)](#copyToTArray-com.aspose.email.AssociatedPerson---int-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssistant()](#getAssistant--) | Gets the name of the assistant of the contact. |
| [getBrother()](#getBrother--) | Gets the name of a brother of the contact. |
| [getChild()](#getChild--) | Gets the name of a child of the contact. |
| [getClass()](#getClass--) |  |
| [getDomesticPartner()](#getDomesticPartner--) | Gets the name of the domestic partner of the contact. |
| [getFather()](#getFather--) | Gets the name of the father of the contact. |
| [getFriend()](#getFriend--) | Gets the name of a friend of the contact. |
| [getManager()](#getManager--) | Gets the name of the manager of the contact. |
| [getMother()](#getMother--) | Gets the name of the mother of the contact. |
| [getParent()](#getParent--) | Gets the name of a parent of the contact. |
| [getPartner()](#getPartner--) | Gets the name of a business partner of the contact. |
| [getReferredBy()](#getReferredBy--) | Gets the name of the person who referred the contact. |
| [getRelative()](#getRelative--) | Gets the name of a relative of the contact. |
| [getSister()](#getSister--) | Gets the name of a sister of the contact. |
| [getSpouse()](#getSpouse--) | Gets the name of the spouse of the contact. |
| [getSyncRoot()](#getSyncRoot--) | Gets an object that can be used to synchronize access to the collection. |
| [get_Item(int index)](#get-Item-int-) | Gets the element at the specified index. |
| [hashCode()](#hashCode--) |  |
| [indexOf(AssociatedPerson value)](#indexOf-com.aspose.email.AssociatedPerson-) | Determines the index of a specific item in the list. |
| [indexOfItem(AssociatedPerson value)](#indexOfItem-com.aspose.email.AssociatedPerson-) |  |
| [insert(int index, AssociatedPerson value)](#insert-int-com.aspose.email.AssociatedPerson-) | Inserts an item to the list at the specified index. |
| [insertItem(int index, AssociatedPerson value)](#insertItem-int-com.aspose.email.AssociatedPerson-) |  |
| [isReadOnly()](#isReadOnly--) | Gets a value indicating whether the list is read-only. |
| [isSynchronized()](#isSynchronized--) | Gets a value indicating whether access to the collection is synchronized (thread safe). |
| [iterator()](#iterator--) | Returns an enumerator that iterates through a collection. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(AssociatedPerson value)](#remove-com.aspose.email.AssociatedPerson-) | Removes the first occurrence of a specific associated person from the list. |
| [removeAt(int index)](#removeAt-int-) | Removes the list item at the specified index. |
| [removeItem(AssociatedPerson value)](#removeItem-com.aspose.email.AssociatedPerson-) |  |
| [setAssistant(String value)](#setAssistant-java.lang.String-) | Sets the name of the assistant of the contact. |
| [setBrother(String value)](#setBrother-java.lang.String-) | Sets the name of a brother of the contact. |
| [setChild(String value)](#setChild-java.lang.String-) | Sets the name of a child of the contact. |
| [setDomesticPartner(String value)](#setDomesticPartner-java.lang.String-) | Sets the name of the domestic partner of the contact. |
| [setFather(String value)](#setFather-java.lang.String-) | Sets the name of the father of the contact. |
| [setFriend(String value)](#setFriend-java.lang.String-) | Sets the name of a friend of the contact. |
| [setManager(String value)](#setManager-java.lang.String-) | Sets the name of the manager of the contact. |
| [setMother(String value)](#setMother-java.lang.String-) | Sets the name of the mother of the contact. |
| [setParent(String value)](#setParent-java.lang.String-) | Sets the name of a parent of the contact. |
| [setPartner(String value)](#setPartner-java.lang.String-) | Sets the name of a business partner of the contact. |
| [setReferredBy(String value)](#setReferredBy-java.lang.String-) | Sets the name of the person who referred the contact. |
| [setRelative(String value)](#setRelative-java.lang.String-) | Sets the name of a relative of the contact. |
| [setSister(String value)](#setSister-java.lang.String-) | Sets the name of a sister of the contact. |
| [setSpouse(String value)](#setSpouse-java.lang.String-) | Sets the name of the spouse of the contact. |
| [set_Item(int index, AssociatedPerson value)](#set-Item-int-com.aspose.email.AssociatedPerson-) | Sets the element at the specified index. |
| [size()](#size--) | Gets the number of elements contained in the collection. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AssociatedPersonsList() {#AssociatedPersonsList--}
```
public AssociatedPersonsList()
```


Initializes a new, empty instance of the [AssociatedPersonsList](../../com.aspose.email/associatedpersonslist) class.

### add(AssociatedPerson value) {#add-com.aspose.email.AssociatedPerson-}
```
public final void add(AssociatedPerson value)
```


Adds an associated person to the end of the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) | The associated person to add to the list. |

### addItem(AssociatedPerson value) {#addItem-com.aspose.email.AssociatedPerson-}
```
public void addItem(AssociatedPerson value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) |  |

### clear() {#clear--}
```
public final void clear()
```


Removes all items from the list.

### contains(AssociatedPerson value) {#contains-com.aspose.email.AssociatedPerson-}
```
public final boolean contains(AssociatedPerson value)
```


Determines whether the list contains a specific value.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) | The object to locate in the list. |

**Returns:**
boolean -  true  if the object is found in the list; otherwise,  false .
### containsItem(AssociatedPerson value) {#containsItem-com.aspose.email.AssociatedPerson-}
```
public boolean containsItem(AssociatedPerson value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) |  |

**Returns:**
boolean
### copyTo(AssociatedPerson[] array, int index) {#copyTo-com.aspose.email.AssociatedPerson---int-}
```
public final void copyTo(AssociatedPerson[] array, int index)
```


Copies the elements to an array, starting at a particular array index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [AssociatedPerson\[\]](../../com.aspose.email/associatedperson) | The one-dimensional array that is the destination of the elements copied from the collection. The array must have zero-based indexing. |
| index | int | The zero-based index in  array  at which copying begins. |

### copyToTArray(AssociatedPerson[] array, int index) {#copyToTArray-com.aspose.email.AssociatedPerson---int-}
```
public void copyToTArray(AssociatedPerson[] array, int index)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [AssociatedPerson\[\]](../../com.aspose.email/associatedperson) |  |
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
### getAssistant() {#getAssistant--}
```
public final String getAssistant()
```


Gets the name of the assistant of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getAssistant()](../../com.aspose.email/associatedpersoncategory\#getAssistant--) category, or  null  when the contact has none.
### getBrother() {#getBrother--}
```
public final String getBrother()
```


Gets the name of a brother of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getBrother()](../../com.aspose.email/associatedpersoncategory\#getBrother--) category, or  null  when the contact has none.
### getChild() {#getChild--}
```
public final String getChild()
```


Gets the name of a child of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getChild()](../../com.aspose.email/associatedpersoncategory\#getChild--) category, or  null  when the contact has none.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDomesticPartner() {#getDomesticPartner--}
```
public final String getDomesticPartner()
```


Gets the name of the domestic partner of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getDomesticPartner()](../../com.aspose.email/associatedpersoncategory\#getDomesticPartner--) category, or  null  when the contact has none.
### getFather() {#getFather--}
```
public final String getFather()
```


Gets the name of the father of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getFather()](../../com.aspose.email/associatedpersoncategory\#getFather--) category, or  null  when the contact has none.
### getFriend() {#getFriend--}
```
public final String getFriend()
```


Gets the name of a friend of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getFriend()](../../com.aspose.email/associatedpersoncategory\#getFriend--) category, or  null  when the contact has none.
### getManager() {#getManager--}
```
public final String getManager()
```


Gets the name of the manager of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getManager()](../../com.aspose.email/associatedpersoncategory\#getManager--) category, or  null  when the contact has none.
### getMother() {#getMother--}
```
public final String getMother()
```


Gets the name of the mother of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getMother()](../../com.aspose.email/associatedpersoncategory\#getMother--) category, or  null  when the contact has none.
### getParent() {#getParent--}
```
public final String getParent()
```


Gets the name of a parent of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getParent()](../../com.aspose.email/associatedpersoncategory\#getParent--) category, or  null  when the contact has none.
### getPartner() {#getPartner--}
```
public final String getPartner()
```


Gets the name of a business partner of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getPartner()](../../com.aspose.email/associatedpersoncategory\#getPartner--) category, or  null  when the contact has none.
### getReferredBy() {#getReferredBy--}
```
public final String getReferredBy()
```


Gets the name of the person who referred the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getReferredBy()](../../com.aspose.email/associatedpersoncategory\#getReferredBy--) category, or  null  when the contact has none.
### getRelative() {#getRelative--}
```
public final String getRelative()
```


Gets the name of a relative of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getRelative()](../../com.aspose.email/associatedpersoncategory\#getRelative--) category, or  null  when the contact has none.
### getSister() {#getSister--}
```
public final String getSister()
```


Gets the name of a sister of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getSister()](../../com.aspose.email/associatedpersoncategory\#getSister--) category, or  null  when the contact has none.
### getSpouse() {#getSpouse--}
```
public final String getSpouse()
```


Gets the name of the spouse of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The name of the preferred person in the [AssociatedPersonCategory.getSpouse()](../../com.aspose.email/associatedpersoncategory\#getSpouse--) category, or  null  when the contact has none.
### getSyncRoot() {#getSyncRoot--}
```
public final Object getSyncRoot()
```


Gets an object that can be used to synchronize access to the collection.

**Returns:**
java.lang.Object - An object that can be used to synchronize access to the collection.
### get_Item(int index) {#get-Item-int-}
```
public final AssociatedPerson get_Item(int index)
```


Gets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get. |

**Returns:**
[AssociatedPerson](../../com.aspose.email/associatedperson) - The element at the specified index.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(AssociatedPerson value) {#indexOf-com.aspose.email.AssociatedPerson-}
```
public final int indexOf(AssociatedPerson value)
```


Determines the index of a specific item in the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) | The object to locate in the list. |

**Returns:**
int - The index of  value  if found in the list; otherwise, -1.
### indexOfItem(AssociatedPerson value) {#indexOfItem-com.aspose.email.AssociatedPerson-}
```
public int indexOfItem(AssociatedPerson value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) |  |

**Returns:**
int
### insert(int index, AssociatedPerson value) {#insert-int-com.aspose.email.AssociatedPerson-}
```
public final void insert(int index, AssociatedPerson value)
```


Inserts an item to the list at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which  value  should be inserted. |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) | The object to insert into the list. |

### insertItem(int index, AssociatedPerson value) {#insertItem-int-com.aspose.email.AssociatedPerson-}
```
public void insertItem(int index, AssociatedPerson value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) |  |

### isReadOnly() {#isReadOnly--}
```
public final boolean isReadOnly()
```


Gets a value indicating whether the list is read-only.

**Returns:**
boolean -  true  if the list is read-only; otherwise,  false .
### isSynchronized() {#isSynchronized--}
```
public final boolean isSynchronized()
```


Gets a value indicating whether access to the collection is synchronized (thread safe).

**Returns:**
boolean -  true  if access to the collection is synchronized (thread safe); otherwise,  false .
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<AssociatedPerson> iterator()
```


Returns an enumerator that iterates through a collection.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.AssociatedPerson> - An enumerator that can be used to iterate through the collection.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(AssociatedPerson value) {#remove-com.aspose.email.AssociatedPerson-}
```
public final boolean remove(AssociatedPerson value)
```


Removes the first occurrence of a specific associated person from the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) | The associated person to remove from the list. |

**Returns:**
boolean -  true  if the person was found and removed; otherwise,  false .
### removeAt(int index) {#removeAt-int-}
```
public final void removeAt(int index)
```


Removes the list item at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

### removeItem(AssociatedPerson value) {#removeItem-com.aspose.email.AssociatedPerson-}
```
public boolean removeItem(AssociatedPerson value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) |  |

**Returns:**
boolean
### setAssistant(String value) {#setAssistant-java.lang.String-}
```
public final void setAssistant(String value)
```


Sets the name of the assistant of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getAssistant()](../../com.aspose.email/associatedpersoncategory\#getAssistant--) category, or  null  when the contact has none. |

### setBrother(String value) {#setBrother-java.lang.String-}
```
public final void setBrother(String value)
```


Sets the name of a brother of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getBrother()](../../com.aspose.email/associatedpersoncategory\#getBrother--) category, or  null  when the contact has none. |

### setChild(String value) {#setChild-java.lang.String-}
```
public final void setChild(String value)
```


Sets the name of a child of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getChild()](../../com.aspose.email/associatedpersoncategory\#getChild--) category, or  null  when the contact has none. |

### setDomesticPartner(String value) {#setDomesticPartner-java.lang.String-}
```
public final void setDomesticPartner(String value)
```


Sets the name of the domestic partner of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getDomesticPartner()](../../com.aspose.email/associatedpersoncategory\#getDomesticPartner--) category, or  null  when the contact has none. |

### setFather(String value) {#setFather-java.lang.String-}
```
public final void setFather(String value)
```


Sets the name of the father of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getFather()](../../com.aspose.email/associatedpersoncategory\#getFather--) category, or  null  when the contact has none. |

### setFriend(String value) {#setFriend-java.lang.String-}
```
public final void setFriend(String value)
```


Sets the name of a friend of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getFriend()](../../com.aspose.email/associatedpersoncategory\#getFriend--) category, or  null  when the contact has none. |

### setManager(String value) {#setManager-java.lang.String-}
```
public final void setManager(String value)
```


Sets the name of the manager of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getManager()](../../com.aspose.email/associatedpersoncategory\#getManager--) category, or  null  when the contact has none. |

### setMother(String value) {#setMother-java.lang.String-}
```
public final void setMother(String value)
```


Sets the name of the mother of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getMother()](../../com.aspose.email/associatedpersoncategory\#getMother--) category, or  null  when the contact has none. |

### setParent(String value) {#setParent-java.lang.String-}
```
public final void setParent(String value)
```


Sets the name of a parent of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getParent()](../../com.aspose.email/associatedpersoncategory\#getParent--) category, or  null  when the contact has none. |

### setPartner(String value) {#setPartner-java.lang.String-}
```
public final void setPartner(String value)
```


Sets the name of a business partner of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getPartner()](../../com.aspose.email/associatedpersoncategory\#getPartner--) category, or  null  when the contact has none. |

### setReferredBy(String value) {#setReferredBy-java.lang.String-}
```
public final void setReferredBy(String value)
```


Sets the name of the person who referred the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getReferredBy()](../../com.aspose.email/associatedpersoncategory\#getReferredBy--) category, or  null  when the contact has none. |

### setRelative(String value) {#setRelative-java.lang.String-}
```
public final void setRelative(String value)
```


Sets the name of a relative of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getRelative()](../../com.aspose.email/associatedpersoncategory\#getRelative--) category, or  null  when the contact has none. |

### setSister(String value) {#setSister-java.lang.String-}
```
public final void setSister(String value)
```


Sets the name of a sister of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getSister()](../../com.aspose.email/associatedpersoncategory\#getSister--) category, or  null  when the contact has none. |

### setSpouse(String value) {#setSpouse-java.lang.String-}
```
public final void setSpouse(String value)
```


Sets the name of the spouse of the contact.

Setting this property adds a new preferred [AssociatedPerson](../../com.aspose.email/associatedperson) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the preferred person in the [AssociatedPersonCategory.getSpouse()](../../com.aspose.email/associatedpersoncategory\#getSpouse--) category, or  null  when the contact has none. |

### set_Item(int index, AssociatedPerson value) {#set-Item-int-com.aspose.email.AssociatedPerson-}
```
public final void set_Item(int index, AssociatedPerson value)
```


Sets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to set. |
| value | [AssociatedPerson](../../com.aspose.email/associatedperson) | The element at the specified index. |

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

