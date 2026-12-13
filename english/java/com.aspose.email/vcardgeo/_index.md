---
title: VCardGeo
second_title: Aspose.Email for Java API Reference
description: Represents the geographical position property of a vCard GEO the coordinates of the contact.
type: docs
weight: 751
url: /java/com.aspose.email/vcardgeo/
---

**Inheritance:**
java.lang.Object
```
public final class VCardGeo
```

Represents the geographical position property of a vCard (GEO): the coordinates of the contact.

The position of a contact is held in [VCardContact.getGeo()](../../com.aspose.email/vcardcontact\#getGeo--). It usually points at the place the address of the contact describes.

```

 VCardGeo geo = new VCardGeo();
 geo.setLatitude(40.7128f);
 geo.setLongitude(-74.0060f);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardGeo()](#VCardGeo--) | Initializes a new instance of the [VCardGeo](../../com.aspose.email/vcardgeo) class with both coordinates set to zero. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getLatitude()](#getLatitude--) | Gets the latitude of the position. |
| [getLongitude()](#getLongitude--) | Gets the longitude of the position. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setLatitude(float value)](#setLatitude-float-) | Sets the latitude of the position. |
| [setLongitude(float value)](#setLongitude-float-) | Sets the longitude of the position. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardGeo() {#VCardGeo--}
```
public VCardGeo()
```


Initializes a new instance of the [VCardGeo](../../com.aspose.email/vcardgeo) class with both coordinates set to zero.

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
### getLatitude() {#getLatitude--}
```
public final float getLatitude()
```


Gets the latitude of the position.

**Returns:**
float - The latitude in degrees, from -90 in the south to 90 in the north.
### getLongitude() {#getLongitude--}
```
public final float getLongitude()
```


Gets the longitude of the position.

**Returns:**
float - The longitude in degrees, from -180 in the west to 180 in the east.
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




### setLatitude(float value) {#setLatitude-float-}
```
public final void setLatitude(float value)
```


Sets the latitude of the position.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The latitude in degrees, from -90 in the south to 90 in the north. |

### setLongitude(float value) {#setLongitude-float-}
```
public final void setLongitude(float value)
```


Sets the longitude of the position.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The longitude in degrees, from -180 in the west to 180 in the east. |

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

