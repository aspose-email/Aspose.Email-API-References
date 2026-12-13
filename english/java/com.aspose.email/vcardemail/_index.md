---
title: VCardEmail
second_title: Aspose.Email for Java API Reference
description: Represents the email property of a vCard EMAIL.
type: docs
weight: 746
url: /java/com.aspose.email/vcardemail/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.VCardHeaderInfo](../../com.aspose.email/vcardheaderinfo)
```
public final class VCardEmail extends VCardHeaderInfo
```

Represents the email property of a vCard (EMAIL).

The email addresses of a contact are held in [VCardContact.getEmails()](../../com.aspose.email/vcardcontact\#getEmails--). Set \#getEmailType().getEmailType() to say what kind of address it is; the value may combine several kinds.

```

 VCardEmail email = new VCardEmail();
 email.setEmailAddress("john.doe@company.com");
 email.setEmailType(VCardEmailType.INTERNET | VCardEmailType.PREF);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardEmail()](#VCardEmail--) | Initializes a new instance of the [VCardEmail](../../com.aspose.email/vcardemail) class with no address and no type. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEmailAddress()](#getEmailAddress--) | Gets the email address. |
| [getEmailType()](#getEmailType--) | Gets the kind of the email address. |
| [getParameters()](#getParameters--) | Gets the parameters of the property. |
| [getValueLocation()](#getValueLocation--) | Gets whether the value of the property is stored in the vCard or referenced from it. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEmailAddress(String value)](#setEmailAddress-java.lang.String-) | Sets the email address. |
| [setEmailType(int value)](#setEmailType-int-) | Sets the kind of the email address. |
| [setValueLocation(int value)](#setValueLocation-int-) | Sets whether the value of the property is stored in the vCard or referenced from it. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardEmail() {#VCardEmail--}
```
public VCardEmail()
```


Initializes a new instance of the [VCardEmail](../../com.aspose.email/vcardemail) class with no address and no type.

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
### getEmailAddress() {#getEmailAddress--}
```
public final String getEmailAddress()
```


Gets the email address.

**Returns:**
java.lang.String - The address, for example "john.doe@company.com".
### getEmailType() {#getEmailType--}
```
public final int getEmailType()
```


Gets the kind of the email address.

**Returns:**
int - A combination of [VCardEmailType](../../com.aspose.email/vcardemailtype) values, for example an internet address that is also the preferred one.
### getParameters() {#getParameters--}
```
public final List<String> getParameters()
```


Gets the parameters of the property.

The collection has no setter, but its contents can be changed. Use it for the parameters that have no member of their own, such as a language or an encoding.

**Returns:**
java.util.List<java.lang.String> - A list of the parameters as they appear in the vCard file, which is empty for a new property.
### getValueLocation() {#getValueLocation--}
```
public final int getValueLocation()
```


Gets whether the value of the property is stored in the vCard or referenced from it.

**Returns:**
int - A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value; the default is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE).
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




### setEmailAddress(String value) {#setEmailAddress-java.lang.String-}
```
public final void setEmailAddress(String value)
```


Sets the email address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address, for example "john.doe@company.com". |

### setEmailType(int value) {#setEmailType-int-}
```
public final void setEmailType(int value)
```


Sets the kind of the email address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A combination of [VCardEmailType](../../com.aspose.email/vcardemailtype) values, for example an internet address that is also the preferred one. |

### setValueLocation(int value) {#setValueLocation-int-}
```
public final void setValueLocation(int value)
```


Sets whether the value of the property is stored in the vCard or referenced from it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value; the default is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE). |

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

