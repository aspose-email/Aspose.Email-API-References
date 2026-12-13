---
title: PhoneNumberCategory
second_title: Aspose.Email for Java API Reference
description: Represents a category for a phone number such as Home Work Mobile or Fax.
type: docs
weight: 594
url: /java/com.aspose.email/phonenumbercategory/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class PhoneNumberCategory implements System.IEquatable<PhoneNumberCategory>
```

Represents a category for a phone number, such as Home, Work, Mobile, or Fax.

This class provides predefined category values for various phone number types (Home, Work, Mobile, Fax, Pager, etc.) and supports custom categories through the constructor. Use the [PhoneNumber.getCategory()](../../com.aspose.email/phonenumber\#getCategory--) property to specify the category of a phone number in a contact.

The predefined categories correspond to common phone number types used by Microsoft Exchange and other contact management applications.

```

 // Create phone numbers with different categories
 PhoneNumber workPhone = new PhoneNumber();
 workPhone.setNumber("+1 (555) 123-4567");
 workPhone.setCategory(PhoneNumberCategory.getWork());

 PhoneNumber mobilePhone = new PhoneNumber();
 mobilePhone.setNumber("+1 (555) 987-6543");
 mobilePhone.setCategory(PhoneNumberCategory.getMobile());

 // Create a custom category
 PhoneNumberCategory customCategory = new PhoneNumberCategory("Voyager");
 PhoneNumber satellitePhone = new PhoneNumber();
 satellitePhone.setNumber("+1 (555) 555-1234");
 satellitePhone.setCategory(customCategory);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [PhoneNumberCategory(String description)](#PhoneNumberCategory-java.lang.String-) | Initializes a new instance of the [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) class with 'Custom' category. |
## Fields

| Field | Description |
| --- | --- |
| [ASSISTANT_VALUE](#ASSISTANT-VALUE) | The string value for the 'Assistant' category. |
| [CALLBACK_VALUE](#CALLBACK-VALUE) | The string value for the 'Callback' category. |
| [CAR_VALUE](#CAR-VALUE) | The string value for the 'Car' category. |
| [COMPANY_VALUE](#COMPANY-VALUE) | The string value for the 'Company' category. |
| [CUSTOM_VALUE](#CUSTOM-VALUE) | The string value for the 'Custom' category. |
| [FAX_VALUE](#FAX-VALUE) | The string value for the 'Fax' category. |
| [HOME_FAX_VALUE](#HOME-FAX-VALUE) | The string value for the 'HomeFax' category. |
| [HOME_VALUE](#HOME-VALUE) | The string value for the 'Home' category. |
| [ISDN_VALUE](#ISDN-VALUE) | The string value for the 'Isdn' category. |
| [MOBILE_VALUE](#MOBILE-VALUE) | The string value for the 'Mobile' category. |
| [OFFICE_VALUE](#OFFICE-VALUE) | The string value for the 'Office' category. |
| [PAGER_VALUE](#PAGER-VALUE) | The string value for the 'Pager' category. |
| [PRIMARY_VALUE](#PRIMARY-VALUE) | The string value for the 'Primary' category. |
| [RADIO_VALUE](#RADIO-VALUE) | The string value for the 'Radio' category. |
| [TELEX_VALUE](#TELEX-VALUE) | The string value for the 'Telex' category. |
| [TTY_TDD_VALUE](#TTY-TDD-VALUE) | The string value for the 'TtyTdd' category. |
| [WORK_FAX_VALUE](#WORK-FAX-VALUE) | The string value for the 'WorkFax' category. |
| [WORK_VALUE](#WORK-VALUE) | The string value for the 'Work' category. |
## Methods

| Method | Description |
| --- | --- |
| [equals(PhoneNumberCategory other)](#equals-com.aspose.email.PhoneNumberCategory-) | Determines whether the specified category is equal to the current one. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getAssistant()](#getAssistant--) | Gets the category of the phone number of the assistant of the contact. |
| [getCallback()](#getCallback--) | Gets the category of a number to call the contact back on. |
| [getCar()](#getCar--) | Gets the category of a phone number in the car of the contact. |
| [getClass()](#getClass--) |  |
| [getCompany()](#getCompany--) | Gets the category of the main phone number of the company of the contact. |
| [getCustom()](#getCustom--) | Gets the category of a phone number whose kind none of the predefined categories covers. |
| [getDescription()](#getDescription--) | Gets the description for the 'Custom' category of a phone number. |
| [getFax()](#getFax--) | Gets the category of a fax number. |
| [getHome()](#getHome--) | Gets the category of a home phone number. |
| [getHomeFax()](#getHomeFax--) | Gets the category of a fax number at the home of the contact. |
| [getIsdn()](#getIsdn--) | Gets the category of an ISDN phone number. |
| [getMobile()](#getMobile--) | Gets the category of a mobile phone number. |
| [getOffice()](#getOffice--) | Gets the category of a phone number in the office of the contact. |
| [getPager()](#getPager--) | Gets the category of a pager number. |
| [getPrimary()](#getPrimary--) | Gets the category of the phone number to use before all others. |
| [getRadio()](#getRadio--) | Gets the category of a radio phone number. |
| [getTelex()](#getTelex--) | Gets the category of a telex number. |
| [getTtyTdd()](#getTtyTdd--) | Gets the category of a TTY/TDD number used by people with impaired hearing or speech. |
| [getValue()](#getValue--) | Gets the category of a phone number. |
| [getWork()](#getWork--) | Gets the category of a work phone number. |
| [getWorkFax()](#getWorkFax--) | Gets the category of a fax number at the workplace of the contact. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(PhoneNumberCategory a, PhoneNumberCategory b)](#op-Equality-com.aspose.email.PhoneNumberCategory-com.aspose.email.PhoneNumberCategory-) | Determines whether the specified categories are equal. |
| [op_Inequality(PhoneNumberCategory a, PhoneNumberCategory b)](#op-Inequality-com.aspose.email.PhoneNumberCategory-com.aspose.email.PhoneNumberCategory-) | Determines whether the specified categories are not equal. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PhoneNumberCategory(String description) {#PhoneNumberCategory-java.lang.String-}
```
public PhoneNumberCategory(String description)
```


Initializes a new instance of the [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) class with 'Custom' category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| description | java.lang.String | Description for the 'Custom' category of a phone number. |

### ASSISTANT_VALUE {#ASSISTANT-VALUE}
```
public static final String ASSISTANT_VALUE
```


The string value for the 'Assistant' category.

### CALLBACK_VALUE {#CALLBACK-VALUE}
```
public static final String CALLBACK_VALUE
```


The string value for the 'Callback' category.

### CAR_VALUE {#CAR-VALUE}
```
public static final String CAR_VALUE
```


The string value for the 'Car' category.

### COMPANY_VALUE {#COMPANY-VALUE}
```
public static final String COMPANY_VALUE
```


The string value for the 'Company' category.

### CUSTOM_VALUE {#CUSTOM-VALUE}
```
public static final String CUSTOM_VALUE
```


The string value for the 'Custom' category.

### FAX_VALUE {#FAX-VALUE}
```
public static final String FAX_VALUE
```


The string value for the 'Fax' category.

### HOME_FAX_VALUE {#HOME-FAX-VALUE}
```
public static final String HOME_FAX_VALUE
```


The string value for the 'HomeFax' category.

### HOME_VALUE {#HOME-VALUE}
```
public static final String HOME_VALUE
```


The string value for the 'Home' category.

### ISDN_VALUE {#ISDN-VALUE}
```
public static final String ISDN_VALUE
```


The string value for the 'Isdn' category.

### MOBILE_VALUE {#MOBILE-VALUE}
```
public static final String MOBILE_VALUE
```


The string value for the 'Mobile' category.

### OFFICE_VALUE {#OFFICE-VALUE}
```
public static final String OFFICE_VALUE
```


The string value for the 'Office' category.

### PAGER_VALUE {#PAGER-VALUE}
```
public static final String PAGER_VALUE
```


The string value for the 'Pager' category.

### PRIMARY_VALUE {#PRIMARY-VALUE}
```
public static final String PRIMARY_VALUE
```


The string value for the 'Primary' category.

### RADIO_VALUE {#RADIO-VALUE}
```
public static final String RADIO_VALUE
```


The string value for the 'Radio' category.

### TELEX_VALUE {#TELEX-VALUE}
```
public static final String TELEX_VALUE
```


The string value for the 'Telex' category.

### TTY_TDD_VALUE {#TTY-TDD-VALUE}
```
public static final String TTY_TDD_VALUE
```


The string value for the 'TtyTdd' category.

### WORK_FAX_VALUE {#WORK-FAX-VALUE}
```
public static final String WORK_FAX_VALUE
```


The string value for the 'WorkFax' category.

### WORK_VALUE {#WORK-VALUE}
```
public static final String WORK_VALUE
```


The string value for the 'Work' category.

### equals(PhoneNumberCategory other) {#equals-com.aspose.email.PhoneNumberCategory-}
```
public boolean equals(PhoneNumberCategory other)
```


Determines whether the specified category is equal to the current one.

Two 'Custom' categories are equal only when their descriptions are also equal, since the description is part of the string representation of a phone number category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) | The category to compare with the current one. |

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
boolean -  true  if  obj  is a [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) with the same string representation as this one; otherwise,  false .
### getAssistant() {#getAssistant--}
```
public static PhoneNumberCategory getAssistant()
```


Gets the category of the phone number of the assistant of the contact.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Assistant".
### getCallback() {#getCallback--}
```
public static PhoneNumberCategory getCallback()
```


Gets the category of a number to call the contact back on.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Callback".
### getCar() {#getCar--}
```
public static PhoneNumberCategory getCar()
```


Gets the category of a phone number in the car of the contact.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Car".
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompany() {#getCompany--}
```
public static PhoneNumberCategory getCompany()
```


Gets the category of the main phone number of the company of the contact.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Company".
### getCustom() {#getCustom--}
```
public static PhoneNumberCategory getCustom()
```


Gets the category of a phone number whose kind none of the predefined categories covers.

To give the custom category a name of its own, create an instance with [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) instead.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Custom".
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the description for the 'Custom' category of a phone number.

**Returns:**
java.lang.String - The name given to a custom category, or an empty string for one of the predefined categories.
### getFax() {#getFax--}
```
public static PhoneNumberCategory getFax()
```


Gets the category of a fax number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Fax".
### getHome() {#getHome--}
```
public static PhoneNumberCategory getHome()
```


Gets the category of a home phone number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Home".
### getHomeFax() {#getHomeFax--}
```
public static PhoneNumberCategory getHomeFax()
```


Gets the category of a fax number at the home of the contact.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "HomeFax".
### getIsdn() {#getIsdn--}
```
public static PhoneNumberCategory getIsdn()
```


Gets the category of an ISDN phone number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Isdn".
### getMobile() {#getMobile--}
```
public static PhoneNumberCategory getMobile()
```


Gets the category of a mobile phone number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Mobile".
### getOffice() {#getOffice--}
```
public static PhoneNumberCategory getOffice()
```


Gets the category of a phone number in the office of the contact.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Office".
### getPager() {#getPager--}
```
public static PhoneNumberCategory getPager()
```


Gets the category of a pager number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Pager".
### getPrimary() {#getPrimary--}
```
public static PhoneNumberCategory getPrimary()
```


Gets the category of the phone number to use before all others.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Primary".
### getRadio() {#getRadio--}
```
public static PhoneNumberCategory getRadio()
```


Gets the category of a radio phone number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Radio".
### getTelex() {#getTelex--}
```
public static PhoneNumberCategory getTelex()
```


Gets the category of a telex number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Telex".
### getTtyTdd() {#getTtyTdd--}
```
public static PhoneNumberCategory getTtyTdd()
```


Gets the category of a TTY/TDD number used by people with impaired hearing or speech.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "TtyTdd".
### getValue() {#getValue--}
```
public final String getValue()
```


Gets the category of a phone number.

**Returns:**
java.lang.String - One of the predefined values, such as "Home" or "Mobile", or "Custom" for a category created with [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory).
### getWork() {#getWork--}
```
public static PhoneNumberCategory getWork()
```


Gets the category of a work phone number.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "Work".
### getWorkFax() {#getWorkFax--}
```
public static PhoneNumberCategory getWorkFax()
```


Gets the category of a fax number at the workplace of the contact.

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) - A [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) whose \#getValue().getValue() is "WorkFax".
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




### op_Equality(PhoneNumberCategory a, PhoneNumberCategory b) {#op-Equality-com.aspose.email.PhoneNumberCategory-com.aspose.email.PhoneNumberCategory-}
```
public static boolean op_Equality(PhoneNumberCategory a, PhoneNumberCategory b)
```


Determines whether the specified categories are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) | The first category to compare. |
| b | [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) | The second category to compare. |

**Returns:**
boolean -  true  if both categories have the same string representation, or both are  null ; otherwise,  false .
### op_Inequality(PhoneNumberCategory a, PhoneNumberCategory b) {#op-Inequality-com.aspose.email.PhoneNumberCategory-com.aspose.email.PhoneNumberCategory-}
```
public static boolean op_Inequality(PhoneNumberCategory a, PhoneNumberCategory b)
```


Determines whether the specified categories are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) | The first category to compare. |
| b | [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) | The second category to compare. |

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

