---
title: VCardTelephoneNumber
second_title: Aspose.Email for Java API Reference
description: Represents the telephone number property of a vCard TEL.
type: docs
weight: 764
url: /java/com.aspose.email/vcardtelephonenumber/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.VCardHeaderInfo](../../com.aspose.email/vcardheaderinfo)
```
public final class VCardTelephoneNumber extends VCardHeaderInfo
```

Represents the telephone number property of a vCard (TEL).

The telephone numbers of a contact are held in [VCardContact.getTelephoneNumbers()](../../com.aspose.email/vcardcontact\#getTelephoneNumbers--). Set \#getTelephoneType().getTelephoneType() to say what kind of number it is; the value may combine several kinds.

```

 VCardTelephoneNumber number = new VCardTelephoneNumber();
 number.setTelephoneNumber("+1 555 0100");
 number.setTelephoneType(VCardTelephoneType.CELL | VCardTelephoneType.WORK);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardTelephoneNumber()](#VCardTelephoneNumber--) | Initializes a new instance of the [VCardTelephoneNumber](../../com.aspose.email/vcardtelephonenumber) class with no number and no type. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getParameters()](#getParameters--) | Gets the parameters of the property. |
| [getTelephoneNumber()](#getTelephoneNumber--) | Gets the telephone number. |
| [getTelephoneType()](#getTelephoneType--) | Gets the kind of the telephone number. |
| [getValueLocation()](#getValueLocation--) | Gets whether the value of the property is stored in the vCard or referenced from it. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setTelephoneNumber(String value)](#setTelephoneNumber-java.lang.String-) | Sets the telephone number. |
| [setTelephoneType(int value)](#setTelephoneType-int-) | Sets the kind of the telephone number. |
| [setValueLocation(int value)](#setValueLocation-int-) | Sets whether the value of the property is stored in the vCard or referenced from it. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardTelephoneNumber() {#VCardTelephoneNumber--}
```
public VCardTelephoneNumber()
```


Initializes a new instance of the [VCardTelephoneNumber](../../com.aspose.email/vcardtelephonenumber) class with no number and no type.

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
### getParameters() {#getParameters--}
```
public final List<String> getParameters()
```


Gets the parameters of the property.

The collection has no setter, but its contents can be changed. Use it for the parameters that have no member of their own, such as a language or an encoding.

**Returns:**
java.util.List<java.lang.String> - A list of the parameters as they appear in the vCard file, which is empty for a new property.
### getTelephoneNumber() {#getTelephoneNumber--}
```
public final String getTelephoneNumber()
```


Gets the telephone number.

**Returns:**
java.lang.String - The number as it is dialled, for example "+1 555 0100".
### getTelephoneType() {#getTelephoneType--}
```
public final int getTelephoneType()
```


Gets the kind of the telephone number.

**Returns:**
int - A combination of [VCardTelephoneType](../../com.aspose.email/vcardtelephonetype) values, for example a mobile number that is also the preferred one.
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




### setTelephoneNumber(String value) {#setTelephoneNumber-java.lang.String-}
```
public final void setTelephoneNumber(String value)
```


Sets the telephone number.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The number as it is dialled, for example "+1 555 0100". |

### setTelephoneType(int value) {#setTelephoneType-int-}
```
public final void setTelephoneType(int value)
```


Sets the kind of the telephone number.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A combination of [VCardTelephoneType](../../com.aspose.email/vcardtelephonetype) values, for example a mobile number that is also the preferred one. |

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

