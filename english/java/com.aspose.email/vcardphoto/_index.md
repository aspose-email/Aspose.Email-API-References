---
title: VCardPhoto
second_title: Aspose.Email for Java API Reference
description: Represents the photo property of a vCard a photograph of the contact or the logo of their organization.
type: docs
weight: 758
url: /java/com.aspose.email/vcardphoto/
---

**Inheritance:**
java.lang.Object
```
public final class VCardPhoto
```

Represents the photo property of a vCard: a photograph of the contact, or the logo of their organization.

The photo of a contact is held in [VCardIdentificationInfo.getPhoto()](../../com.aspose.email/vcardidentificationinfo\#getPhoto--) and the logo of its organization in [VCardOrganization.getLogo()](../../com.aspose.email/vcardorganization\#getLogo--).

The image is either embedded in the vCard, in which case it is in \#getData().getData(), or left outside it and pointed at by \#getUri().getUri(). \#getValueLocation().getValueLocation() says which of the two applies.

```

 VCardPhoto photo = new VCardPhoto();
 photo.setPhotoType(VCardPhotoType.JPEG);
 photo.setValueLocation(VCardValueLocation.INLINE);
 photo.setData(java.nio.file.Files.readAllBytes(java.nio.file.Paths.get("john-doe.jpg")));
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardPhoto()](#VCardPhoto--) | Initializes a new instance of the [VCardPhoto](../../com.aspose.email/vcardphoto) class with no image. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | Gets the image data embedded in the vCard. |
| [getPhotoType()](#getPhotoType--) | Gets the image format of the photo. |
| [getUri()](#getUri--) | Gets the address the image is stored at. |
| [getValueLocation()](#getValueLocation--) | Gets whether the image is stored in the vCard or referenced from it. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setData(byte[] value)](#setData-byte---) | Sets the image data embedded in the vCard. |
| [setPhotoType(int value)](#setPhotoType-int-) | Sets the image format of the photo. |
| [setUri(String value)](#setUri-java.lang.String-) | Sets the address the image is stored at. |
| [setValueLocation(int value)](#setValueLocation-int-) | Sets whether the image is stored in the vCard or referenced from it. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardPhoto() {#VCardPhoto--}
```
public VCardPhoto()
```


Initializes a new instance of the [VCardPhoto](../../com.aspose.email/vcardphoto) class with no image.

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
### getData() {#getData--}
```
public final byte[] getData()
```


Gets the image data embedded in the vCard.

**Returns:**
byte[] - The bytes of the image, or  null  when \#getValueLocation().getValueLocation() is not [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the image is at \#getUri().getUri().
### getPhotoType() {#getPhotoType--}
```
public final int getPhotoType()
```


Gets the image format of the photo.

**Returns:**
int - A [VCardPhotoType](../../com.aspose.email/vcardphototype) value, such as [VCardPhotoType.JPEG](../../com.aspose.email/vcardphototype\#JPEG).
### getUri() {#getUri--}
```
public final String getUri()
```


Gets the address the image is stored at.

**Returns:**
java.lang.String - The URI of the image, or  null  when \#getValueLocation().getValueLocation() is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the image is in \#getData().getData().
### getValueLocation() {#getValueLocation--}
```
public final int getValueLocation()
```


Gets whether the image is stored in the vCard or referenced from it.

**Returns:**
int - A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value: [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE) when the image is in \#getData().getData(), otherwise the kind of reference \#getUri().getUri() holds.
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




### setData(byte[] value) {#setData-byte---}
```
public final void setData(byte[] value)
```


Sets the image data embedded in the vCard.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | The bytes of the image, or  null  when \#getValueLocation().getValueLocation() is not [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the image is at \#getUri().getUri(). |

### setPhotoType(int value) {#setPhotoType-int-}
```
public final void setPhotoType(int value)
```


Sets the image format of the photo.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [VCardPhotoType](../../com.aspose.email/vcardphototype) value, such as [VCardPhotoType.JPEG](../../com.aspose.email/vcardphototype\#JPEG). |

### setUri(String value) {#setUri-java.lang.String-}
```
public final void setUri(String value)
```


Sets the address the image is stored at.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The URI of the image, or  null  when \#getValueLocation().getValueLocation() is [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE), in which case the image is in \#getData().getData(). |

### setValueLocation(int value) {#setValueLocation-int-}
```
public final void setValueLocation(int value)
```


Sets whether the image is stored in the vCard or referenced from it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [VCardValueLocation](../../com.aspose.email/vcardvaluelocation) value: [VCardValueLocation.INLINE](../../com.aspose.email/vcardvaluelocation\#INLINE) when the image is in \#getData().getData(), otherwise the kind of reference \#getUri().getUri() holds. |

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

