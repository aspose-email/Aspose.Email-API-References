---
title: EmailAddressList
second_title: Aspose.Email for Java API Reference
description: A collection of  objects for a contact.
type: docs
weight: 172
url: /java/com.aspose.email/emailaddresslist/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericList
```
public class EmailAddressList implements System.Collections.Generic.IGenericList<EmailAddress>
```

A collection of [EmailAddress](../../com.aspose.email/emailaddress) objects for a contact.

This class provides a strongly-typed list of email addresses with convenience properties for accessing common categories (Work, Home, Email1-3). Each category can have one preferred email address marked with [EmailAddress.getPrefered()](../../com.aspose.email/emailaddress\#getPrefered--) set to  true .

Use [Contact.getEmailAddresses()](../../com.aspose.email/contact\#getEmailAddresses--) to access the email addresses collection of a contact.

```

 Contact contact = new Contact();

 // Set work email using convenience property
 contact.getEmailAddresses().setWork(new EmailAddress("john.doe@company.com"));

 // Set home email using convenience property
 contact.getEmailAddresses().setHome(new EmailAddress("john.doe@gmail.com"));

 // Add custom category email
 EmailAddress customEmail = new EmailAddress("client@company.com");
 customEmail.setCategory(new EmailAddressCategory("Client"));
 contact.getEmailAddresses().add(customEmail);

 // Access emails by category
 EmailAddress workEmail = contact.getEmailAddresses().getWork();
 EmailAddress homeEmail = contact.getEmailAddresses().getHome();
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [EmailAddressList()](#EmailAddressList--) | Initializes a new, empty instance of the [EmailAddressList](../../com.aspose.email/emailaddresslist) class. |
## Methods

| Method | Description |
| --- | --- |
| [add(EmailAddress value)](#add-com.aspose.email.EmailAddress-) | Adds an email address to the end of the list. |
| [addItem(EmailAddress value)](#addItem-com.aspose.email.EmailAddress-) |  |
| [clear()](#clear--) | Removes all items from the list. |
| [contains(EmailAddress value)](#contains-com.aspose.email.EmailAddress-) | Determines whether the list contains a specific value. |
| [containsItem(EmailAddress value)](#containsItem-com.aspose.email.EmailAddress-) |  |
| [copyTo(EmailAddress[] array, int index)](#copyTo-com.aspose.email.EmailAddress---int-) | Copies the elements to an array, starting at a particular array index. |
| [copyToTArray(EmailAddress[] array, int index)](#copyToTArray-com.aspose.email.EmailAddress---int-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEmail()](#getEmail--) | Default email3 address. |
| [getEmail1()](#getEmail1--) | Default email1 address. |
| [getEmail2()](#getEmail2--) | Default email2 address. |
| [getEmail3()](#getEmail3--) | Default email3 address. |
| [getHome()](#getHome--) | Default home email address. |
| [getSyncRoot()](#getSyncRoot--) | Gets an object that can be used to synchronize access to the collection. |
| [getWork()](#getWork--) | Default work email address. |
| [get_Item(EmailAddressCategory category)](#get-Item-com.aspose.email.EmailAddressCategory-) | Gets the default email address for specified category. |
| [get_Item(int index)](#get-Item-int-) | Gets the element at the specified index. |
| [hashCode()](#hashCode--) |  |
| [indexOf(EmailAddress value)](#indexOf-com.aspose.email.EmailAddress-) | Determines the index of a specific item in the list. |
| [indexOfItem(EmailAddress value)](#indexOfItem-com.aspose.email.EmailAddress-) |  |
| [insert(int index, EmailAddress value)](#insert-int-com.aspose.email.EmailAddress-) | Inserts an item to the list at the specified index. |
| [insertItem(int index, EmailAddress value)](#insertItem-int-com.aspose.email.EmailAddress-) |  |
| [isReadOnly()](#isReadOnly--) | Gets a value indicating whether the list is read-only. |
| [iterator()](#iterator--) | Returns an iterator that iterates through a collection. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(EmailAddress value)](#remove-com.aspose.email.EmailAddress-) | Removes the first occurrence of a specific email address from the list. |
| [removeAt(int index)](#removeAt-int-) | Removes the list item at the specified index. |
| [removeItem(EmailAddress value)](#removeItem-com.aspose.email.EmailAddress-) |  |
| [setEmail(EmailAddress value)](#setEmail-com.aspose.email.EmailAddress-) | Default email3 address. |
| [setEmail1(EmailAddress value)](#setEmail1-com.aspose.email.EmailAddress-) | Default email1 address. |
| [setEmail2(EmailAddress value)](#setEmail2-com.aspose.email.EmailAddress-) | Default email2 address. |
| [setEmail3(EmailAddress value)](#setEmail3-com.aspose.email.EmailAddress-) | Default email3 address. |
| [setHome(EmailAddress value)](#setHome-com.aspose.email.EmailAddress-) | Default home email address. |
| [setWork(EmailAddress value)](#setWork-com.aspose.email.EmailAddress-) | Default work email address. |
| [set_Item(EmailAddressCategory category, EmailAddress value)](#set-Item-com.aspose.email.EmailAddressCategory-com.aspose.email.EmailAddress-) | Sets the default email address for specified category. |
| [set_Item(int index, EmailAddress value)](#set-Item-int-com.aspose.email.EmailAddress-) | Sets the element at the specified index. |
| [size()](#size--) | Gets the number of elements contained in the collection. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EmailAddressList() {#EmailAddressList--}
```
public EmailAddressList()
```


Initializes a new, empty instance of the [EmailAddressList](../../com.aspose.email/emailaddresslist) class.

### add(EmailAddress value) {#add-com.aspose.email.EmailAddress-}
```
public final void add(EmailAddress value)
```


Adds an email address to the end of the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) | The email address to add to the list. |

### addItem(EmailAddress value) {#addItem-com.aspose.email.EmailAddress-}
```
public void addItem(EmailAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### clear() {#clear--}
```
public final void clear()
```


Removes all items from the list.

### contains(EmailAddress value) {#contains-com.aspose.email.EmailAddress-}
```
public final boolean contains(EmailAddress value)
```


Determines whether the list contains a specific value.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) | The object to locate in the list. |

**Returns:**
boolean -  true  if the object is found in the list; otherwise,  false .
### containsItem(EmailAddress value) {#containsItem-com.aspose.email.EmailAddress-}
```
public boolean containsItem(EmailAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

**Returns:**
boolean
### copyTo(EmailAddress[] array, int index) {#copyTo-com.aspose.email.EmailAddress---int-}
```
public final void copyTo(EmailAddress[] array, int index)
```


Copies the elements to an array, starting at a particular array index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [EmailAddress\[\]](../../com.aspose.email/emailaddress) | The one-dimensional array that is the destination of the elements copied from collections. The array must have zero-based indexing. |
| index | int | The zero-based index in array at which copying begins. |

### copyToTArray(EmailAddress[] array, int index) {#copyToTArray-com.aspose.email.EmailAddress---int-}
```
public void copyToTArray(EmailAddress[] array, int index)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [EmailAddress\[\]](../../com.aspose.email/emailaddress) |  |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEmail() {#getEmail--}
```
public final EmailAddress getEmail()
```


Default email3 address.

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress)
### getEmail1() {#getEmail1--}
```
public final EmailAddress getEmail1()
```


Default email1 address.

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress)
### getEmail2() {#getEmail2--}
```
public final EmailAddress getEmail2()
```


Default email2 address.

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress)
### getEmail3() {#getEmail3--}
```
public final EmailAddress getEmail3()
```


