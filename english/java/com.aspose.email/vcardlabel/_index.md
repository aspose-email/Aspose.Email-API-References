---
title: VCardLabel
second_title: Aspose.Email for Java API Reference
description: Represents the label property of a vCard LABEL a delivery address as formatted text ready to be printed on a mailing label.
type: docs
weight: 754
url: /java/com.aspose.email/vcardlabel/
---

**Inheritance:**
java.lang.Object
```
public final class VCardLabel
```

Represents the label property of a vCard (LABEL): a delivery address as formatted text, ready to be printed on a mailing label.

The labels of a contact are held in [VCardContact.getLabels()](../../com.aspose.email/vcardcontact\#getLabels--). A label carries the same address as a [VCardDeliveryAddress](../../com.aspose.email/vcarddeliveryaddress), but as one block of text rather than split into its parts, so line breaks in \#getAddress().getAddress() are meaningful.

Give the label the same \#getAddressType().getAddressType() as the delivery address it belongs to, so that a reader can pair the two.
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddress()](#getAddress--) | Gets the delivery address as formatted text. |
| [getAddressType()](#getAddressType--) | Gets the kind of the address. |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | Sets the delivery address as formatted text. |
| [setAddressType(int value)](#setAddressType-int-) | Sets the kind of the address. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAddress() {#getAddress--}
```
public final String getAddress()
```


Gets the delivery address as formatted text.

**Returns:**
java.lang.String - The address laid out as it should be printed, with a line break between its lines, or  null  when the label is empty.
### getAddressType() {#getAddressType--}
```
public final int getAddressType()
```


Gets the kind of the address.

**Returns:**
int - A combination of [VCardDeliveryAddressType](../../com.aspose.email/vcarddeliveryaddresstype) values; the default is [VCardDeliveryAddressType.None](../../com.aspose.email/vcarddeliveryaddresstype\#None).
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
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




### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


Sets the delivery address as formatted text.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The address laid out as it should be printed, with a line break between its lines, or  null  when the label is empty. |

### setAddressType(int value) {#setAddressType-int-}
```
public final void setAddressType(int value)
```


Sets the kind of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A combination of [VCardDeliveryAddressType](../../com.aspose.email/vcarddeliveryaddresstype) values; the default is [VCardDeliveryAddressType.None](../../com.aspose.email/vcarddeliveryaddresstype\#None). |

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

