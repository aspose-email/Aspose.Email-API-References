---
title: VCardHeaderInfo
second_title: Aspose.Email for Java API Reference
description: Represents the base class for vCard properties holding the parameters every property may carry.
type: docs
weight: 752
url: /java/com.aspose.email/vcardheaderinfo/
---

**Inheritance:**
java.lang.Object
```
public class VCardHeaderInfo
```

Represents the base class for vCard properties, holding the parameters every property may carry.

Do not instantiate this class directly; use one of the derived classes, such as [VCardEmail](../../com.aspose.email/vcardemail) or [VCardTelephoneNumber](../../com.aspose.email/vcardtelephonenumber).
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardHeaderInfo()](#VCardHeaderInfo--) |  |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getParameters()](#getParameters--) | Gets the parameters of the property. |
| [getValueLocation()](#getValueLocation--) | Gets whether the value of the property is stored in the vCard or referenced from it. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setValueLocation(int value)](#setValueLocation-int-) | Sets whether the value of the property is stored in the vCard or referenced from it. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardHeaderInfo() {#VCardHeaderInfo--}
```
public VCardHeaderInfo()
```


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

