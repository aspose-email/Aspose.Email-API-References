---
title: Url
second_title: Aspose.Email for Java API Reference
description: Represents a URL with its category such as a homepage blog or social media profile.
type: docs
weight: 733
url: /java/com.aspose.email/url/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Comparable
```
public class Url implements Comparable<Url>
```

Represents a URL with its category, such as a homepage, blog, or social media profile.

This class stores web addresses (URLs) with properties to classify their type using \#getCategory().getCategory() (e.g., Homepage, Blog, LinkedIn) and to mark the primary URL using \#getPrefered().getPrefered().

Use this class to manage web links in contact information, particularly when working with [Contact.getUrls()](../../com.aspose.email/contact\#getUrls--) or [UrlList](../../com.aspose.email/urllist).

```

 // Create URLs with different categories
 Url homepage = new Url();
 homepage.setHref("https://www.johndoe.com");
 homepage.setCategory(UrlCategory.getHomePage());
 homepage.setPrefered(true);

 Url linkedin = new Url();
 linkedin.setHref("https://www.linkedin.com/in/johndoe");
 linkedin.setCategory(UrlCategory.getProfile());
 linkedin.setPrefered(false);

 // Add to contact
 Contact contact = new Contact();
 contact.getUrls().add(homepage);
 contact.getUrls().add(linkedin);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [Url()](#Url--) |  |
## Methods

| Method | Description |
| --- | --- |
| [compareTo(Url pn)](#compareTo-com.aspose.email.Url-) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [equals(Url obj)](#equals-com.aspose.email.Url-) | Determines whether the specified Object is equal to the current Object. |
| [equals(Url x, Url y)](#equals-com.aspose.email.Url-com.aspose.email.Url-) | Determines whether the specified object instances are considered equal. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCategory()](#getCategory--) | Gets the category of this entry. |
| [getClass()](#getClass--) |  |
| [getHref()](#getHref--) | Gets the address of the website. |
| [getPrefered()](#getPrefered--) | Gets a value which defines whether this entry is the preferred one of its category. |
| [hashCode()](#hashCode--) | GetHashCode returns a hash function for this object. |
| [hashCode(Url obj)](#hashCode-com.aspose.email.Url-) | GetHashCode returns a hash function for specified object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(Url a, Url b)](#op-Equality-com.aspose.email.Url-com.aspose.email.Url-) | Determines whether the specified objects are equal. |
| [op_Inequality(Url a, Url b)](#op-Inequality-com.aspose.email.Url-com.aspose.email.Url-) | Determines whether the specified objects are not equal. |
| [setCategory(UrlCategory value)](#setCategory-com.aspose.email.UrlCategory-) | Sets the category of this entry. |
| [setHref(String value)](#setHref-java.lang.String-) | Sets the address of the website. |
| [setPrefered(boolean value)](#setPrefered-boolean-) | Sets a value which defines whether this entry is the preferred one of its category. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Url() {#Url--}
```
public Url()
```


### compareTo(Url pn) {#compareTo-com.aspose.email.Url-}
```
public int compareTo(Url pn)
```


Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| pn | [Url](../../com.aspose.email/url) |  |

**Returns:**
int - This method returns: a value less than 0 if this is less than value 0 if this is equal to value a value greater than 0 if this is greater than value.
### equals(Url obj) {#equals-com.aspose.email.Url-}
```
public final boolean equals(Url obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [Url](../../com.aspose.email/url) | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### equals(Url x, Url y) {#equals-com.aspose.email.Url-com.aspose.email.Url-}
```
public final boolean equals(Url x, Url y)
```


Determines whether the specified object instances are considered equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| x | [Url](../../com.aspose.email/url) | The first object to compare. |
| y | [Url](../../com.aspose.email/url) | The second object to compare. |

**Returns:**
boolean -  true  if the objects are considered equal; otherwise,  false . If both objA and objB are  null , the method returns  true .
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
### getCategory() {#getCategory--}
```
public final UrlCategory getCategory()
```


Gets the category of this entry.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) that says what this entry is for, such as a home or a work one.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getHref() {#getHref--}
```
public final String getHref()
```


Gets the address of the website.

**Returns:**
java.lang.String - The URL of the website, for example "https://www.example.com".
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
### hashCode(Url obj) {#hashCode-com.aspose.email.Url-}
```
public int hashCode(Url obj)
```


GetHashCode returns a hash function for specified object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [Url](../../com.aspose.email/url) | The Object for which a hash code is to be returned. |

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




### op_Equality(Url a, Url b) {#op-Equality-com.aspose.email.Url-com.aspose.email.Url-}
```
public static boolean op_Equality(Url a, Url b)
```


Determines whether the specified objects are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [Url](../../com.aspose.email/url) | First object to compare. |
| b | [Url](../../com.aspose.email/url) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are equal, otherwise  false .
### op_Inequality(Url a, Url b) {#op-Inequality-com.aspose.email.Url-com.aspose.email.Url-}
```
public static boolean op_Inequality(Url a, Url b)
```


Determines whether the specified objects are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [Url](../../com.aspose.email/url) | First object to compare. |
| b | [Url](../../com.aspose.email/url) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are not equal, otherwise  false .
### setCategory(UrlCategory value) {#setCategory-com.aspose.email.UrlCategory-}
```
public final void setCategory(UrlCategory value)
```


Sets the category of this entry.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [UrlCategory](../../com.aspose.email/urlcategory) | A [UrlCategory](../../com.aspose.email/urlcategory) that says what this entry is for, such as a home or a work one. |

### setHref(String value) {#setHref-java.lang.String-}
```
public final void setHref(String value)
```


Sets the address of the website.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The URL of the website, for example "https://www.example.com". |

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

