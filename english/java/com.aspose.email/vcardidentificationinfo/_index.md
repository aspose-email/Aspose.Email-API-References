---
title: VCardIdentificationInfo
second_title: Aspose.Email for Java API Reference
description: Represents the identification properties of a vCard the names of the contact their nickname their photograph and the dates personal to them.
type: docs
weight: 753
url: /java/com.aspose.email/vcardidentificationinfo/
---

**Inheritance:**
java.lang.Object
```
public final class VCardIdentificationInfo
```

Represents the identification properties of a vCard: the names of the contact, their nickname, their photograph and the dates personal to them.

This group is reached through [VCardContact.getIdentificationInfo()](../../com.aspose.email/vcardcontact\#getIdentificationInfo--). It gathers the vCard properties N, FN, NICKNAME, BDAY, ANNIVERSARY, PHOTO and GENDER.

```

 VCardContact contact = VCardContact.load("john-doe.vcf");

 System.out.println(contact.getIdentificationInfo().getDisplayName());
 System.out.println(contact.getIdentificationInfo().getFullName().getFamilyName());
 System.out.println(java.text.DateFormat.getDateInstance(java.text.DateFormat.SHORT)
         .format(contact.getIdentificationInfo().getBirthday()));
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardIdentificationInfo()](#VCardIdentificationInfo--) | Initializes a new instance of the [VCardIdentificationInfo](../../com.aspose.email/vcardidentificationinfo) class with no name and no photo. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAnniversary()](#getAnniversary--) | Gets the anniversary of the contact. |
| [getBirthday()](#getBirthday--) | Gets the birthday of the contact. |
| [getClass()](#getClass--) |  |
| [getDisplayName()](#getDisplayName--) | Gets the display name of the contact. |
| [getFullName()](#getFullName--) | Gets the structured name of the contact. |
| [getGender()](#getGender--) | Gets the gender of the contact. |
| [getNickname()](#getNickname--) | Gets the nickname of the contact. |
| [getPhoto()](#getPhoto--) | Gets the photograph of the contact. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAnniversary(Date value)](#setAnniversary-java.util.Date-) | Sets the anniversary of the contact. |
| [setBirthday(Date value)](#setBirthday-java.util.Date-) | Sets the birthday of the contact. |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | Sets the display name of the contact. |
| [setFullName(VCardFullName value)](#setFullName-com.aspose.email.VCardFullName-) | Sets the structured name of the contact. |
| [setGender(int value)](#setGender-int-) | Sets the gender of the contact. |
| [setNickname(String value)](#setNickname-java.lang.String-) | Sets the nickname of the contact. |
| [setPhoto(VCardPhoto value)](#setPhoto-com.aspose.email.VCardPhoto-) | Sets the photograph of the contact. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardIdentificationInfo() {#VCardIdentificationInfo--}
```
public VCardIdentificationInfo()
```


Initializes a new instance of the [VCardIdentificationInfo](../../com.aspose.email/vcardidentificationinfo) class with no name and no photo.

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
### getAnniversary() {#getAnniversary--}
```
public final Date getAnniversary()
```


Gets the anniversary of the contact.

This property is written only to vCard 4.0, which is the first version to define the ANNIVERSARY property.

**Returns:**
java.util.Date - The date of the wedding anniversary, or of another yearly event personal to the contact.
### getBirthday() {#getBirthday--}
```
public final Date getBirthday()
```


Gets the birthday of the contact.

**Returns:**
java.util.Date - The date of birth; the time part is not used.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


Gets the display name of the contact.

This is the vCard FN property, which the format requires. The name split into its parts is in \#getFullName().getFullName().

**Returns:**
java.lang.String - The name as it should be shown to a user, for example "Dr. John Doe".
### getFullName() {#getFullName--}
```
public final VCardFullName getFullName()
```


Gets the structured name of the contact.

This is the vCard N property. The name as one string is in \#getDisplayName().getDisplayName().

**Returns:**
[VCardFullName](../../com.aspose.email/vcardfullname) - A [VCardFullName](../../com.aspose.email/vcardfullname) with the name split into its parts.
### getGender() {#getGender--}
```
public final int getGender()
```


Gets the gender of the contact.

**Returns:**
int - A \#getGender().getGender() value; the default is  Gender.Unspecified .
### getNickname() {#getNickname--}
```
public final String getNickname()
```


Gets the nickname of the contact.

**Returns:**
java.lang.String - The informal name of the contact, for example "Johnny".
### getPhoto() {#getPhoto--}
```
public final VCardPhoto getPhoto()
```


Gets the photograph of the contact.

**Returns:**
[VCardPhoto](../../com.aspose.email/vcardphoto) - A [VCardPhoto](../../com.aspose.email/vcardphoto) with the image, or  null  when the vCard carries none.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAnniversary(Date value) {#setAnniversary-java.util.Date-}
```
public final void setAnniversary(Date value)
```


Sets the anniversary of the contact.

This property is written only to vCard 4.0, which is the first version to define the ANNIVERSARY property.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date of the wedding anniversary, or of another yearly event personal to the contact. |

### setBirthday(Date value) {#setBirthday-java.util.Date-}
```
public final void setBirthday(Date value)
```


Sets the birthday of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date of birth; the time part is not used. |

### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


Sets the display name of the contact.

This is the vCard FN property, which the format requires. The name split into its parts is in \#getFullName().getFullName().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name as it should be shown to a user, for example "Dr. John Doe". |

### setFullName(VCardFullName value) {#setFullName-com.aspose.email.VCardFullName-}
```
public final void setFullName(VCardFullName value)
```


Sets the structured name of the contact.

This is the vCard N property. The name as one string is in \#getDisplayName().getDisplayName().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardFullName](../../com.aspose.email/vcardfullname) | A [VCardFullName](../../com.aspose.email/vcardfullname) with the name split into its parts. |

### setGender(int value) {#setGender-int-}
```
public final void setGender(int value)
```


Sets the gender of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A \#getGender().getGender() value; the default is  Gender.Unspecified . |

### setNickname(String value) {#setNickname-java.lang.String-}
```
public final void setNickname(String value)
```


Sets the nickname of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The informal name of the contact, for example "Johnny". |

### setPhoto(VCardPhoto value) {#setPhoto-com.aspose.email.VCardPhoto-}
```
public final void setPhoto(VCardPhoto value)
```


Sets the photograph of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardPhoto](../../com.aspose.email/vcardphoto) | A [VCardPhoto](../../com.aspose.email/vcardphoto) with the image, or  null  when the vCard carries none. |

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