Default email3 address.

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress)
### getHome() {#getHome--}
```
public final EmailAddress getHome()
```


Default home email address.

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress)
### getSyncRoot() {#getSyncRoot--}
```
public final Object getSyncRoot()
```


Gets an object that can be used to synchronize access to the collection.

**Returns:**
java.lang.Object - An object that can be used to synchronize access to the collection.
### getWork() {#getWork--}
```
public final EmailAddress getWork()
```


Default work email address.

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress)
### get_Item(EmailAddressCategory category) {#get-Item-com.aspose.email.EmailAddressCategory-}
```
public final EmailAddress get_Item(EmailAddressCategory category)
```


Gets the default email address for specified category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| category | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | Category for email address. |

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress) - Default email address for specified category.
### get_Item(int index) {#get-Item-int-}
```
public final EmailAddress get_Item(int index)
```


Gets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get. |

**Returns:**
[EmailAddress](../../com.aspose.email/emailaddress) - The element at the specified index.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(EmailAddress value) {#indexOf-com.aspose.email.EmailAddress-}
```
public final int indexOf(EmailAddress value)
```


Determines the index of a specific item in the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) | The object to locate in the list. |

**Returns:**
int - The index of  value  if found in the list; otherwise, -1.
### indexOfItem(EmailAddress value) {#indexOfItem-com.aspose.email.EmailAddress-}
```
public int indexOfItem(EmailAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

**Returns:**
int
### insert(int index, EmailAddress value) {#insert-int-com.aspose.email.EmailAddress-}
```
public final void insert(int index, EmailAddress value)
```


Inserts an item to the list at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which  value  should be inserted. |
| value | [EmailAddress](../../com.aspose.email/emailaddress) | The object to insert into the list. |

### insertItem(int index, EmailAddress value) {#insertItem-int-com.aspose.email.EmailAddress-}
```
public void insertItem(int index, EmailAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### isReadOnly() {#isReadOnly--}
```
public final boolean isReadOnly()
```


Gets a value indicating whether the list is read-only.

**Returns:**
boolean -  true  if the list is read-only; otherwise,  false .
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<EmailAddress> iterator()
```


Returns an iterator that iterates through a collection.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.EmailAddress> - An iterator that can be used to iterate through the collection.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(EmailAddress value) {#remove-com.aspose.email.EmailAddress-}
```
public final boolean remove(EmailAddress value)
```


Removes the first occurrence of a specific email address from the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) | The email address to remove from the list. |

**Returns:**
boolean -  true  if the email address was found and removed; otherwise,  false .
### removeAt(int index) {#removeAt-int-}
```
public final void removeAt(int index)
```


Removes the list item at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

### removeItem(EmailAddress value) {#removeItem-com.aspose.email.EmailAddress-}
```
public boolean removeItem(EmailAddress value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

**Returns:**
boolean
### setEmail(EmailAddress value) {#setEmail-com.aspose.email.EmailAddress-}
```
public final void setEmail(EmailAddress value)
```


Default email3 address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### setEmail1(EmailAddress value) {#setEmail1-com.aspose.email.EmailAddress-}
```
public final void setEmail1(EmailAddress value)
```


Default email1 address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### setEmail2(EmailAddress value) {#setEmail2-com.aspose.email.EmailAddress-}
```
public final void setEmail2(EmailAddress value)
```


Default email2 address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### setEmail3(EmailAddress value) {#setEmail3-com.aspose.email.EmailAddress-}
```
public final void setEmail3(EmailAddress value)
```


Default email3 address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### setHome(EmailAddress value) {#setHome-com.aspose.email.EmailAddress-}
```
public final void setHome(EmailAddress value)
```


Default home email address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### setWork(EmailAddress value) {#setWork-com.aspose.email.EmailAddress-}
```
public final void setWork(EmailAddress value)
```


Default work email address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddress](../../com.aspose.email/emailaddress) |  |

### set_Item(EmailAddressCategory category, EmailAddress value) {#set-Item-com.aspose.email.EmailAddressCategory-com.aspose.email.EmailAddress-}
```
public final void set_Item(EmailAddressCategory category, EmailAddress value)
```


Sets the default email address for specified category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| category | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | Category for email address. |
| value | [EmailAddress](../../com.aspose.email/emailaddress) | Default email address for specified category. |

### set_Item(int index, EmailAddress value) {#set-Item-int-com.aspose.email.EmailAddress-}
```
public final void set_Item(int index, EmailAddress value)
```


Sets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to set. |
| value | [EmailAddress](../../com.aspose.email/emailaddress) | The element at the specified index. |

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

