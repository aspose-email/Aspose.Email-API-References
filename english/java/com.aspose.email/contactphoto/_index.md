---
title: ContactPhoto
second_title: Aspose.Email for Java API Reference
description: Represents a photo image associated with a contact.
type: docs
weight: 124
url: /java/com.aspose.email/contactphoto/
---

**Inheritance:**
java.lang.Object
```
public class ContactPhoto
```

Represents a photo image associated with a contact.

This class stores contact photo data as a byte array along with the image format information. Use [Contact.getPhoto()](../../com.aspose.email/contact\#getPhoto--) to assign a photo to a contact.

The supported image formats are defined by [MapiContactPhotoImageFormat](../../com.aspose.email/mapicontactphotoimageformat), including JPEG, PNG, and other common image formats.

```

 Contact contact = new Contact();
 contact.setGivenName("John");
 contact.setSurname("Doe");

 // Load photo from file
 byte[] photoData = java.nio.file.Files.readAllBytes(java.nio.file.Paths.get("photo.jpg"));
 ContactPhoto photo = new ContactPhoto(photoData, MapiContactPhotoImageFormat.Jpeg);

 // Assign photo to contact
 contact.setPhoto(photo);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [ContactPhoto(byte[] data, int photoImageFormat)](#ContactPhoto-byte---int-) | Initializes a new instance of the [ContactPhoto](../../com.aspose.email/contactphoto) class with the specified image data and format. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getData()](#getData--) | Gets an image data. |
| [getId()](#getId--) | Gets the identification information of the object. |
| [getPhotoImageFormat()](#getPhotoImageFormat--) | Gets a photo type. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ContactPhoto(byte[] data, int photoImageFormat) {#ContactPhoto-byte---int-}
```
public ContactPhoto(byte[] data, int photoImageFormat)
```


Initializes a new instance of the [ContactPhoto](../../com.aspose.email/contactphoto) class with the specified image data and format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The image data of the photo. |
| photoImageFormat | int | The image format of the photo; see [MapiContactPhotoImageFormat](../../com.aspose.email/mapicontactphotoimageformat). |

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


Gets an image data.

**Returns:**
byte[]
### getId() {#getId--}
```
public final ObjectIdentifier getId()
```


Gets the identification information of the object.

**Returns:**
[ObjectIdentifier](../../com.aspose.email/objectidentifier) - An [ObjectIdentifier](../../com.aspose.email/objectidentifier) that identifies this photo.
### getPhotoImageFormat() {#getPhotoImageFormat--}
```
public final int getPhotoImageFormat()
```


Gets a photo type.

**Returns:**
int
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

