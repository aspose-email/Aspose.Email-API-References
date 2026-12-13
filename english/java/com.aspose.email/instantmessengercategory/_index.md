---
title: InstantMessengerCategory
second_title: Aspose.Email for Java API Reference
description: Represents the service of an instant messenger address such as Skype Jabber or Custom.
type: docs
weight: 357
url: /java/com.aspose.email/instantmessengercategory/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class InstantMessengerCategory implements System.IEquatable<InstantMessengerCategory>
```

Represents the service of an instant messenger address, such as Skype, Jabber, or Custom.

This class provides predefined category values for the common messaging services (GoogleTalk, AIM, Yahoo, Skype, QQ, MSN, ICQ, Jabber), for the three generic slots Microsoft Outlook stores (ImAddress1 to ImAddress3), and supports custom categories through the constructor. Use the [InstantMessengerAddress.getCategory()](../../com.aspose.email/instantmessengeraddress\#getCategory--) property to specify the service of an address.

The instant messenger addresses of a contact are kept in [Contact.getInstantMessengers()](../../com.aspose.email/contact\#getInstantMessengers--), which also exposes the common services directly.

```

 Contact contact = new Contact();

 // Add a Skype address
 InstantMessengerAddress skype = new InstantMessengerAddress();
 skype.setAddress("john.doe.skype");
 skype.setCategory(InstantMessengerCategory.getSkype());
 contact.getInstantMessengers().add(skype);

 // Add an address of a service none of the predefined categories covers
 InstantMessengerAddress matrix = new InstantMessengerAddress();
 matrix.setAddress("@john_doe:matrix.org");
 matrix.setCategory(new InstantMessengerCategory("Matrix"));
 contact.getInstantMessengers().add(matrix);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [InstantMessengerCategory(String description)](#InstantMessengerCategory-java.lang.String-) | Initializes a new instance of the [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) class with the 'Custom' category and the specified description. |
## Fields

| Field | Description |
| --- | --- |
| [AIM_VALUE](#AIM-VALUE) | The string value for the 'AIM' category. |
| [CUSTOM_VALUE](#CUSTOM-VALUE) | The string value for the 'Custom' category. |
| [GOOGLE_TALK_VALUE](#GOOGLE-TALK-VALUE) | The string value for the 'GoogleTalk' category. |
| [ICQ_VALUE](#ICQ-VALUE) | The string value for the 'ICQ' category. |
| [IM_ADDRESS_1_VALUE](#IM-ADDRESS-1-VALUE) | The string value for the 'ImAddress1' category. |
| [IM_ADDRESS_2_VALUE](#IM-ADDRESS-2-VALUE) | The string value for the 'ImAddress2' category. |
| [IM_ADDRESS_3_VALUE](#IM-ADDRESS-3-VALUE) | The string value for the 'ImAddress3' category. |
| [JABBER_VALUE](#JABBER-VALUE) | The string value for the 'Jabber' category. |
| [MSN_VALUE](#MSN-VALUE) | The string value for the 'MSN' category. |
| [QQ_VALUE](#QQ-VALUE) | The string value for the 'QQ' category. |
| [SKYPE_VALUE](#SKYPE-VALUE) | The string value for the 'Skype' category. |
| [YAHOO_VALUE](#YAHOO-VALUE) | The string value for the 'Yahoo' category. |
## Methods

| Method | Description |
| --- | --- |
| [equals(InstantMessengerCategory other)](#equals-com.aspose.email.InstantMessengerCategory-) | Determines whether the specified category is equal to the current one. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getAIM()](#getAIM--) | Gets the category of an AOL Instant Messenger (AIM) account. |
| [getClass()](#getClass--) |  |
| [getCustom()](#getCustom--) | Gets the 'Custom' category with an empty description. |
| [getDescription()](#getDescription--) | Gets the description for the 'Custom' category of an instant messenger address. |
| [getGoogleTalk()](#getGoogleTalk--) | Gets the category of a Google Talk account. |
| [getICQ()](#getICQ--) | Gets the category of an ICQ account. |
| [getImAddress1()](#getImAddress1--) | Gets the category of the first generic instant messenger address of a contact. |
| [getImAddress2()](#getImAddress2--) | Gets the category of the second generic instant messenger address of a contact. |
| [getImAddress3()](#getImAddress3--) | Gets the category of the third generic instant messenger address of a contact. |
| [getJabber()](#getJabber--) | Gets the category of a Jabber (XMPP) account. |
| [getMSN()](#getMSN--) | Gets the category of an MSN Messenger account. |
| [getQQ()](#getQQ--) | Gets the category of a Tencent QQ account. |
| [getSkype()](#getSkype--) | Gets the category of a Skype account. |
| [getValue()](#getValue--) | Gets the category of an instant messenger address. |
| [getYahoo()](#getYahoo--) | Gets the category of a Yahoo! Messenger account. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(InstantMessengerCategory a, InstantMessengerCategory b)](#op-Equality-com.aspose.email.InstantMessengerCategory-com.aspose.email.InstantMessengerCategory-) | Determines whether the specified categories are equal. |
| [op_Inequality(InstantMessengerCategory a, InstantMessengerCategory b)](#op-Inequality-com.aspose.email.InstantMessengerCategory-com.aspose.email.InstantMessengerCategory-) | Determines whether the specified categories are not equal. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### InstantMessengerCategory(String description) {#InstantMessengerCategory-java.lang.String-}
```
public InstantMessengerCategory(String description)
```


Initializes a new instance of the [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) class with the 'Custom' category and the specified description.

Use this constructor for a messaging service that none of the predefined categories covers, for example "Matrix" or "Telegram".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| description | java.lang.String | The description for the 'Custom' category of an instant messenger address. |

### AIM_VALUE {#AIM-VALUE}
```
public static final String AIM_VALUE
```


The string value for the 'AIM' category.

### CUSTOM_VALUE {#CUSTOM-VALUE}
```
public static final String CUSTOM_VALUE
```


The string value for the 'Custom' category.

### GOOGLE_TALK_VALUE {#GOOGLE-TALK-VALUE}
```
public static final String GOOGLE_TALK_VALUE
```


The string value for the 'GoogleTalk' category.

### ICQ_VALUE {#ICQ-VALUE}
```
public static final String ICQ_VALUE
```


The string value for the 'ICQ' category.

### IM_ADDRESS_1_VALUE {#IM-ADDRESS-1-VALUE}
```
public static final String IM_ADDRESS_1_VALUE
```


The string value for the 'ImAddress1' category.

### IM_ADDRESS_2_VALUE {#IM-ADDRESS-2-VALUE}
```
public static final String IM_ADDRESS_2_VALUE
```


The string value for the 'ImAddress2' category.

### IM_ADDRESS_3_VALUE {#IM-ADDRESS-3-VALUE}
```
public static final String IM_ADDRESS_3_VALUE
```


The string value for the 'ImAddress3' category.

### JABBER_VALUE {#JABBER-VALUE}
```
public static final String JABBER_VALUE
```


The string value for the 'Jabber' category.

### MSN_VALUE {#MSN-VALUE}
```
public static final String MSN_VALUE
```


The string value for the 'MSN' category.

### QQ_VALUE {#QQ-VALUE}
```
public static final String QQ_VALUE
```


The string value for the 'QQ' category.

### SKYPE_VALUE {#SKYPE-VALUE}
```
public static final String SKYPE_VALUE
```


The string value for the 'Skype' category.

### YAHOO_VALUE {#YAHOO-VALUE}
```
public static final String YAHOO_VALUE
```


The string value for the 'Yahoo' category.

### equals(InstantMessengerCategory other) {#equals-com.aspose.email.InstantMessengerCategory-}
```
public boolean equals(InstantMessengerCategory other)
```


Determines whether the specified category is equal to the current one.

Two 'Custom' categories are equal only when their descriptions are also equal, since the description is part of the string representation of an instant messenger address category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | The category to compare with the current one. |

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
boolean -  true  if  obj  is a [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) with the same string representation as this one; otherwise,  false .
### getAIM() {#getAIM--}
```
public static InstantMessengerCategory getAIM()
```


Gets the category of an AOL Instant Messenger (AIM) account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "AIM".
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCustom() {#getCustom--}
```
public static InstantMessengerCategory getCustom()
```


Gets the 'Custom' category with an empty description.

To give the custom category a name of its own, create an instance with [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) instead.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "Custom".
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the description for the 'Custom' category of an instant messenger address.

**Returns:**
java.lang.String - The name given to a custom category, or an empty string for one of the predefined categories.
### getGoogleTalk() {#getGoogleTalk--}
```
public static InstantMessengerCategory getGoogleTalk()
```


Gets the category of a Google Talk account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "GoogleTalk".
### getICQ() {#getICQ--}
```
public static InstantMessengerCategory getICQ()
```


Gets the category of an ICQ account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "ICQ".
### getImAddress1() {#getImAddress1--}
```
public static InstantMessengerCategory getImAddress1()
```


Gets the category of the first generic instant messenger address of a contact.

Microsoft Outlook keeps three instant messenger addresses that are not tied to a particular service. Use this category and its two counterparts for them.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "ImAddress1".
### getImAddress2() {#getImAddress2--}
```
public static InstantMessengerCategory getImAddress2()
```


Gets the category of the second generic instant messenger address of a contact.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "ImAddress2".
### getImAddress3() {#getImAddress3--}
```
public static InstantMessengerCategory getImAddress3()
```


Gets the category of the third generic instant messenger address of a contact.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "ImAddress3".
### getJabber() {#getJabber--}
```
public static InstantMessengerCategory getJabber()
```


Gets the category of a Jabber (XMPP) account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "Jabber".
### getMSN() {#getMSN--}
```
public static InstantMessengerCategory getMSN()
```


Gets the category of an MSN Messenger account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "MSN".
### getQQ() {#getQQ--}
```
public static InstantMessengerCategory getQQ()
```


Gets the category of a Tencent QQ account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "QQ".
### getSkype() {#getSkype--}
```
public static InstantMessengerCategory getSkype()
```


Gets the category of a Skype account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "Skype".
### getValue() {#getValue--}
```
public final String getValue()
```


Gets the category of an instant messenger address.

**Returns:**
java.lang.String - One of the predefined values, such as "Skype" or "Jabber", or "Custom" for a category created with [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory).
### getYahoo() {#getYahoo--}
```
public static InstantMessengerCategory getYahoo()
```


Gets the category of a Yahoo! Messenger account.

**Returns:**
[InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) - An [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) whose \#getValue().getValue() is "Yahoo".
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




### op_Equality(InstantMessengerCategory a, InstantMessengerCategory b) {#op-Equality-com.aspose.email.InstantMessengerCategory-com.aspose.email.InstantMessengerCategory-}
```
public static boolean op_Equality(InstantMessengerCategory a, InstantMessengerCategory b)
```


Determines whether the specified categories are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | The first category to compare. |
| b | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | The second category to compare. |

**Returns:**
boolean -  true  if both categories have the same string representation, or both are  null ; otherwise,  false .
### op_Inequality(InstantMessengerCategory a, InstantMessengerCategory b) {#op-Inequality-com.aspose.email.InstantMessengerCategory-com.aspose.email.InstantMessengerCategory-}
```
public static boolean op_Inequality(InstantMessengerCategory a, InstantMessengerCategory b)
```


Determines whether the specified categories are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | The first category to compare. |
| b | [InstantMessengerCategory](../../com.aspose.email/instantmessengercategory) | The second category to compare. |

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

