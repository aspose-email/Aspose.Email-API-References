---
title: VCardSaveOptions
second_title: Aspose.Email for Java API Reference
description: Represents options for saving a contact to a vCard VCF file.
type: docs
weight: 760
url: /java/com.aspose.email/vcardsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ContactSaveOptions](../../com.aspose.email/contactsaveoptions)
```
public final class VCardSaveOptions extends ContactSaveOptions
```

Represents options for saving a contact to a vCard (VCF) file.

The options decide which version of the format is written and whether the non-standard extended properties are included. Pass an instance to [Contact.save(String, ContactSaveOptions)](../../com.aspose.email/contact\#save-String--ContactSaveOptions-) or to one of the  save  methods of [VCardContact](../../com.aspose.email/vcardcontact).

Use \#getDefault().getDefault() for the usual settings: version 2.1 with the extended properties enabled.

```

 // Save as vCard 3.0 without the extended properties
 VCardSaveOptions saveOptions = new VCardSaveOptions(VCardVersion.V30, false);
 contact.save("john-doe.vcf", saveOptions);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardSaveOptions()](#VCardSaveOptions--) | Initializes a new instance of the [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) class with the default settings. |
| [VCardSaveOptions(int version, boolean useExtensions)](#VCardSaveOptions-int-boolean-) | Initializes a new instance of the [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) class for the specified version. |
| [VCardSaveOptions(int version)](#VCardSaveOptions-int-) | Initializes a new instance of the [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) class for the specified version, with the extended properties enabled. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefault()](#getDefault--) | Gets a new instance of the default save options: vCard version 2.1 with the extended properties enabled. |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | Gets the encoding the contact is written in. |
| [getProductId()](#getProductId--) | Gets the identifier of the product that created the vCard, written to its  PRODID  property. |
| [getSaveFormat()](#getSaveFormat--) | Gets the format this options object saves to. |
| [getUseExtensions()](#getUseExtensions--) | Gets a value indicating whether the extended properties can be used. |
| [getVersion()](#getVersion--) | Gets the vCard version to write. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | Sets the encoding the contact is written in. |
| [setProductId(String value)](#setProductId-java.lang.String-) | Sets the identifier of the product that created the vCard, written to its  PRODID  property. |
| [setUseExtensions(boolean value)](#setUseExtensions-boolean-) | Sets a value indicating whether the extended properties can be used. |
| [setVersion(int value)](#setVersion-int-) | Sets the vCard version to write. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardSaveOptions() {#VCardSaveOptions--}
```
public VCardSaveOptions()
```


Initializes a new instance of the [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) class with the default settings.

The extended properties are enabled. The version is the default of the base class, so set [ContactSaveOptions.getVersion()](../../com.aspose.email/contactsaveoptions\#getVersion--) explicitly to write a particular one.

### VCardSaveOptions(int version, boolean useExtensions) {#VCardSaveOptions-int-boolean-}
```
public VCardSaveOptions(int version, boolean useExtensions)
```


Initializes a new instance of the [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) class for the specified version.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| version | int | The version of the vCard format to write. |
| useExtensions | boolean |  true  to write the extended properties as well;  false  to write only the properties the format defines. |

### VCardSaveOptions(int version) {#VCardSaveOptions-int-}
```
public VCardSaveOptions(int version)
```


Initializes a new instance of the [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) class for the specified version, with the extended properties enabled.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| version | int | The version of the vCard format to write. |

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
### getDefault() {#getDefault--}
```
public static VCardSaveOptions getDefault()
```


Gets a new instance of the default save options: vCard version 2.1 with the extended properties enabled.

Every call returns a new instance, so the options returned here can be changed without affecting any other save operation.

**Returns:**
[VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) - A new [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) instance.
### getPreferredTextEncoding() {#getPreferredTextEncoding--}
```
public final Charset getPreferredTextEncoding()
```


Gets the encoding the contact is written in.

Set this property when a contact holds characters that the default encoding of the chosen vCard version cannot represent.

**Returns:**
java.nio.charset.Charset - The  java.nio.charset.Charset  to use, or  null  to let the save format choose.
### getProductId() {#getProductId--}
```
public final String getProductId()
```


Gets the identifier of the product that created the vCard, written to its  PRODID  property.

**Returns:**
java.lang.String - The product identifier.
### getSaveFormat() {#getSaveFormat--}
```
public final int getSaveFormat()
```


Gets the format this options object saves to.

**Returns:**
int
### getUseExtensions() {#getUseExtensions--}
```
public final boolean getUseExtensions()
```


Gets a value indicating whether the extended properties can be used.

The extended properties are the ones whose names start with X-, such as X-MS-CARDPICTURE. They let a vCard carry details the standard has no property for, at the cost of being understood by fewer applications.

**Returns:**
boolean -  true , the default, to write the extended properties as well;  false  to write only the properties the format defines.
### getVersion() {#getVersion--}
```
public final int getVersion()
```


Gets the vCard version to write. Used only when the contact is saved to vCard.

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




### setPreferredTextEncoding(Charset value) {#setPreferredTextEncoding-java.nio.charset.Charset-}
```
public final void setPreferredTextEncoding(Charset value)
```


Sets the encoding the contact is written in.

Set this property when a contact holds characters that the default encoding of the chosen vCard version cannot represent.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.nio.charset.Charset | The  java.nio.charset.Charset  to use, or  null  to let the save format choose. |

### setProductId(String value) {#setProductId-java.lang.String-}
```
public final void setProductId(String value)
```


Sets the identifier of the product that created the vCard, written to its  PRODID  property.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The product identifier. |

### setUseExtensions(boolean value) {#setUseExtensions-boolean-}
```
public final void setUseExtensions(boolean value)
```


Sets a value indicating whether the extended properties can be used.

The extended properties are the ones whose names start with X-, such as X-MS-CARDPICTURE. They let a vCard carry details the standard has no property for, at the cost of being understood by fewer applications.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  true , the default, to write the extended properties as well;  false  to write only the properties the format defines. |

### setVersion(int value) {#setVersion-int-}
```
public final void setVersion(int value)
```


Sets the vCard version to write. Used only when the contact is saved to vCard.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

