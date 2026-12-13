---
title: PhoneNumberList
second_title: Aspose.Email for Java API Reference
description: A collection of  objects for a contact.
type: docs
weight: 595
url: /java/com.aspose.email/phonenumberlist/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericList
```
public class PhoneNumberList implements System.Collections.Generic.IGenericList<PhoneNumber>
```

A collection of [PhoneNumber](../../com.aspose.email/phonenumber) objects for a contact.

This class provides a strongly-typed list of phone numbers with convenience properties for accessing common categories (Home, Work, Mobile, Fax, Pager, etc.). Each category can have one preferred phone number marked with [PhoneNumber.getPrefered()](../../com.aspose.email/phonenumber\#getPrefered--) set to  true .

Use [Contact.getPhoneNumbers()](../../com.aspose.email/contact\#getPhoneNumbers--) to access the phone numbers collection of a contact.

```

 Contact contact = new Contact();

 // Set work phone using convenience property
 contact.getPhoneNumbers().setWork("+1 (555) 123-4567");

 // Set mobile phone using convenience property
 contact.getPhoneNumbers().setMobile("+1 (555) 987-6543");

 // Access phones by category
 String workPhone = contact.getPhoneNumbers().getWork();
 String mobilePhone = contact.getPhoneNumbers().getMobile();
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [PhoneNumberList()](#PhoneNumberList--) |  |
## Methods

| Method | Description |
| --- | --- |
| [add(PhoneNumber value)](#add-com.aspose.email.PhoneNumber-) | Adds a phone number to the end of the list. |
| [addItem(PhoneNumber value)](#addItem-com.aspose.email.PhoneNumber-) |  |
| [clear()](#clear--) | Removes all items from the list. |
| [contains(PhoneNumber value)](#contains-com.aspose.email.PhoneNumber-) | Determines whether the list contains a specific value. |
| [containsItem(PhoneNumber value)](#containsItem-com.aspose.email.PhoneNumber-) |  |
| [copyTo(PhoneNumber[] array, int index)](#copyTo-com.aspose.email.PhoneNumber---int-) | Copies the elements to an array, starting at a particular array index. |
| [copyToTArray(PhoneNumber[] array, int index)](#copyToTArray-com.aspose.email.PhoneNumber---int-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssistant()](#getAssistant--) | Gets the phone number of the assistant of the contact. |
| [getCallback()](#getCallback--) | Gets the callback phone number of the contact. |
| [getCar()](#getCar--) | Gets the car phone number of the contact. |
| [getClass()](#getClass--) |  |
| [getCompany()](#getCompany--) | Gets the main phone number of the company of the contact. |
| [getCustom()](#getCustom--) | Gets the phone number of the contact that has no predefined category. |
| [getFax()](#getFax--) | Gets the fax number of the contact. |
| [getHome()](#getHome--) | Gets the home phone number of the contact. |
| [getHomeFax()](#getHomeFax--) | Gets the home fax number of the contact. |
| [getIsdn()](#getIsdn--) | Gets the ISDN phone number of the contact. |
| [getMobile()](#getMobile--) | Gets the mobile phone number of the contact. |
| [getPager()](#getPager--) | Gets the pager number of the contact. |
| [getPrefered()](#getPrefered--) | Gets the primary phone number of the contact. |
| [getRadio()](#getRadio--) | Gets the radio phone number of the contact. |
| [getTelex()](#getTelex--) | Gets the telex number of the contact. |
| [getTtyTdd()](#getTtyTdd--) | Gets the TTY/TDD number of the contact. |
| [getWork()](#getWork--) | Gets the work phone number of the contact. |
| [getWorkFax()](#getWorkFax--) | Gets the work fax number of the contact. |
| [get_Item(int index)](#get-Item-int-) | Gets the element at the specified index. |
| [hashCode()](#hashCode--) |  |
| [indexOf(PhoneNumber value)](#indexOf-com.aspose.email.PhoneNumber-) | Determines the index of a specific item in the list. |
| [indexOfItem(PhoneNumber value)](#indexOfItem-com.aspose.email.PhoneNumber-) |  |
| [insert(int index, PhoneNumber value)](#insert-int-com.aspose.email.PhoneNumber-) | Inserts an item to the list at the specified index. |
| [insertItem(int index, PhoneNumber value)](#insertItem-int-com.aspose.email.PhoneNumber-) |  |
| [isReadOnly()](#isReadOnly--) | Gets a value indicating whether the list is read-only. |
| [iterator()](#iterator--) | Returns an enumerator that iterates through a collection. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(PhoneNumber value)](#remove-com.aspose.email.PhoneNumber-) | Removes the first occurrence of a specific phone number from the list. |
| [removeAt(int index)](#removeAt-int-) | Removes the list item at the specified index. |
| [removeItem(PhoneNumber value)](#removeItem-com.aspose.email.PhoneNumber-) |  |
| [setAssistant(String value)](#setAssistant-java.lang.String-) | Sets the phone number of the assistant of the contact. |
| [setCallback(String value)](#setCallback-java.lang.String-) | Sets the callback phone number of the contact. |
| [setCar(String value)](#setCar-java.lang.String-) | Sets the car phone number of the contact. |
| [setCompany(String value)](#setCompany-java.lang.String-) | Sets the main phone number of the company of the contact. |
| [setCustom(String value)](#setCustom-java.lang.String-) | Sets the phone number of the contact that has no predefined category. |
| [setFax(String value)](#setFax-java.lang.String-) | Sets the fax number of the contact. |
| [setHome(String value)](#setHome-java.lang.String-) | Sets the home phone number of the contact. |
| [setHomeFax(String value)](#setHomeFax-java.lang.String-) | Sets the home fax number of the contact. |
| [setIsdn(String value)](#setIsdn-java.lang.String-) | Sets the ISDN phone number of the contact. |
| [setMobile(String value)](#setMobile-java.lang.String-) | Sets the mobile phone number of the contact. |
| [setPager(String value)](#setPager-java.lang.String-) | Sets the pager number of the contact. |
| [setPrefered(String value)](#setPrefered-java.lang.String-) | Sets the primary phone number of the contact. |
| [setRadio(String value)](#setRadio-java.lang.String-) | Sets the radio phone number of the contact. |
| [setTelex(String value)](#setTelex-java.lang.String-) | Sets the telex number of the contact. |
| [setTtyTdd(String value)](#setTtyTdd-java.lang.String-) | Sets the TTY/TDD number of the contact. |
| [setWork(String value)](#setWork-java.lang.String-) | Sets the work phone number of the contact. |
| [setWorkFax(String value)](#setWorkFax-java.lang.String-) | Sets the work fax number of the contact. |
| [set_Item(int index, PhoneNumber value)](#set-Item-int-com.aspose.email.PhoneNumber-) | Sets the element at the specified index. |
| [size()](#size--) | Gets the number of elements contained in the collection. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PhoneNumberList() {#PhoneNumberList--}
```
public PhoneNumberList()
```


### add(PhoneNumber value) {#add-com.aspose.email.PhoneNumber-}
```
public final void add(PhoneNumber value)
```


Adds a phone number to the end of the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) | The phone number to add to the list. |

### addItem(PhoneNumber value) {#addItem-com.aspose.email.PhoneNumber-}
```
public void addItem(PhoneNumber value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) |  |

### clear() {#clear--}
```
public final void clear()
```


Removes all items from the list.

### contains(PhoneNumber value) {#contains-com.aspose.email.PhoneNumber-}
```
public final boolean contains(PhoneNumber value)
```


Determines whether the list contains a specific value.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) | The object to locate in the list. |

**Returns:**
boolean -  true  if the object is found in the list; otherwise,  false .
### containsItem(PhoneNumber value) {#containsItem-com.aspose.email.PhoneNumber-}
```
public boolean containsItem(PhoneNumber value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) |  |

**Returns:**
boolean
### copyTo(PhoneNumber[] array, int index) {#copyTo-com.aspose.email.PhoneNumber---int-}
```
public final void copyTo(PhoneNumber[] array, int index)
```


Copies the elements to an array, starting at a particular array index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [PhoneNumber\[\]](../../com.aspose.email/phonenumber) | The one-dimensional array that is the destination of the elements copied from collections. The array must have zero-based indexing. |
| index | int | The zero-based index in  array  at which copying begins. |

### copyToTArray(PhoneNumber[] array, int index) {#copyToTArray-com.aspose.email.PhoneNumber---int-}
```
public void copyToTArray(PhoneNumber[] array, int index)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [PhoneNumber\[\]](../../com.aspose.email/phonenumber) |  |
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


Gets the phone number of the assistant of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getAssistant()](../../com.aspose.email/phonenumbercategory\#getAssistant--) category, or  null  when the contact has none.
### getCallback() {#getCallback--}
```
public final String getCallback()
```


Gets the callback phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getCallback()](../../com.aspose.email/phonenumbercategory\#getCallback--) category, or  null  when the contact has none.
### getCar() {#getCar--}
```
public final String getCar()
```


Gets the car phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getCar()](../../com.aspose.email/phonenumbercategory\#getCar--) category, or  null  when the contact has none.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompany() {#getCompany--}
```
public final String getCompany()
```


Gets the main phone number of the company of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getCompany()](../../com.aspose.email/phonenumbercategory\#getCompany--) category, or  null  when the contact has none.
### getCustom() {#getCustom--}
```
public final String getCustom()
```


Gets the phone number of the contact that has no predefined category.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getCustom()](../../com.aspose.email/phonenumbercategory\#getCustom--) category, or  null  when the contact has none.
### getFax() {#getFax--}
```
public final String getFax()
```


Gets the fax number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getFax()](../../com.aspose.email/phonenumbercategory\#getFax--) category, or  null  when the contact has none.
### getHome() {#getHome--}
```
public final String getHome()
```


Gets the home phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getHome()](../../com.aspose.email/phonenumbercategory\#getHome--) category, or  null  when the contact has none.
### getHomeFax() {#getHomeFax--}
```
public final String getHomeFax()
```


Gets the home fax number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getHomeFax()](../../com.aspose.email/phonenumbercategory\#getHomeFax--) category, or  null  when the contact has none.
### getIsdn() {#getIsdn--}
```
public final String getIsdn()
```


Gets the ISDN phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getIsdn()](../../com.aspose.email/phonenumbercategory\#getIsdn--) category, or  null  when the contact has none.
### getMobile() {#getMobile--}
```
public final String getMobile()
```


Gets the mobile phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getMobile()](../../com.aspose.email/phonenumbercategory\#getMobile--) category, or  null  when the contact has none.
### getPager() {#getPager--}
```
public final String getPager()
```


Gets the pager number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getPager()](../../com.aspose.email/phonenumbercategory\#getPager--) category, or  null  when the contact has none.
### getPrefered() {#getPrefered--}
```
public final String getPrefered()
```


Gets the primary phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getPrimary()](../../com.aspose.email/phonenumbercategory\#getPrimary--) category, or  null  when the contact has none.
### getRadio() {#getRadio--}
```
public final String getRadio()
```


Gets the radio phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getRadio()](../../com.aspose.email/phonenumbercategory\#getRadio--) category, or  null  when the contact has none.
### getTelex() {#getTelex--}
```
public final String getTelex()
```


Gets the telex number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getTelex()](../../com.aspose.email/phonenumbercategory\#getTelex--) category, or  null  when the contact has none.
### getTtyTdd() {#getTtyTdd--}
```
public final String getTtyTdd()
```


Gets the TTY/TDD number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getTtyTdd()](../../com.aspose.email/phonenumbercategory\#getTtyTdd--) category, or  null  when the contact has none.
### getWork() {#getWork--}
```
public final String getWork()
```


Gets the work phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getWork()](../../com.aspose.email/phonenumbercategory\#getWork--) category, or  null  when the contact has none.
### getWorkFax() {#getWorkFax--}
```
public final String getWorkFax()
```


Gets the work fax number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The number of the preferred entry in the [PhoneNumberCategory.getWorkFax()](../../com.aspose.email/phonenumbercategory\#getWorkFax--) category, or  null  when the contact has none.
### get_Item(int index) {#get-Item-int-}
```
public final PhoneNumber get_Item(int index)
```


Gets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get or set. |

**Returns:**
[PhoneNumber](../../com.aspose.email/phonenumber) - The element at the specified index.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(PhoneNumber value) {#indexOf-com.aspose.email.PhoneNumber-}
```
public final int indexOf(PhoneNumber value)
```


Determines the index of a specific item in the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) | The Object to locate in the list. |

**Returns:**
int - The index of  value  if found in the list; otherwise, -1.
### indexOfItem(PhoneNumber value) {#indexOfItem-com.aspose.email.PhoneNumber-}
```
public int indexOfItem(PhoneNumber value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) |  |

**Returns:**
int
### insert(int index, PhoneNumber value) {#insert-int-com.aspose.email.PhoneNumber-}
```
public final void insert(int index, PhoneNumber value)
```


Inserts an item to the list at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which  value  should be inserted. |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) | The Object to insert into the list. |

### insertItem(int index, PhoneNumber value) {#insertItem-int-com.aspose.email.PhoneNumber-}
```
public void insertItem(int index, PhoneNumber value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) |  |

### isReadOnly() {#isReadOnly--}
```
public final boolean isReadOnly()
```


Gets a value indicating whether the list is read-only.

**Returns:**
boolean -  true  if the list is read-only; otherwise,  false .
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<PhoneNumber> iterator()
```


Returns an enumerator that iterates through a collection.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.PhoneNumber> - An iterator that can be used to iterate through the collection.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(PhoneNumber value) {#remove-com.aspose.email.PhoneNumber-}
```
public final boolean remove(PhoneNumber value)
```


Removes the first occurrence of a specific phone number from the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) | The phone number to remove from the list. |

**Returns:**
boolean -  true  if the phone number was found and removed; otherwise,  false .
### removeAt(int index) {#removeAt-int-}
```
public final void removeAt(int index)
```


Removes the list item at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

### removeItem(PhoneNumber value) {#removeItem-com.aspose.email.PhoneNumber-}
```
public boolean removeItem(PhoneNumber value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) |  |

**Returns:**
boolean
### setAssistant(String value) {#setAssistant-java.lang.String-}
```
public final void setAssistant(String value)
```


Sets the phone number of the assistant of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getAssistant()](../../com.aspose.email/phonenumbercategory\#getAssistant--) category, or  null  when the contact has none. |

### setCallback(String value) {#setCallback-java.lang.String-}
```
public final void setCallback(String value)
```


Sets the callback phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getCallback()](../../com.aspose.email/phonenumbercategory\#getCallback--) category, or  null  when the contact has none. |

### setCar(String value) {#setCar-java.lang.String-}
```
public final void setCar(String value)
```


Sets the car phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getCar()](../../com.aspose.email/phonenumbercategory\#getCar--) category, or  null  when the contact has none. |

### setCompany(String value) {#setCompany-java.lang.String-}
```
public final void setCompany(String value)
```


Sets the main phone number of the company of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getCompany()](../../com.aspose.email/phonenumbercategory\#getCompany--) category, or  null  when the contact has none. |

### setCustom(String value) {#setCustom-java.lang.String-}
```
public final void setCustom(String value)
```


Sets the phone number of the contact that has no predefined category.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getCustom()](../../com.aspose.email/phonenumbercategory\#getCustom--) category, or  null  when the contact has none. |

### setFax(String value) {#setFax-java.lang.String-}
```
public final void setFax(String value)
```


Sets the fax number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getFax()](../../com.aspose.email/phonenumbercategory\#getFax--) category, or  null  when the contact has none. |

### setHome(String value) {#setHome-java.lang.String-}
```
public final void setHome(String value)
```


Sets the home phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getHome()](../../com.aspose.email/phonenumbercategory\#getHome--) category, or  null  when the contact has none. |

### setHomeFax(String value) {#setHomeFax-java.lang.String-}
```
public final void setHomeFax(String value)
```


Sets the home fax number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getHomeFax()](../../com.aspose.email/phonenumbercategory\#getHomeFax--) category, or  null  when the contact has none. |

### setIsdn(String value) {#setIsdn-java.lang.String-}
```
public final void setIsdn(String value)
```


Sets the ISDN phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getIsdn()](../../com.aspose.email/phonenumbercategory\#getIsdn--) category, or  null  when the contact has none. |

### setMobile(String value) {#setMobile-java.lang.String-}
```
public final void setMobile(String value)
```


Sets the mobile phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getMobile()](../../com.aspose.email/phonenumbercategory\#getMobile--) category, or  null  when the contact has none. |

### setPager(String value) {#setPager-java.lang.String-}
```
public final void setPager(String value)
```


Sets the pager number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getPager()](../../com.aspose.email/phonenumbercategory\#getPager--) category, or  null  when the contact has none. |

### setPrefered(String value) {#setPrefered-java.lang.String-}
```
public final void setPrefered(String value)
```


Sets the primary phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getPrimary()](../../com.aspose.email/phonenumbercategory\#getPrimary--) category, or  null  when the contact has none. |

### setRadio(String value) {#setRadio-java.lang.String-}
```
public final void setRadio(String value)
```


Sets the radio phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getRadio()](../../com.aspose.email/phonenumbercategory\#getRadio--) category, or  null  when the contact has none. |

### setTelex(String value) {#setTelex-java.lang.String-}
```
public final void setTelex(String value)
```


Sets the telex number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getTelex()](../../com.aspose.email/phonenumbercategory\#getTelex--) category, or  null  when the contact has none. |

### setTtyTdd(String value) {#setTtyTdd-java.lang.String-}
```
public final void setTtyTdd(String value)
```


Sets the TTY/TDD number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getTtyTdd()](../../com.aspose.email/phonenumbercategory\#getTtyTdd--) category, or  null  when the contact has none. |

### setWork(String value) {#setWork-java.lang.String-}
```
public final void setWork(String value)
```


Sets the work phone number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getWork()](../../com.aspose.email/phonenumbercategory\#getWork--) category, or  null  when the contact has none. |

### setWorkFax(String value) {#setWorkFax-java.lang.String-}
```
public final void setWorkFax(String value)
```


Sets the work fax number of the contact.

Setting this property adds a new preferred [PhoneNumber](../../com.aspose.email/phonenumber) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number of the preferred entry in the [PhoneNumberCategory.getWorkFax()](../../com.aspose.email/phonenumbercategory\#getWorkFax--) category, or  null  when the contact has none. |

### set_Item(int index, PhoneNumber value) {#set-Item-int-com.aspose.email.PhoneNumber-}
```
public final void set_Item(int index, PhoneNumber value)
```


Sets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get or set. |
| value | [PhoneNumber](../../com.aspose.email/phonenumber) | The value to set. |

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

