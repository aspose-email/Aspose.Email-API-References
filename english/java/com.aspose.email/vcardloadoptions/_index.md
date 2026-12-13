---
title: VCardLoadOptions
second_title: Aspose.Email for Java API Reference
description: Represents additional options for loading a .
type: docs
weight: 756
url: /java/com.aspose.email/vcardloadoptions/
---

**Inheritance:**
java.lang.Object
```
public class VCardLoadOptions
```

Represents additional options for loading a [VCardContact](../../com.aspose.email/vcardcontact).

Pass an instance of this class to one of the  load  methods of [VCardContact](../../com.aspose.email/vcardcontact). At present the only setting is \#getPreferredEncoding().getPreferredEncoding(), which is needed for files that hold non-ASCII text without saying which encoding they use.

```

 VCardLoadOptions loadOptions = new VCardLoadOptions();
 loadOptions.setPreferredEncoding(java.nio.charset.StandardCharsets.UTF_8);

 VCardContact contact = VCardContact.load("john-doe.vcf", loadOptions);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardLoadOptions()](#VCardLoadOptions--) |  |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getPreferredEncoding()](#getPreferredEncoding--) | Gets the encoding to read the vCard file in. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setPreferredEncoding(Charset value)](#setPreferredEncoding-java.nio.charset.Charset-) | Sets the encoding to read the vCard file in. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardLoadOptions() {#VCardLoadOptions--}
```
public VCardLoadOptions()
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
### getPreferredEncoding() {#getPreferredEncoding--}
```
public final Charset getPreferredEncoding()
```


Gets the encoding to read the vCard file in.

Set this property for a file whose text is not ASCII and that carries no encoding of its own, which is common in vCard 2.1 files written by older applications.

**Returns:**
java.nio.charset.Charset - The  java.nio.charset.Charset  to use, or  null  to let the loader work the encoding out from the file.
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




### setPreferredEncoding(Charset value) {#setPreferredEncoding-java.nio.charset.Charset-}
```
public final void setPreferredEncoding(Charset value)
```


Sets the encoding to read the vCard file in.

Set this property for a file whose text is not ASCII and that carries no encoding of its own, which is common in vCard 2.1 files written by older applications.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.nio.charset.Charset | The  java.nio.charset.Charset  to use, or  null  to let the loader work the encoding out from the file. |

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

