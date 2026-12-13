---
title: AssociatedPersonCategory
second_title: Aspose.Email for Java API Reference
description: Represents the relationship of a person associated with a contact such as Spouse Manager or Custom.
type: docs
weight: 62
url: /java/com.aspose.email/associatedpersoncategory/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class AssociatedPersonCategory implements System.IEquatable<AssociatedPersonCategory>
```

Represents the relationship of a person associated with a contact, such as Spouse, Manager, or Custom.

This class provides predefined category values for family members (Spouse, Child, Mother, Father, Parent, Brother, Sister), personal relations (Friend, Relative, Partner, DomesticPartner) and business relations (Manager, Assistant, ReferredBy), and supports custom categories through the constructor. Use the [AssociatedPerson.getCategory()](../../com.aspose.email/associatedperson\#getCategory--) property to specify the relationship of an associated person.

The associated persons of a contact are kept in [Contact.getAssociatedPersons()](../../com.aspose.email/contact\#getAssociatedPersons--), which also exposes the most common relations, such as the spouse and the manager, directly.

```

 Contact contact = new Contact();

 // Add the spouse of the contact
 AssociatedPerson spouse = new AssociatedPerson();
 spouse.setName("Jane Doe");
 spouse.setCategory(AssociatedPersonCategory.getSpouse());
 contact.getAssociatedPersons().add(spouse);

 // Add a person whose relation none of the predefined categories covers
 AssociatedPerson mentor = new AssociatedPerson();
 mentor.setName("Richard Roe");
 mentor.setCategory(new AssociatedPersonCategory("Mentor"));
 contact.getAssociatedPersons().add(mentor);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [AssociatedPersonCategory(String description)](#AssociatedPersonCategory-java.lang.String-) | Initializes a new instance of the [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) class with the 'Custom' category and the specified description. |
## Fields

| Field | Description |
| --- | --- |
| [ASSISTANT_VALUE](#ASSISTANT-VALUE) | The string value for the 'Assistant' category. |
| [BROTHER_VALUE](#BROTHER-VALUE) | The string value for the 'Brother' category. |
| [CHILD_VALUE](#CHILD-VALUE) | The string value for the 'Child' category. |
| [CUSTOM_VALUE](#CUSTOM-VALUE) | The string value for the 'Custom' category. |
| [DOMESTIC_PARTNER_VALUE](#DOMESTIC-PARTNER-VALUE) | The string value for the 'DomesticPartner' category. |
| [FATHER_VALUE](#FATHER-VALUE) | The string value for the 'Father' category. |
| [FRIEND_VALUE](#FRIEND-VALUE) | The string value for the 'Friend' category. |
| [MANAGER_VALUE](#MANAGER-VALUE) | The string value for the 'Manager' category. |
| [MOTHER_VALUE](#MOTHER-VALUE) | The string value for the 'Mother' category. |
| [PARENT_VALUE](#PARENT-VALUE) | The string value for the 'Parent' category. |
| [PARTNER_VALUE](#PARTNER-VALUE) | The string value for the 'Partner' category. |
| [REFERRED_BY_VALUE](#REFERRED-BY-VALUE) | The string value for the 'ReferredBy' category. |
| [RELATIVE_VALUE](#RELATIVE-VALUE) | The string value for the 'Relative' category. |
| [SISTER_VALUE](#SISTER-VALUE) | The string value for the 'Sister' category. |
| [SPOUSE_VALUE](#SPOUSE-VALUE) | The string value for the 'Spouse' category. |
## Methods

| Method | Description |
| --- | --- |
| [equals(AssociatedPersonCategory other)](#equals-com.aspose.email.AssociatedPersonCategory-) | Determines whether the specified category is equal to the current one. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified object is equal to the current object. |
| [getAssistant()](#getAssistant--) | Gets the category of the assistant of the contact. |
| [getBrother()](#getBrother--) | Gets the category of a brother of the contact. |
| [getChild()](#getChild--) | Gets the category of a child of the contact. |
| [getClass()](#getClass--) |  |
| [getCustom()](#getCustom--) | Gets the 'Custom' category with an empty description. |
| [getDescription()](#getDescription--) | Gets the description for the 'Custom' category of a person. |
| [getDomesticPartner()](#getDomesticPartner--) | Gets the category of the domestic partner of the contact. |
| [getFather()](#getFather--) | Gets the category of the father of the contact. |
| [getFriend()](#getFriend--) | Gets the category of a friend of the contact. |
| [getManager()](#getManager--) | Gets the category of the manager of the contact. |
| [getMother()](#getMother--) | Gets the category of the mother of the contact. |
| [getParent()](#getParent--) | Gets the category of a parent of the contact. |
| [getPartner()](#getPartner--) | Gets the category of a business partner of the contact. |
| [getReferredBy()](#getReferredBy--) | Gets the category of the person who referred the contact. |
| [getRelative()](#getRelative--) | Gets the category of a relative of the contact. |
| [getSister()](#getSister--) | Gets the category of a sister of the contact. |
| [getSpouse()](#getSpouse--) | Gets the category of the spouse of the contact. |
| [getValue()](#getValue--) | Gets the category of an associated person. |
| [hashCode()](#hashCode--) | Returns a hash code for this object. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(AssociatedPersonCategory a, AssociatedPersonCategory b)](#op-Equality-com.aspose.email.AssociatedPersonCategory-com.aspose.email.AssociatedPersonCategory-) | Determines whether the specified categories are equal. |
| [op_Inequality(AssociatedPersonCategory a, AssociatedPersonCategory b)](#op-Inequality-com.aspose.email.AssociatedPersonCategory-com.aspose.email.AssociatedPersonCategory-) | Determines whether the specified categories are not equal. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AssociatedPersonCategory(String description) {#AssociatedPersonCategory-java.lang.String-}
```
public AssociatedPersonCategory(String description)
```


Initializes a new instance of the [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) class with the 'Custom' category and the specified description.

Use this constructor for a relationship that none of the predefined categories covers, for example "Mentor" or "Neighbour".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| description | java.lang.String | The description for the 'Custom' category of a person. |

### ASSISTANT_VALUE {#ASSISTANT-VALUE}
```
public static final String ASSISTANT_VALUE
```


The string value for the 'Assistant' category.

### BROTHER_VALUE {#BROTHER-VALUE}
```
public static final String BROTHER_VALUE
```


The string value for the 'Brother' category.

### CHILD_VALUE {#CHILD-VALUE}
```
public static final String CHILD_VALUE
```


The string value for the 'Child' category.

### CUSTOM_VALUE {#CUSTOM-VALUE}
```
public static final String CUSTOM_VALUE
```


The string value for the 'Custom' category.

### DOMESTIC_PARTNER_VALUE {#DOMESTIC-PARTNER-VALUE}
```
public static final String DOMESTIC_PARTNER_VALUE
```


The string value for the 'DomesticPartner' category.

### FATHER_VALUE {#FATHER-VALUE}
```
public static final String FATHER_VALUE
```


The string value for the 'Father' category.

### FRIEND_VALUE {#FRIEND-VALUE}
```
public static final String FRIEND_VALUE
```


The string value for the 'Friend' category.

### MANAGER_VALUE {#MANAGER-VALUE}
```
public static final String MANAGER_VALUE
```


The string value for the 'Manager' category.

### MOTHER_VALUE {#MOTHER-VALUE}
```
public static final String MOTHER_VALUE
```


The string value for the 'Mother' category.

### PARENT_VALUE {#PARENT-VALUE}
```
public static final String PARENT_VALUE
```


The string value for the 'Parent' category.

### PARTNER_VALUE {#PARTNER-VALUE}
```
public static final String PARTNER_VALUE
```


The string value for the 'Partner' category.

### REFERRED_BY_VALUE {#REFERRED-BY-VALUE}
```
public static final String REFERRED_BY_VALUE
```


The string value for the 'ReferredBy' category.

### RELATIVE_VALUE {#RELATIVE-VALUE}
```
public static final String RELATIVE_VALUE
```


The string value for the 'Relative' category.

### SISTER_VALUE {#SISTER-VALUE}
```
public static final String SISTER_VALUE
```


The string value for the 'Sister' category.

### SPOUSE_VALUE {#SPOUSE-VALUE}
```
public static final String SPOUSE_VALUE
```


The string value for the 'Spouse' category.

### equals(AssociatedPersonCategory other) {#equals-com.aspose.email.AssociatedPersonCategory-}
```
public boolean equals(AssociatedPersonCategory other)
```


Determines whether the specified category is equal to the current one.

Two 'Custom' categories are equal only when their descriptions are also equal, since the description is part of the string representation of a person category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) | The category to compare with the current one. |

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
boolean -  true  if  obj  is a [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) with the same string representation as this one; otherwise,  false .
### getAssistant() {#getAssistant--}
```
public static AssociatedPersonCategory getAssistant()
```


Gets the category of the assistant of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Assistant".
### getBrother() {#getBrother--}
```
public static AssociatedPersonCategory getBrother()
```


Gets the category of a brother of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Brother".
### getChild() {#getChild--}
```
public static AssociatedPersonCategory getChild()
```


Gets the category of a child of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Child".
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCustom() {#getCustom--}
```
public static AssociatedPersonCategory getCustom()
```


Gets the 'Custom' category with an empty description.

To give the custom category a name of its own, create an instance with \#AssociatedPersonCategory(String).AssociatedPersonCategory(String) instead.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Custom".
### getDescription() {#getDescription--}
```
public final String getDescription()
```


Gets the description for the 'Custom' category of a person.

**Returns:**
java.lang.String - The name given to a custom category, or an empty string for one of the predefined categories.
### getDomesticPartner() {#getDomesticPartner--}
```
public static AssociatedPersonCategory getDomesticPartner()
```


Gets the category of the domestic partner of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "DomesticPartner".
### getFather() {#getFather--}
```
public static AssociatedPersonCategory getFather()
```


Gets the category of the father of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Father".
### getFriend() {#getFriend--}
```
public static AssociatedPersonCategory getFriend()
```


Gets the category of a friend of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Friend".
### getManager() {#getManager--}
```
public static AssociatedPersonCategory getManager()
```


Gets the category of the manager of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Manager".
### getMother() {#getMother--}
```
public static AssociatedPersonCategory getMother()
```


Gets the category of the mother of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Mother".
### getParent() {#getParent--}
```
public static AssociatedPersonCategory getParent()
```


Gets the category of a parent of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Parent".
### getPartner() {#getPartner--}
```
public static AssociatedPersonCategory getPartner()
```


Gets the category of a business partner of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Partner".
### getReferredBy() {#getReferredBy--}
```
public static AssociatedPersonCategory getReferredBy()
```


Gets the category of the person who referred the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "ReferredBy".
### getRelative() {#getRelative--}
```
public static AssociatedPersonCategory getRelative()
```


Gets the category of a relative of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Relative".
### getSister() {#getSister--}
```
public static AssociatedPersonCategory getSister()
```


Gets the category of a sister of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Sister".
### getSpouse() {#getSpouse--}
```
public static AssociatedPersonCategory getSpouse()
```


Gets the category of the spouse of the contact.

**Returns:**
[AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) - An [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) whose \#getValue().getValue() is "Spouse".
### getValue() {#getValue--}
```
public final String getValue()
```


Gets the category of an associated person.

**Returns:**
java.lang.String - One of the predefined values, such as "Spouse" or "Manager", or "Custom" for a category created with \#AssociatedPersonCategory(String).AssociatedPersonCategory(String).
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




### op_Equality(AssociatedPersonCategory a, AssociatedPersonCategory b) {#op-Equality-com.aspose.email.AssociatedPersonCategory-com.aspose.email.AssociatedPersonCategory-}
```
public static boolean op_Equality(AssociatedPersonCategory a, AssociatedPersonCategory b)
```


Determines whether the specified categories are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) | The first category to compare. |
| b | [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) | The second category to compare. |

**Returns:**
boolean -  true  if both categories have the same string representation, or both are  null ; otherwise,  false .
### op_Inequality(AssociatedPersonCategory a, AssociatedPersonCategory b) {#op-Inequality-com.aspose.email.AssociatedPersonCategory-com.aspose.email.AssociatedPersonCategory-}
```
public static boolean op_Inequality(AssociatedPersonCategory a, AssociatedPersonCategory b)
```


Determines whether the specified categories are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) | The first category to compare. |
| b | [AssociatedPersonCategory](../../com.aspose.email/associatedpersoncategory) | The second category to compare. |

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

