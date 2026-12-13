---
title: EmailAddressCategory
second_title: Aspose.Email for Java API Reference
description: Represents a category for an email address such as Home Work or Custom.
type: docs
weight: 171
url: /java/com.aspose.email/emailaddresscategory/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class EmailAddressCategory implements System.IEquatable<EmailAddressCategory>
```

Represents a category for an email address, such as Home, Work, or Custom.

This class provides predefined category values (Home, Work, Email1-3) and supports custom categories through the constructor. Use the [EmailAddress.getCategory()](../../com.aspose.email/emailaddress\#getCategory--) property to specify the category of an email address in a contact.

The predefined categories correspond to common email address types used by Microsoft Exchange and other contact management applications.

```

 // Create email addresses with different categories
 EmailAddress workEmail = new EmailAddress("john.doe@company.com");
 workEmail.setCategory(EmailAddressCategory.getWork());

 EmailAddress personalEmail = new EmailAddress("john.doe@gmail.com");
 personalEmail.setCategory(EmailAddressCategory.getHome());

 // Create a custom category
 EmailAddressCategory customCategory = new EmailAddressCategory("Client");
 EmailAddress clientEmail = new EmailAddress("client@company.com");
 clientEmail.setCategory(customCategory);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [EmailAddressCategory(String description)](#EmailAddressCategory-java.lang.String-) | Initializes a new instance of the [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) class with the 'Custom' category and the specified description. |
## Fields

| Field | Description |
| --- | --- |
| [CUSTOM_VALUE](#CUSTOM-VALUE) | The string value for the 'Custom' category. |
| [EMAIL_1_VALUE](#EMAIL-1-VALUE) | The string value for the 'Email1' category. |
| [EMAIL_2_VALUE](#EMAIL-2-VALUE) | The string value for the 'Email2' category. |
| [EMAIL_3_VALUE](#EMAIL-3-VALUE) | The string value for the 'Email3' category. |
| [EmailValue](#EmailValue) | The string value for the 'Email' category. |
| [HOME_VALUE](#HOME-VALUE) | The string value for the 'Home' category. |
| [WORK_VALUE](#WORK-VALUE) | The string value for the 'Work' category. |
## Methods

| Method | Description |
| --- | --- |
| [equals(EmailAddressCategory other)](#equals-com.aspose.email.EmailAddressCategory-) | Determines whether the specified category is equal to the current one. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getClass()](#getClass--) |  |
| [getCustom()](#getCustom--) | Gets the category of an email address whose kind none of the predefined categories covers. |
| [getDescription()](#getDescription--) | Gets the description for the 'Custom' category of an email address. |
| [getEmail()](#getEmail--) | Gets the generic email category used by Microsoft Exchange, which is not tied to one of the three numbered slots. |
| [getEmail1()](#getEmail1--) | Gets the category of the first of the three email addresses used by Microsoft Exchange. |
| [getEmail2()](#getEmail2--) | Gets the category of the second of the three email addresses used by Microsoft Exchange. |
| [getEmail3()](#getEmail3--) | Gets the category of the third of the three email addresses used by Microsoft Exchange. |
| [getHome()](#getHome--) | Gets the category of a personal email address of the contact. |
| [getValue()](#getValue--) | Gets the category of an email address. |
| [getWork()](#getWork--) | Gets the category of a work email address of the contact. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(EmailAddressCategory a, EmailAddressCategory b)](#op-Equality-com.aspose.email.EmailAddressCategory-com.aspose.email.EmailAddressCategory-) | Determines whether the specified categories are equal. |
| [op_Inequality(EmailAddressCategory a, EmailAddressCategory b)](#op-Inequality-com.aspose.email.EmailAddressCategory-com.aspose.email.EmailAddressCategory-) | Determines whether the specified categories are not equal. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EmailAddressCategory(String description) {#EmailAddressCategory-java.lang.String-}
```
public EmailAddressCategory(String description)
```


Initializes a new instance of the [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) class with the 'Custom' category and the specified description.

Use this constructor for a kind of address that neither \#getHome().getHome() nor \#getWork().getWork() covers, for example "Billing".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| description | java.lang.String | The description for the 'Custom' category of an email address. |

### CUSTOM_VALUE {#CUSTOM-VALUE}
```
public static final String CUSTOM_VALUE
```


The string value for the 'Custom' category.

### EMAIL_1_VALUE {#EMAIL-1-VALUE}
```
public static final String EMAIL_1_VALUE
```


The string value for the 'Email1' category.

### EMAIL_2_VALUE {#EMAIL-2-VALUE}
```
public static final String EMAIL_2_VALUE
```


The string value for the 'Email2' category.

### EMAIL_3_VALUE {#EMAIL-3-VALUE}
```
public static final String EMAIL_3_VALUE
```


The string value for the 'Email3' category.

### EmailValue {#EmailValue}
```
public static final String EmailValue
```


The string value for the 'Email' category.

### HOME_VALUE {#HOME-VALUE}
```
public static final String HOME_VALUE
```


The string value for the 'Home' category.

### WORK_VALUE {#WORK-VALUE}
```
public static final String WORK_VALUE
```


The string value for the 'Work' category.

### equals(EmailAddressCategory other) {#equals-com.aspose.email.EmailAddressCategory-}
```
public boolean equals(EmailAddressCategory other)
```


Determines whether the specified category is equal to the current one.

Two 'Custom' categories are equal only when their descriptions are also equal, since the description is part of the string representation of an email address category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | The category to compare with the current one. |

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
boolean -  true  if  obj  is a [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) with the same string representation as this one; otherwise,  false .
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCustom() {#getCustom--}
```
public static EmailAddressCategory getCustom()
```


Gets the category of an email address whose kind none of the predefined categories covers.

To give the custom category a name of its own, create an instance with [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) instead.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) whose \#getValue().getValue() is "Custom".
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the description for the 'Custom' category of an email address.

**Returns:**
java.lang.String - The name given to a custom category, or an empty string for one of the predefined categories.
### getEmail() {#getEmail--}
```
public static EmailAddressCategory getEmail()
```


Gets the generic email category used by Microsoft Exchange, which is not tied to one of the three numbered slots.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) whose \#getValue().getValue() is "Email".
### getEmail1() {#getEmail1--}
```
public static EmailAddressCategory getEmail1()
```


Gets the category of the first of the three email addresses used by Microsoft Exchange.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) whose \#getValue().getValue() is "Email1".
### getEmail2() {#getEmail2--}
```
public static EmailAddressCategory getEmail2()
```


Gets the category of the second of the three email addresses used by Microsoft Exchange.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) whose \#getValue().getValue() is "Email2".
### getEmail3() {#getEmail3--}
```
public static EmailAddressCategory getEmail3()
```


Gets the category of the third of the three email addresses used by Microsoft Exchange.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) whose \#getValue().getValue() is "Email3".
### getHome() {#getHome--}
```
public static EmailAddressCategory getHome()
```


Gets the category of a personal email address of the contact.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) whose \#getValue().getValue() is "Home".
### getValue() {#getValue--}
```
public final String getValue()
```


Gets the category of an email address.

**Returns:**
java.lang.String - One of the predefined values, such as "Home" or "Work", or "Custom" for a category created with [EmailAddressCategory](../../com.aspose.email/emailaddresscategory).
### getWork() {#getWork--}
```
public static EmailAddressCategory getWork()
```


Gets the category of a work email address of the contact.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) whose \#getValue().getValue() is "Work".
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




### op_Equality(EmailAddressCategory a, EmailAddressCategory b) {#op-Equality-com.aspose.email.EmailAddressCategory-com.aspose.email.EmailAddressCategory-}
```
public static boolean op_Equality(EmailAddressCategory a, EmailAddressCategory b)
```


Determines whether the specified categories are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | The first category to compare. |
| b | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | The second category to compare. |

**Returns:**
boolean -  true  if both categories have the same string representation, or both are  null ; otherwise,  false .
### op_Inequality(EmailAddressCategory a, EmailAddressCategory b) {#op-Inequality-com.aspose.email.EmailAddressCategory-com.aspose.email.EmailAddressCategory-}
```
public static boolean op_Inequality(EmailAddressCategory a, EmailAddressCategory b)
```


Determines whether the specified categories are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | The first category to compare. |
| b | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | The second category to compare. |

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

