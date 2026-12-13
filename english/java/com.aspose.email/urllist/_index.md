---
title: UrlList
second_title: Aspose.Email for Java API Reference
description: A collection of  objects for a contact.
type: docs
weight: 735
url: /java/com.aspose.email/urllist/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericList
```
public class UrlList implements System.Collections.Generic.IGenericList<Url>
```

A collection of [Url](../../com.aspose.email/url) objects for a contact.

This class provides a strongly-typed list of URLs with convenience properties for accessing common categories (Home, Work, Blog, Profile, Ftp). Each category can have one preferred URL marked with [Url.getPrefered()](../../com.aspose.email/url\#getPrefered--) set to  true .

Use [Contact.getUrls()](../../com.aspose.email/contact\#getUrls--) to access the URLs collection of a contact.

```

 Contact contact = new Contact();

 // Set home page using convenience property
 contact.getUrls().setHomePage("https://www.johndoe.com");

 // Set blog using convenience property
 contact.getUrls().setBlog("https://blog.johndoe.com");

 // Access URLs by category
 String homePage = contact.getUrls().getHomePage();
 String blog = contact.getUrls().getBlog();
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [UrlList()](#UrlList--) |  |
## Methods

| Method | Description |
| --- | --- |
| [add(Url value)](#add-com.aspose.email.Url-) | Adds a URL to the end of the list. |
| [addItem(Url value)](#addItem-com.aspose.email.Url-) |  |
| [clear()](#clear--) | Removes all items from the list. |
| [contains(Url value)](#contains-com.aspose.email.Url-) | Determines whether the list contains a specific value. |
| [containsItem(Url value)](#containsItem-com.aspose.email.Url-) |  |
| [copyTo(Url[] array, int index)](#copyTo-com.aspose.email.Url---int-) | Copies the elements to an array, starting at a particular array index. |
| [copyToTArray(Url[] array, int index)](#copyToTArray-com.aspose.email.Url---int-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBlog()](#getBlog--) | Gets the address of the blog of the contact. |
| [getBusinessHomePage()](#getBusinessHomePage--) | Gets the address of the work-related site of the contact. |
| [getClass()](#getClass--) |  |
| [getFtp()](#getFtp--) | Gets the FTP address of the contact. |
| [getHomePage()](#getHomePage--) | Gets the address of the home page of the contact. |
| [getProfile()](#getProfile--) | Gets the address of the profile page of the contact. |
| [get_Item(int index)](#get-Item-int-) | Gets the element at the specified index. |
| [hashCode()](#hashCode--) |  |
| [indexOf(Url value)](#indexOf-com.aspose.email.Url-) | Determines the index of a specific item in the list. |
| [indexOfItem(Url value)](#indexOfItem-com.aspose.email.Url-) |  |
| [insert(int index, Url value)](#insert-int-com.aspose.email.Url-) | Inserts an item to the list at the specified index. |
| [insertItem(int index, Url value)](#insertItem-int-com.aspose.email.Url-) |  |
| [isReadOnly()](#isReadOnly--) | Gets a value indicating whether the list is read-only. |
| [iterator()](#iterator--) | Returns an enumerator that iterates through a collection. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(Url value)](#remove-com.aspose.email.Url-) | Removes the first occurrence of a specific URL from the list. |
| [removeAt(int index)](#removeAt-int-) | Removes the list item at the specified index. |
| [removeItem(Url value)](#removeItem-com.aspose.email.Url-) |  |
| [setBlog(String value)](#setBlog-java.lang.String-) | Sets the address of the blog of the contact. |
| [setBusinessHomePage(String value)](#setBusinessHomePage-java.lang.String-) | Sets the address of the work-related site of the contact. |
| [setFtp(String value)](#setFtp-java.lang.String-) | Sets the FTP address of the contact. |
| [setHomePage(String value)](#setHomePage-java.lang.String-) | Sets the address of the home page of the contact. |
| [setProfile(String value)](#setProfile-java.lang.String-) | Sets the address of the profile page of the contact. |
| [set_Item(int index, Url value)](#set-Item-int-com.aspose.email.Url-) | Sets the element at the specified index. |
| [size()](#size--) | Gets the number of elements contained in the collection. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### UrlList() {#UrlList--}
```
public UrlList()
```


### add(Url value) {#add-com.aspose.email.Url-}
```
public final void add(Url value)
```


Adds a URL to the end of the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) | The URL to add to the list. |

### addItem(Url value) {#addItem-com.aspose.email.Url-}
```
public void addItem(Url value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) |  |

### clear() {#clear--}
```
public final void clear()
```


Removes all items from the list.

### contains(Url value) {#contains-com.aspose.email.Url-}
```
public final boolean contains(Url value)
```


Determines whether the list contains a specific value.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) | The object to locate in the list. |

**Returns:**
boolean -  true  if the object is found in the list; otherwise,  false .
### containsItem(Url value) {#containsItem-com.aspose.email.Url-}
```
public boolean containsItem(Url value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) |  |

**Returns:**
boolean
### copyTo(Url[] array, int index) {#copyTo-com.aspose.email.Url---int-}
```
public final void copyTo(Url[] array, int index)
```


Copies the elements to an array, starting at a particular array index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [Url\[\]](../../com.aspose.email/url) | The one-dimensional array that is the destination of the elements copied from collections. The array must have zero-based indexing. |
| index | int | The zero-based index in  array  at which copying begins. |

### copyToTArray(Url[] array, int index) {#copyToTArray-com.aspose.email.Url---int-}
```
public void copyToTArray(Url[] array, int index)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| array | [Url\[\]](../../com.aspose.email/url) |  |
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
### getBlog() {#getBlog--}
```
public final String getBlog()
```


Gets the address of the blog of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [UrlCategory.getBlog()](../../com.aspose.email/urlcategory\#getBlog--) category, or  null  when the contact has none.
### getBusinessHomePage() {#getBusinessHomePage--}
```
public final String getBusinessHomePage()
```


Gets the address of the work-related site of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [UrlCategory.getWork()](../../com.aspose.email/urlcategory\#getWork--) category, or  null  when the contact has none.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFtp() {#getFtp--}
```
public final String getFtp()
```


Gets the FTP address of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [UrlCategory.getFtp()](../../com.aspose.email/urlcategory\#getFtp--) category, or  null  when the contact has none.
### getHomePage() {#getHomePage--}
```
public final String getHomePage()
```


Gets the address of the home page of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [UrlCategory.getHomePage()](../../com.aspose.email/urlcategory\#getHomePage--) category, or  null  when the contact has none.
### getProfile() {#getProfile--}
```
public final String getProfile()
```


Gets the address of the profile page of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Returns:**
java.lang.String - The address of the preferred entry in the [UrlCategory.getProfile()](../../com.aspose.email/urlcategory\#getProfile--) category, or  null  when the contact has none.
### get_Item(int index) {#get-Item-int-}
```
public final Url get_Item(int index)
```


Gets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get or set. |

**Returns:**
[Url](../../com.aspose.email/url) - The element at the specified index.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(Url value) {#indexOf-com.aspose.email.Url-}
```
public final int indexOf(Url value)
```


Determines the index of a specific item in the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) | The Object to locate in the list. |

**Returns:**
int - The index of  value  if found in the list; otherwise, -1.
### indexOfItem(Url value) {#indexOfItem-com.aspose.email.Url-}
```
public int indexOfItem(Url value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) |  |

**Returns:**
int
### insert(int index, Url value) {#insert-int-com.aspose.email.Url-}
```
public final void insert(int index, Url value)
```


Inserts an item to the list at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which  value  should be inserted. |
| value | [Url](../../com.aspose.email/url) | The Object to insert into the list. |

### insertItem(int index, Url value) {#insertItem-int-com.aspose.email.Url-}
```
public void insertItem(int index, Url value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | [Url](../../com.aspose.email/url) |  |

### isReadOnly() {#isReadOnly--}
```
public final boolean isReadOnly()
```


Gets a value indicating whether the list is read-only.

**Returns:**
boolean -  true  if the list is read-only; otherwise,  false .
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<Url> iterator()
```


Returns an enumerator that iterates through a collection.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.Url> - An iterator that can be used to iterate through the collection.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(Url value) {#remove-com.aspose.email.Url-}
```
public final boolean remove(Url value)
```


Removes the first occurrence of a specific URL from the list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) | The URL to remove from the list. |

**Returns:**
boolean -  true  if the URL was found and removed; otherwise,  false .
### removeAt(int index) {#removeAt-int-}
```
public final void removeAt(int index)
```


Removes the list item at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

### removeItem(Url value) {#removeItem-com.aspose.email.Url-}
```
public boolean removeItem(Url value)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [Url](../../com.aspose.email/url) |  |

**Returns:**
boolean
### setBlog(String value) {#setBlog-java.lang.String-}
```
public final void setBlog(String value)
```


Sets the address of the blog of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [UrlCategory.getBlog()](../../com.aspose.email/urlcategory\#getBlog--) category, or  null  when the contact has none. |

### setBusinessHomePage(String value) {#setBusinessHomePage-java.lang.String-}
```
public final void setBusinessHomePage(String value)
```


Sets the address of the work-related site of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [UrlCategory.getWork()](../../com.aspose.email/urlcategory\#getWork--) category, or  null  when the contact has none. |

### setFtp(String value) {#setFtp-java.lang.String-}
```
public final void setFtp(String value)
```


Sets the FTP address of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [UrlCategory.getFtp()](../../com.aspose.email/urlcategory\#getFtp--) category, or  null  when the contact has none. |

### setHomePage(String value) {#setHomePage-java.lang.String-}
```
public final void setHomePage(String value)
```


Sets the address of the home page of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [UrlCategory.getHomePage()](../../com.aspose.email/urlcategory\#getHomePage--) category, or  null  when the contact has none. |

### setProfile(String value) {#setProfile-java.lang.String-}
```
public final void setProfile(String value)
```


Sets the address of the profile page of the contact.

Setting this property adds a new preferred [Url](../../com.aspose.email/url) of that category to the list, so an entry that is already there is kept.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address of the preferred entry in the [UrlCategory.getProfile()](../../com.aspose.email/urlcategory\#getProfile--) category, or  null  when the contact has none. |

### set_Item(int index, Url value) {#set-Item-int-com.aspose.email.Url-}
```
public final void set_Item(int index, Url value)
```


Sets the element at the specified index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the element to get or set. |
| value | [Url](../../com.aspose.email/url) | The value to set. |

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

