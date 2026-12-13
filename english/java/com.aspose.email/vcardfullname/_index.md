---
title: VCardFullName
second_title: Aspose.Email for Java API Reference
description: Represents the structured name property of a vCard N the name of the contact split into its parts.
type: docs
weight: 750
url: /java/com.aspose.email/vcardfullname/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.VCardHeaderInfo](../../com.aspose.email/vcardheaderinfo)
```
public final class VCardFullName extends VCardHeaderInfo
```

Represents the structured name property of a vCard (N): the name of the contact split into its parts.

The name of a contact is held in [VCardIdentificationInfo.getFullName()](../../com.aspose.email/vcardidentificationinfo\#getFullName--). For the same name as a single string, ready to be shown to a user, see [VCardIdentificationInfo.getDisplayName()](../../com.aspose.email/vcardidentificationinfo\#getDisplayName--).

Every part is optional, so a vCard may carry a family name alone.

```

 VCardFullName name = new VCardFullName();
 name.setHonorificPrefixes("Dr.");
 name.setGivenName("John");
 name.setMiddleName("Michael");
 name.setFamilyName("Doe");
 name.setHonorificPostfixes("Jr.");
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardFullName()](#VCardFullName--) | Initializes a new instance of the [VCardFullName](../../com.aspose.email/vcardfullname) class with all its parts unset. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFamilyName()](#getFamilyName--) | Gets the family name of the contact. |
| [getGivenName()](#getGivenName--) | Gets the given name of the contact. |
| [getHonorificPostfixes()](#getHonorificPostfixes--) | Gets the honorific postfixes of the contact. |
| [getHonorificPrefixes()](#getHonorificPrefixes--) | Gets the honorific prefixes of the contact. |
| [getMiddleName()](#getMiddleName--) | Gets the middle name of the contact. |
| [getParameters()](#getParameters--) | Gets the parameters of the property. |
| [getValueLocation()](#getValueLocation--) | Gets whether the value of the property is stored in the vCard or referenced from it. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFamilyName(String value)](#setFamilyName-java.lang.String-) | Sets the family name of the contact. |
| [setGivenName(String value)](#setGivenName-java.lang.String-) | Sets the given name of the contact. |
| [setHonorificPostfixes(String value)](#setHonorificPostfixes-java.lang.String-) | Sets the honorific postfixes of the contact. |
| [setHonorificPrefixes(String value)](#setHonorificPrefixes-java.lang.String-) | Sets the honorific prefixes of the contact. |
| [setMiddleName(String value)](#setMiddleName-java.lang.String-) | Sets the middle name of the contact. |
| [setValueLocation(int value)](#setValueLocation-int-) | Sets whether the value of the property is stored in the vCard or referenced from it. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardFullName() {#VCardFullName--}
```
public VCardFullName()
```


Initializes a new instance of the [VCardFullName](../../com.aspose.email/vcardfullname) class with all its parts unset.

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
### getFamilyName() {#getFamilyName--}
```
public final String getFamilyName()
```


Gets the family name of the contact.

**Returns:**
java.lang.String - The surname of the contact, for example "Doe".
### getGivenName() {#getGivenName--}
```
public final String getGivenName()
```


Gets the given name of the contact.

**Returns:**
java.lang.String - The first name of the contact, for example "John".
### getHonorificPostfixes() {#getHonorificPostfixes--}
```
public final String getHonorificPostfixes()
```


Gets the honorific postfixes of the contact.

**Returns:**
java.lang.String - The qualifiers that come after the name, such as "Jr." or "PhD".
### getHonorificPrefixes() {#getHonorificPrefixes--}
```
public final String getHonorificPrefixes()
```


Gets the honorific prefixes of the contact.

**Returns:**
java.lang.String - The titles that come before the name, such as "Mr." or "Dr.".
### getMiddleName() {#getMiddleName--}
```
public final String getMiddleName()
```


Gets the middle name of the contact.

**Returns:**
java.lang.String - The additional name of the contact, or  null  when they have none.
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




### setFamilyName(String value) {#setFamilyName-java.lang.String-}
```
public final void setFamilyName(String value)
```


Sets the family name of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The surname of the contact, for example "Doe". |

### setGivenName(String value) {#setGivenName-java.lang.String-}
```
public final void setGivenName(String value)
```


Sets the given name of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The first name of the contact, for example "John". |

### setHonorificPostfixes(String value) {#setHonorificPostfixes-java.lang.String-}
```
public final void setHonorificPostfixes(String value)
```


Sets the honorific postfixes of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The qualifiers that come after the name, such as "Jr." or "PhD". |

### setHonorificPrefixes(String value) {#setHonorificPrefixes-java.lang.String-}
```
public final void setHonorificPrefixes(String value)
```


Sets the honorific prefixes of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The titles that come before the name, such as "Mr." or "Dr.". |

### setMiddleName(String value) {#setMiddleName-java.lang.String-}
```
public final void setMiddleName(String value)
```


Sets the middle name of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The additional name of the contact, or  null  when they have none. |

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


Returns a string that represents the current object.

**Returns:**
java.lang.String - The given, middle and family names separated by spaces, or  null  when every part of the name is unset.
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

