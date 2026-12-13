---
title: UrlCategory
second_title: Aspose.Email for Java API Reference
description: Represents a category for a URL such as HomePage Blog or Custom.
type: docs
weight: 734
url: /java/com.aspose.email/urlcategory/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class UrlCategory implements System.IEquatable<UrlCategory>
```

Represents a category for a URL, such as HomePage, Blog, or Custom.

This class provides predefined category values (Profile, HomePage, Home, Work, Blog, Ftp) and supports custom categories through the constructor. Use the [Url.getCategory()](../../com.aspose.email/url\#getCategory--) property to specify the category of a URL in a contact.

The predefined categories correspond to common website types used by Microsoft Exchange and other contact management applications.

```

 Contact contact = new Contact();

 // Add URLs with different categories
 Url work = new Url();
 work.setHref("https://www.company.com");
 work.setCategory(UrlCategory.getWork());
 contact.getUrls().add(work);

 Url blog = new Url();
 blog.setHref("https://blog.john-doe.com");
 blog.setCategory(UrlCategory.getBlog());
 contact.getUrls().add(blog);

 // Create a custom category
 Url portfolio = new Url();
 portfolio.setHref("https://portfolio.john-doe.com");
 portfolio.setCategory(new UrlCategory("Portfolio"));
 contact.getUrls().add(portfolio);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [UrlCategory(String description)](#UrlCategory-java.lang.String-) | Initializes a new instance of the [UrlCategory](../../com.aspose.email/urlcategory) class with the 'Custom' category and the specified description. |
## Fields

| Field | Description |
| --- | --- |
| [BLOG_VALUE](#BLOG-VALUE) | The string value for the 'Blog' category. |
| [CUSTOM_VALUE](#CUSTOM-VALUE) | The string value for the 'Custom' category. |
| [FTP_VALUE](#FTP-VALUE) | The string value for the 'Ftp' category. |
| [HOME_PAGE_VALUE](#HOME-PAGE-VALUE) | The string value for the 'HomePage' category. |
| [HOME_VALUE](#HOME-VALUE) | The string value for the 'Home' category. |
| [PROFILE_VALUE](#PROFILE-VALUE) | The string value for the 'Profile' category. |
| [WORK_VALUE](#WORK-VALUE) | The string value for the 'Work' category. |
## Methods

| Method | Description |
| --- | --- |
| [equals(UrlCategory other)](#equals-com.aspose.email.UrlCategory-) | Determines whether the specified category is equal to the current one. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getBlog()](#getBlog--) | Gets the category of a blog of the contact. |
| [getClass()](#getClass--) |  |
| [getCustom()](#getCustom--) | Gets the 'Custom' category with an empty description. |
| [getDescription()](#getDescription--) | Gets the description for the 'Custom' category of a URL. |
| [getFtp()](#getFtp--) | Gets the category of an FTP address of the contact. |
| [getHome()](#getHome--) | Gets the category of a personal site of the contact. |
| [getHomePage()](#getHomePage--) | Gets the category of the main web page of the contact. |
| [getProfile()](#getProfile--) | Gets the category of a URL that points to a profile page, such as a social-network profile. |
| [getValue()](#getValue--) | Gets the category of a URL. |
| [getWork()](#getWork--) | Gets the category of a work-related site of the contact, such as the site of the company they work for. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(UrlCategory a, UrlCategory b)](#op-Equality-com.aspose.email.UrlCategory-com.aspose.email.UrlCategory-) | Determines whether the specified categories are equal. |
| [op_Inequality(UrlCategory a, UrlCategory b)](#op-Inequality-com.aspose.email.UrlCategory-com.aspose.email.UrlCategory-) | Determines whether the specified categories are not equal. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### UrlCategory(String description) {#UrlCategory-java.lang.String-}
```
public UrlCategory(String description)
```


Initializes a new instance of the [UrlCategory](../../com.aspose.email/urlcategory) class with the 'Custom' category and the specified description.

Use this constructor for a kind of website that none of the predefined categories covers, for example "Portfolio" or "Shop".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| description | java.lang.String | The description for the 'Custom' category of a URL. |

### BLOG_VALUE {#BLOG-VALUE}
```
public static final String BLOG_VALUE
```


The string value for the 'Blog' category.

### CUSTOM_VALUE {#CUSTOM-VALUE}
```
public static final String CUSTOM_VALUE
```


The string value for the 'Custom' category.

### FTP_VALUE {#FTP-VALUE}
```
public static final String FTP_VALUE
```


The string value for the 'Ftp' category.

### HOME_PAGE_VALUE {#HOME-PAGE-VALUE}
```
public static final String HOME_PAGE_VALUE
```


The string value for the 'HomePage' category.

### HOME_VALUE {#HOME-VALUE}
```
public static final String HOME_VALUE
```


The string value for the 'Home' category.

### PROFILE_VALUE {#PROFILE-VALUE}
```
public static final String PROFILE_VALUE
```


The string value for the 'Profile' category.

### WORK_VALUE {#WORK-VALUE}
```
public static final String WORK_VALUE
```


The string value for the 'Work' category.

### equals(UrlCategory other) {#equals-com.aspose.email.UrlCategory-}
```
public boolean equals(UrlCategory other)
```


Determines whether the specified category is equal to the current one.

Two 'Custom' categories are equal only when their descriptions are also equal, since the description is part of the string representation of a URL category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [UrlCategory](../../com.aspose.email/urlcategory) | The category to compare with the current one. |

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
boolean -  true  if  obj  is a [UrlCategory](../../com.aspose.email/urlcategory) with the same string representation as this one; otherwise,  false .
### getBlog() {#getBlog--}
```
public static UrlCategory getBlog()
```


Gets the category of a blog of the contact.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) whose \#getValue().getValue() is "Blog".
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCustom() {#getCustom--}
```
public static UrlCategory getCustom()
```


Gets the 'Custom' category with an empty description.

To give the custom category a name of its own, create an instance with \#UrlCategory(String).UrlCategory(String) instead.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) whose \#getValue().getValue() is "Custom".
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the description for the 'Custom' category of a URL.

**Returns:**
java.lang.String - The name given to a custom category, or an empty string for one of the predefined categories.
### getFtp() {#getFtp--}
```
public static UrlCategory getFtp()
```


Gets the category of an FTP address of the contact.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) whose \#getValue().getValue() is "Ftp".
### getHome() {#getHome--}
```
public static UrlCategory getHome()
```


Gets the category of a personal site of the contact.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) whose \#getValue().getValue() is "Home".
### getHomePage() {#getHomePage--}
```
public static UrlCategory getHomePage()
```


Gets the category of the main web page of the contact.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) whose \#getValue().getValue() is "HomePage".
### getProfile() {#getProfile--}
```
public static UrlCategory getProfile()
```


Gets the category of a URL that points to a profile page, such as a social-network profile.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) whose \#getValue().getValue() is "Profile".
### getValue() {#getValue--}
```
public final String getValue()
```


Gets the category of a URL.

**Returns:**
java.lang.String - One of the predefined values, such as "HomePage" or "Work", or "Custom" for a category created with \#UrlCategory(String).UrlCategory(String).
### getWork() {#getWork--}
```
public static UrlCategory getWork()
```


Gets the category of a work-related site of the contact, such as the site of the company they work for.

**Returns:**
[UrlCategory](../../com.aspose.email/urlcategory) - A [UrlCategory](../../com.aspose.email/urlcategory) whose \#getValue().getValue() is "Work".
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




### op_Equality(UrlCategory a, UrlCategory b) {#op-Equality-com.aspose.email.UrlCategory-com.aspose.email.UrlCategory-}
```
public static boolean op_Equality(UrlCategory a, UrlCategory b)
```


Determines whether the specified categories are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [UrlCategory](../../com.aspose.email/urlcategory) | The first category to compare. |
| b | [UrlCategory](../../com.aspose.email/urlcategory) | The second category to compare. |

**Returns:**
boolean -  true  if both categories have the same string representation, or both are  null ; otherwise,  false .
### op_Inequality(UrlCategory a, UrlCategory b) {#op-Inequality-com.aspose.email.UrlCategory-com.aspose.email.UrlCategory-}
```
public static boolean op_Inequality(UrlCategory a, UrlCategory b)
```


Determines whether the specified categories are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [UrlCategory](../../com.aspose.email/urlcategory) | The first category to compare. |
| b | [UrlCategory](../../com.aspose.email/urlcategory) | The second category to compare. |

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

