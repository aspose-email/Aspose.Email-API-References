---
title: VCardDeliveryAddress
second_title: Aspose.Email for Java API Reference
description: Represents the delivery address property of a vCard ADR split into its parts.
type: docs
weight: 743
url: /java/com.aspose.email/vcarddeliveryaddress/
---

**Inheritance:**
java.lang.Object
```
public final class VCardDeliveryAddress
```

Represents the delivery address property of a vCard (ADR), split into its parts.

The addresses of a contact are held in [VCardContact.getDeliveryAddresses()](../../com.aspose.email/vcardcontact\#getDeliveryAddresses--). Set \#getAddressType().getAddressType() to say what kind of address it is; the value may combine several kinds.

For the same address as a single block of text, ready to be printed on a label, see [VCardLabel](../../com.aspose.email/vcardlabel).

```

 VCardDeliveryAddress address = new VCardDeliveryAddress();
 address.setStreet("123 Main Street");
 address.setLocality("New York");
 address.setRegion("NY");
 address.setPostalCode("10001");
 address.setCountryName("United States of America");
 address.setAddressType(VCardDeliveryAddressType.WORK | VCardDeliveryAddressType.POSTAL);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardDeliveryAddress()](#VCardDeliveryAddress--) | Initializes a new instance of the [VCardDeliveryAddress](../../com.aspose.email/vcarddeliveryaddress) class with all its parts unset. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddressType()](#getAddressType--) | Gets the kind of the address. |
| [getClass()](#getClass--) |  |
| [getCountryName()](#getCountryName--) | Gets the country of the address. |
| [getExtendedAddress()](#getExtendedAddress--) | Gets the extended part of the address. |
| [getLocality()](#getLocality--) | Gets the city or town of the address. |
| [getPoBox()](#getPoBox--) | Gets the post office box of the address. |
| [getPostalCode()](#getPostalCode--) | Gets the postal code of the address. |
| [getRegion()](#getRegion--) | Gets the state, province or region of the address. |
| [getStreet()](#getStreet--) | Gets the street of the address. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddressType(int value)](#setAddressType-int-) | Sets the kind of the address. |
| [setCountryName(String value)](#setCountryName-java.lang.String-) | Sets the country of the address. |
| [setExtendedAddress(String value)](#setExtendedAddress-java.lang.String-) | Sets the extended part of the address. |
| [setLocality(String value)](#setLocality-java.lang.String-) | Sets the city or town of the address. |
| [setPoBox(String value)](#setPoBox-java.lang.String-) | Sets the post office box of the address. |
| [setPostalCode(String value)](#setPostalCode-java.lang.String-) | Sets the postal code of the address. |
| [setRegion(String value)](#setRegion-java.lang.String-) | Sets the state, province or region of the address. |
| [setStreet(String value)](#setStreet-java.lang.String-) | Sets the street of the address. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardDeliveryAddress() {#VCardDeliveryAddress--}
```
public VCardDeliveryAddress()
```


Initializes a new instance of the [VCardDeliveryAddress](../../com.aspose.email/vcarddeliveryaddress) class with all its parts unset.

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
### getAddressType() {#getAddressType--}
```
public final int getAddressType()
```


Gets the kind of the address.

**Returns:**
int - A combination of [VCardDeliveryAddressType](../../com.aspose.email/vcarddeliveryaddresstype) values, for example a home address that is also the preferred one.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCountryName() {#getCountryName--}
```
public final String getCountryName()
```


Gets the country of the address.

**Returns:**
java.lang.String - The name of the country, for example "United States of America".
### getExtendedAddress() {#getExtendedAddress--}
```
public final String getExtendedAddress()
```


Gets the extended part of the address.

**Returns:**
java.lang.String - The part that comes in addition to the street, such as a flat, suite or floor number.
### getLocality() {#getLocality--}
```
public final String getLocality()
```


Gets the city or town of the address.

**Returns:**
java.lang.String - The name of the locality, for example "New York".
### getPoBox() {#getPoBox--}
```
public final String getPoBox()
```


Gets the post office box of the address.

**Returns:**
java.lang.String - The post office box number, for example "PO Box 1234".
### getPostalCode() {#getPostalCode--}
```
public final String getPostalCode()
```


Gets the postal code of the address.

**Returns:**
java.lang.String - The postal or ZIP code, for example "10001".
### getRegion() {#getRegion--}
```
public final String getRegion()
```


Gets the state, province or region of the address.

**Returns:**
java.lang.String - The name or code of the region, for example "NY".
### getStreet() {#getStreet--}
```
public final String getStreet()
```


Gets the street of the address.

**Returns:**
java.lang.String - The street name and house number, for example "123 Main Street".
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




### setAddressType(int value) {#setAddressType-int-}
```
public final void setAddressType(int value)
```


Sets the kind of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A combination of [VCardDeliveryAddressType](../../com.aspose.email/vcarddeliveryaddresstype) values, for example a home address that is also the preferred one. |

### setCountryName(String value) {#setCountryName-java.lang.String-}
```
public final void setCountryName(String value)
```


Sets the country of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the country, for example "United States of America". |

### setExtendedAddress(String value) {#setExtendedAddress-java.lang.String-}
```
public final void setExtendedAddress(String value)
```


Sets the extended part of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The part that comes in addition to the street, such as a flat, suite or floor number. |

### setLocality(String value) {#setLocality-java.lang.String-}
```
public final void setLocality(String value)
```


Sets the city or town of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the locality, for example "New York". |

### setPoBox(String value) {#setPoBox-java.lang.String-}
```
public final void setPoBox(String value)
```


Sets the post office box of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The post office box number, for example "PO Box 1234". |

### setPostalCode(String value) {#setPostalCode-java.lang.String-}
```
public final void setPostalCode(String value)
```


Sets the postal code of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The postal or ZIP code, for example "10001". |

### setRegion(String value) {#setRegion-java.lang.String-}
```
public final void setRegion(String value)
```


Sets the state, province or region of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name or code of the region, for example "NY". |

### setStreet(String value) {#setStreet-java.lang.String-}
```
public final void setStreet(String value)
```


Sets the street of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The street name and house number, for example "123 Main Street". |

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

