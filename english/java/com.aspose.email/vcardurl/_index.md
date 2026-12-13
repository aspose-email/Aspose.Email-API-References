---
title: VCardUrl
second_title: Aspose.Email for Java API Reference
description: Represents the URL property of a vCard an address of a website that belongs to the contact.
type: docs
weight: 767
url: /java/com.aspose.email/vcardurl/
---

**Inheritance:**
java.lang.Object
```
public final class VCardUrl
```

Represents the URL property of a vCard: an address of a website that belongs to the contact.

The URLs of a contact are held in [VCardExplanatoryInfo.getUrls()](../../com.aspose.email/vcardexplanatoryinfo\#getUrls--). Set \#getUrlType().getUrlType() to say what kind of site the address points at.

```

 VCardUrl url = new VCardUrl();
 url.setUrl("https://www.company.com");
 url.setUrlType(VCardUrlType.WORK);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardUrl()](#VCardUrl--) | Initializes a new instance of the [VCardUrl](../../com.aspose.email/vcardurl) class with no type and no address. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getUrl()](#getUrl--) | Gets the address of the website. |
| [getUrlType()](#getUrlType--) | Gets the kind of website the address points at. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setUrl(String value)](#setUrl-java.lang.String-) | Sets the address of the website. |
| [setUrlType(int value)](#setUrlType-int-) | Sets the kind of website the address points at. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardUrl() {#VCardUrl--}
```
public VCardUrl()
```


Initializes a new instance of the [VCardUrl](../../com.aspose.email/vcardurl) class with no type and no address.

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
### getUrl() {#getUrl--}
```
public final String getUrl()
```


Gets the address of the website.

**Returns:**
java.lang.String - The URL of the site, for example "https://www.example.com".
### getUrlType() {#getUrlType--}
```
public final int getUrlType()
```


Gets the kind of website the address points at.

**Returns:**
int - A [VCardUrlType](../../com.aspose.email/vcardurltype) value; the default is [VCardUrlType.None](../../com.aspose.email/vcardurltype\#None).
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




### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Sets the address of the website.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The URL of the site, for example "https://www.example.com". |

### setUrlType(int value) {#setUrlType-int-}
```
public final void setUrlType(int value)
```


Sets the kind of website the address points at.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A [VCardUrlType](../../com.aspose.email/vcardurltype) value; the default is [VCardUrlType.None](../../com.aspose.email/vcardurltype\#None). |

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

