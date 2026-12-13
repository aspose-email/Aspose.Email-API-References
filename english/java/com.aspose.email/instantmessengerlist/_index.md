---
title: InstantMessengerList
second_title: Aspose.Email for Java API Reference
description: A collection of  objects for a contact.
type: docs
weight: 358
url: /java/com.aspose.email/instantmessengerlist/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericList
```
public class InstantMessengerList implements System.Collections.Generic.IGenericList<InstantMessengerAddress>
```

A collection of [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) objects for a contact.

This class provides a strongly-typed list of instant messenger addresses with convenience properties for accessing common IM services (Skype, MSN, Yahoo, QQ, ICQ, Google Talk, Jabber, AIM). Each service can have one preferred address marked with [InstantMessengerAddress.getPrefered()](../../com.aspose.email/instantmessengeraddress\#getPrefered--) set to  true .

Use [Contact.getInstantMessengers()](../../com.aspose.email/contact\#getInstantMessengers--) to access the instant messenger addresses collection of a contact.

```

 Contact contact = new Contact();

 // Set Skype using convenience property
 contact.getInstantMessengers().setSkype("john.doe.skype");

 // Set MSN using convenience property
 contact.getInstantMessengers().setMSN("john.doe@hotmail.com");

 // Access IMs by category
 String skype = contact.getInstantMessengers().getSkype();
 String msn = contact.getInstantMessengers().getMSN();
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [InstantMessengerList()](#InstantMessengerList--) |  |
## Methods

| Method | Description |
| --- | --- |
| [add(InstantMessengerAddress value)](#add-com.aspose.email.InstantMessengerAddress-) | Adds an instant messenger address to the end of the list. |
| [addItem(InstantMessengerAddress value)](#addItem-com.aspose.email.InstantMessengerAddress-) |  |
| [clear()](#clear--) | Removes all items from the list. |
| [contains(InstantMessengerAddress value)](#contains-com.aspose.email.InstantMessengerAddress-) | Determines whether the list contains a specific value. |
| [containsItem(InstantMessengerAddress value)](#containsItem-com.aspose.email.InstantMessengerAddress-) |  |
| [copyTo(InstantMessengerAddress[] array, int index)](#copyTo-com.aspose.email.InstantMessengerAddress---int-) | Copies the elements to an array, starting at a particular array index. |
| [copyToTArray(InstantMessengerAddress[] array, int index)](#copyToTArray-com.aspose.email.InstantMessengerAddress---int-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAIM()](#getAIM--) | Gets the AOL Instant Messenger (AIM) address of the contact. |
| [getClass()](#getClass--) |  |
| [getGoogleTalk()](#getGoogleTalk--) | Gets the Google Talk address of the contact. |
| [getICQ()](#getICQ--) | Gets the ICQ address of the contact. |
| [getJabber()](#getJabber--) | Gets the Jabber (XMPP) address of the contact. |
| [getMSN()](#getMSN--) | Gets the MSN Messenger address of the contact. |
| [getQQ()](#getQQ--) | Gets the Tencent QQ address of the contact. |
| [getSkype()](#getSkype--) | Gets the Skype name of the contact. |
| [getYahoo()](#getYahoo--) | Gets the Yahoo! Messenger address of the contact. |
| [get_Item(InstantMessengerCategory category)](#get-Item-com.aspose.email.InstantMessengerCategory-) | Gets the instant messenger address of the contact for the specified category. |
| [get_Item(int index)](#get-Item-int-) | Gets the element at the specified index. |
| [hashCode()](#hashCode--) |  |
| [indexOf(InstantMessengerAddress value)](#indexOf-com.aspose.email.InstantMessengerAddress-) | Determines the index of a specific item in the list. |
| [indexOfItem(InstantMessengerAddress value)](#indexOfItem-com.aspose.email.InstantMessengerAddress-) |  |
| [insert(int index, InstantMessengerAddress value)](#insert-int-com.aspose.email.InstantMessengerAddress-) | Inserts an item to the list at the specified index. |
| [insertItem(int index, InstantMessengerAddress value)](#insertItem-int-com.aspose.email.InstantMessengerAddress-) |  |
| [isReadOnly()](#isReadOnly--) | Gets a value indicating whether the list is read-only. |
| [iterator()](#iterator--) | Returns an enumerator that iterates through a collection. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(InstantMessengerAddress value)](#remove-com.aspose.email.InstantMessengerAddress-) | Removes the first occurrence of a specific instant messenger address from the list. |
| [removeAt(int index)](#removeAt-int-) | Removes the list item at the specified index. |
| [removeItem(InstantMessengerAddress value)](#removeItem-com.aspose.email.InstantMessengerAddress-) |  |
| [setAIM(String value)](#setAIM-java.lang.String-) | Sets the AOL Instant Messenger (AIM) address of the contact. |
| [setGoogleTalk(String value)](#setGoogleTalk-java.lang.String-) | Sets the Google Talk address of the contact. |
| [setICQ(String value)](#setICQ-java.lang.String-) | Sets the ICQ address of the contact. |
| [setJabber(String value)](#setJabber-java.lang.String-) | Sets the Jabber (XMPP) address of the contact. |
| [setMSN(String value)](#setMSN-java.lang.String-) | Sets the MSN Messenger address of the contact. |
| [setQQ(String value)](#setQQ-java.lang.String-) | Sets the Tencent QQ address of the contact. |
| [setSkype(String value)](#setSkype-java.lang.String-) | Sets the Skype name of the contact. |
| [setYahoo(String value)](#setYahoo-java.lang.String-) | Sets the Yahoo! Messenger address of the contact. |
| [set_Item(InstantMessengerCategory category, String value)](#set-Item-com.aspose.email.InstantMessengerCategory-java.lang.String-) | Sets the instant messenger address of the contact for the specified category. |
| [set_Item(int index, InstantMessengerAddress value)](#set-Item-int-com.aspose.email.InstantMessengerAddress-) | Sets the element at the specified index. |
| [size()](#size--) | Gets the number of elements contained in the  ICollection . |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### InstantMessengerList() {#InstantMessengerList--}
```
public InstantMessengerList()
```


### add(InstantMessengerAddress value) {#add-com.aspose.email.InstantMessengerAddress-}
```
public final void add(InstantMessengerAddress value)
```


Adds an instant messenger address to the end of the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The instant messenger address to add to the list. |

### addItem(InstantMessengerAddress value) {#addItem-com.aspose.email.InstantMessengerAddress-}
```
public void addItem(InstantMessengerAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) |  |

### clear() {#clear--}
```
public final void clear()
```


Removes all items from the list.

### contains(InstantMessengerAddress value) {#contains-com.aspose.email.InstantMessengerAddress-}
```
public final boolean contains(InstantMessengerAddress value)
```


Determines whether the list contains a specific value.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The object to locate in the list. |

**Returns:**
boolean - true if the object is found in the list; otherwise, false.
### containsItem(InstantMessengerAddress value) {#containsItem-com.aspose.email.InstantMessengerAddress-}
```
public boolean containsItem(InstantMessengerAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) |  |

**Returns:**
boolean
### copyTo(InstantMessengerAddress[] array, int index) {#copyTo-com.aspose.email.InstantMessengerAddress---int-}
```
public final void copyTo(InstantMessengerAddress[] array, int index)
```


Copies the elements to an array, starting at a particular array index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [InstantMessengerAddress\[\]](../../com.aspose.email/instantmessengeraddress) | The one-dimensional array that is the destination of the elements copied from collections. The array must have zero-based indexing. |
| index | int | The zero-based index in array at which copying begins. |

### copyToTArray(InstantMessengerAddress[] array, int index) {#copyToTArray-com.aspose.email.InstantMessengerAddress---int-}
```
public void copyToTArray(InstantMessengerAddress[] array, int index)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [InstantMessengerAddress\[\]](../../com.aspose.email/instantmessengeraddress) |  |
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
### getAIM() {#getAIM--}
```
public final String getAIM()
```


Gets the AOL Instant Messenger (AIM) address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getAIM()](../../com.aspose.email/instantmessengercategory\#getAIM--) category, or  null  when the contact has none.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGoogleTalk() {#getGoogleTalk--}
```
public final String getGoogleTalk()
```


Gets the Google Talk address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getGoogleTalk()](../../com.aspose.email/instantmessengercategory\#getGoogleTalk--) category, or  null  when the contact has none.
### getICQ() {#getICQ--}
```
public final String getICQ()
```


Gets the ICQ address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getICQ()](../../com.aspose.email/instantmessengercategory\#getICQ--) category, or  null  when the contact has none.
### getJabber() {#getJabber--}
```
public final String getJabber()
```


Gets the Jabber (XMPP) address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getJabber()](../../com.aspose.email/instantmessengercategory\#getJabber--) category, or  null  when the contact has none.
### getMSN() {#getMSN--}
```
public final String getMSN()
```


Gets the MSN Messenger address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getMSN()](../../com.aspose.email/instantmessengercategory\#getMSN--) category, or  null  when the contact has none.
### getQQ() {#getQQ--}
```
public final String getQQ()
```


Gets the Tencent QQ address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getQQ()](../../com.aspose.email/instantmessengercategory\#getQQ--) category, or  null  when the contact has none.
### getSkype() {#getSkype--}
```
public final String getSkype()
```


Gets the Skype name of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getSkype()](../../com.aspose.email/instantmessengercategory\#getSkype--) category, or  null  when the contact has none.
### getYahoo() {#getYahoo--}
```
public final String getYahoo()
```


Gets the Yahoo! Messenger address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [InstantMessengerCategory.getYahoo()](../../com.aspose.email/instantmessengercategory\#getYahoo--) category, or  null  when the contact has none.
### get_Item(InstantMessengerCategory category) {#get-Item-com.aspose.email.InstantMessengerCategory-}
```
public final String get_Item(InstantMessengerCategory category)
```


Gets the instant messenger address of the contact for the specified category.

Use this indexer for a service that has no convenience property of its own, including a custom one. Setting it adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list.

```

 contact.getInstantMessengers().set_Item(new InstantMessengerCategory("Matrix"), "@john_doe:matrix.org");
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| category | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | The messaging service to read or write the address for. |

**Returns:**
java.lang.String - The address of the preferred entry in that category, or  null  when the contact has none.
### get_Item(int index) {#get-Item-int-}
```
public final InstantMessengerAddress get_Item(int index)
```


Gets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get or set. |

**Returns:**
[InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) - The element at the specified index.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(InstantMessengerAddress value) {#indexOf-com.aspose.email.InstantMessengerAddress-}
```
public final int indexOf(InstantMessengerAddress value)
```


Determines the index of a specific item in the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The  Object  to locate in the list. |

**Returns:**
int - The index of  value  if found in the list; otherwise, -1.
### indexOfItem(InstantMessengerAddress value) {#indexOfItem-com.aspose.email.InstantMessengerAddress-}
```
public int indexOfItem(InstantMessengerAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) |  |

**Returns:**
int
### insert(int index, InstantMessengerAddress value) {#insert-int-com.aspose.email.InstantMessengerAddress-}
```
public final void insert(int index, InstantMessengerAddress value)
```


Inserts an item to the list at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which  value  should be inserted. |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The  Object  to insert into the list. |

### insertItem(int index, InstantMessengerAddress value) {#insertItem-int-com.aspose.email.InstantMessengerAddress-}
```
public void insertItem(int index, InstantMessengerAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) |  |

### isReadOnly() {#isReadOnly--}
```
public final boolean isReadOnly()
```


Gets a value indicating whether the list is read-only.

**Returns:**
boolean - true if the list is read-only; otherwise, false.
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<InstantMessengerAddress> iterator()
```


Returns an enumerator that iterates through a collection.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.InstantMessengerAddress> - An  IEnumerator  object that can be used to iterate through the collection.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(InstantMessengerAddress value) {#remove-com.aspose.email.InstantMessengerAddress-}
```
public final boolean remove(InstantMessengerAddress value)
```


Removes the first occurrence of a specific instant messenger address from the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The instant messenger address to remove from the list. |

**Returns:**
boolean -  true  if the instant messenger address was found and removed; otherwise,  false .
### removeAt(int index) {#removeAt-int-}
```
public final void removeAt(int index)
```


Removes the list item at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

### removeItem(InstantMessengerAddress value) {#removeItem-com.aspose.email.InstantMessengerAddress-}
```
public boolean removeItem(InstantMessengerAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) |  |

**Returns:**
boolean
### setAIM(String value) {#setAIM-java.lang.String-}
```
public final void setAIM(String value)
```


Sets the AOL Instant Messenger (AIM) address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getAIM()](../../com.aspose.email/instantmessengercategory\#getAIM--) category, or  null  when the contact has none. |

### setGoogleTalk(String value) {#setGoogleTalk-java.lang.String-}
```
public final void setGoogleTalk(String value)
```


Sets the Google Talk address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getGoogleTalk()](../../com.aspose.email/instantmessengercategory\#getGoogleTalk--) category, or  null  when the contact has none. |

### setICQ(String value) {#setICQ-java.lang.String-}
```
public final void setICQ(String value)
```


Sets the ICQ address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getICQ()](../../com.aspose.email/instantmessengercategory\#getICQ--) category, or  null  when the contact has none. |

### setJabber(String value) {#setJabber-java.lang.String-}
```
public final void setJabber(String value)
```


Sets the Jabber (XMPP) address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getJabber()](../../com.aspose.email/instantmessengercategory\#getJabber--) category, or  null  when the contact has none. |

### setMSN(String value) {#setMSN-java.lang.String-}
```
public final void setMSN(String value)
```


Sets the MSN Messenger address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getMSN()](../../com.aspose.email/instantmessengercategory\#getMSN--) category, or  null  when the contact has none. |

### setQQ(String value) {#setQQ-java.lang.String-}
```
public final void setQQ(String value)
```


Sets the Tencent QQ address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getQQ()](../../com.aspose.email/instantmessengercategory\#getQQ--) category, or  null  when the contact has none. |

### setSkype(String value) {#setSkype-java.lang.String-}
```
public final void setSkype(String value)
```


Sets the Skype name of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getSkype()](../../com.aspose.email/instantmessengercategory\#getSkype--) category, or  null  when the contact has none. |

### setYahoo(String value) {#setYahoo-java.lang.String-}
```
public final void setYahoo(String value)
```


Sets the Yahoo! Messenger address of the contact.

Setting this property adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [InstantMessengerCategory.getYahoo()](../../com.aspose.email/instantmessengercategory\#getYahoo--) category, or  null  when the contact has none. |

### set_Item(InstantMessengerCategory category, String value) {#set-Item-com.aspose.email.InstantMessengerCategory-java.lang.String-}
```
public final void set_Item(InstantMessengerCategory category, String value)
```


Sets the instant messenger address of the contact for the specified category.

Use this indexer for a service that has no convenience property of its own, including a custom one. Setting it adds a new preferred [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) of that category to the list.

```

 contact.getInstantMessengers().set_Item(new InstantMessengerCategory("Matrix"), "@john_doe:matrix.org");
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| category | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | The messaging service to read or write the address for. |
| value | java.lang.String | The address of the preferred entry in that category, or  null  when the contact has none. |

### set_Item(int index, InstantMessengerAddress value) {#set-Item-int-com.aspose.email.InstantMessengerAddress-}
```
public final void set_Item(int index, InstantMessengerAddress value)
```


Sets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get or set. |
| value | [InstantMessengerAddress](../../com.aspose.email/instantmessengeraddress) | The value to set. |

### size() {#size--}
```
public final int size()
```


Gets the number of elements contained in the  ICollection .

**Returns:**
int - The number of elements contained in the  ICollection .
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

