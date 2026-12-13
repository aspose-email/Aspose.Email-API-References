---
title: VCardSecurity
second_title: Aspose.Email for Java API Reference
description: Represents the security properties of a vCard the public key of the contact and how widely the vCard may be shared.
type: docs
weight: 761
url: /java/com.aspose.email/vcardsecurity/
---

**Inheritance:**
java.lang.Object
```
public final class VCardSecurity
```

Represents the security properties of a vCard: the public key of the contact and how widely the vCard may be shared.

This group is reached through [VCardContact.getSecurity()](../../com.aspose.email/vcardcontact\#getSecurity--). It gathers the vCard properties KEY and CLASS. Use \#saveToPEM(String).saveToPEM(String) to write the key out as a certificate file.

```

 VCardContact contact = VCardContact.load("john-doe.vcf");

 if (contact.getSecurity().getKey() != null) {
     contact.getSecurity().saveToPEM("john-doe.pem");
 }
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardSecurity()](#VCardSecurity--) | Initializes a new instance of the [VCardSecurity](../../com.aspose.email/vcardsecurity) class with no key set. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessClass()](#getAccessClass--) | Gets how widely the vCard may be shared. |
| [getClass()](#getClass--) |  |
| [getEncoding()](#getEncoding--) | Gets the encoding the key is stored in. |
| [getKey()](#getKey--) | Gets the public key or authentication certificate of the contact. |
| [getMediaType()](#getMediaType--) | Gets media type of public key. |
| [getType()](#getType--) | Gets the type of the public key. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [saveToPEM(OutputStream stream)](#saveToPEM-java.io.OutputStream-) | Saves the key to a stream in PEM format. |
| [saveToPEM(String path)](#saveToPEM-java.lang.String-) | Saves the key to a file in PEM format. |
| [setAccessClass(String value)](#setAccessClass-java.lang.String-) | Sets how widely the vCard may be shared. |
| [setEncoding(int value)](#setEncoding-int-) | Sets the encoding the key is stored in. |
| [setKey(String value)](#setKey-java.lang.String-) | Sets the public key or authentication certificate of the contact. |
| [setMediaType(String value)](#setMediaType-java.lang.String-) | Sets media type of public key. |
| [setType(String value)](#setType-java.lang.String-) | Sets the type of the public key. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardSecurity() {#VCardSecurity--}
```
public VCardSecurity()
```


Initializes a new instance of the [VCardSecurity](../../com.aspose.email/vcardsecurity) class with no key set.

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
### getAccessClass() {#getAccessClass--}
```
public final String getAccessClass()
```


Gets how widely the vCard may be shared.

**Returns:**
java.lang.String - The value of the vCard CLASS property, such as "PUBLIC", "PRIVATE" or "CONFIDENTIAL".
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEncoding() {#getEncoding--}
```
public final int getEncoding()
```


Gets the encoding the key is stored in.

**Returns:**
int - A [TransferEncoding](../../com.aspose.email/transferencoding) value; the default is  TransferEncoding.Unknown .
### getKey() {#getKey--}
```
public final String getKey()
```


Gets the public key or authentication certificate of the contact.

A key stored in base64 can be written out as a certificate file with \#saveToPEM(String).saveToPEM(String).

**Returns:**
java.lang.String - The key as it is stored in the vCard, in the encoding given by \#getEncoding().getEncoding().
### getMediaType() {#getMediaType--}
```
public final String getMediaType()
```


Gets media type of public key.

**Returns:**
java.lang.String
### getType() {#getType--}
```
public final String getType()
```


Gets the type of the public key.

**Returns:**
java.lang.String - The kind of key the vCard holds, for example "X509" or "PGP".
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




### saveToPEM(OutputStream stream) {#saveToPEM-java.io.OutputStream-}
```
public final void saveToPEM(OutputStream stream)
```


Saves the key to a stream in PEM format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |

### saveToPEM(String path) {#saveToPEM-java.lang.String-}
```
public final void saveToPEM(String path)
```


Saves the key to a file in PEM format.

The key is wrapped in the BEGIN CERTIFICATE and END CERTIFICATE lines that PEM requires.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| path | java.lang.String | The path of the file to create. An existing file is overwritten. |

### setAccessClass(String value) {#setAccessClass-java.lang.String-}
```
public final void setAccessClass(String value)
```


Sets how widely the vCard may be shared.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The value of the vCard CLASS property, such as "PUBLIC", "PRIVATE" or "CONFIDENTIAL". |

### setEncoding(int value) {#setEncoding-int-}
```
public final void setEncoding(int value)
```


Sets the encoding the key is stored in.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [TransferEncoding](../../com.aspose.email/transferencoding) value; the default is  TransferEncoding.Unknown . |

### setKey(String value) {#setKey-java.lang.String-}
```
public final void setKey(String value)
```


Sets the public key or authentication certificate of the contact.

A key stored in base64 can be written out as a certificate file with \#saveToPEM(String).saveToPEM(String).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The key as it is stored in the vCard, in the encoding given by \#getEncoding().getEncoding(). |

### setMediaType(String value) {#setMediaType-java.lang.String-}
```
public final void setMediaType(String value)
```


Sets media type of public key.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setType(String value) {#setType-java.lang.String-}
```
public final void setType(String value)
```


Sets the type of the public key.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The kind of key the vCard holds, for example "X509" or "PGP". |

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

