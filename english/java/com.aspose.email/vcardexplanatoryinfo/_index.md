---
title: VCardExplanatoryInfo
second_title: Aspose.Email for Java API Reference
description: Represents the explanatory properties of a vCard the notes and categories that describe the contact the websites and sound that belong to it and the bookkeeping details of the vCard itself.
type: docs
weight: 749
url: /java/com.aspose.email/vcardexplanatoryinfo/
---

**Inheritance:**
java.lang.Object
```
public final class VCardExplanatoryInfo
```

Represents the explanatory properties of a vCard: the notes and categories that describe the contact, the websites and sound that belong to it, and the bookkeeping details of the vCard itself.

This group is reached through [VCardContact.getExplanatoryInfo()](../../com.aspose.email/vcardcontact\#getExplanatoryInfo--). It gathers the vCard properties CATEGORIES, NOTE, PRODID, REV, SORT-STRING, SOUND, UID, FBURL, URL and VERSION.

```

 VCardContact contact = VCardContact.load("john-doe.vcf");

 System.out.println(contact.getExplanatoryInfo().getVersion());
 System.out.println(contact.getExplanatoryInfo().getNote());
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardExplanatoryInfo()](#VCardExplanatoryInfo--) | Initializes a new instance of the [VCardExplanatoryInfo](../../com.aspose.email/vcardexplanatoryinfo) class with empty category and URL collections. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCategories()](#getCategories--) | Gets the categories the contact belongs to. |
| [getClass()](#getClass--) |  |
| [getFbUrl()](#getFbUrl--) | Gets the address from which the free/busy information of the contact can be read. |
| [getNote()](#getNote--) | Gets free-text remarks about the contact. |
| [getProdId()](#getProdId--) | Gets the identifier of the product that created the vCard. |
| [getRevision()](#getRevision--) | Gets the time the vCard was last revised. |
| [getSortString()](#getSortString--) | Gets the string to sort the contact by. |
| [getSound()](#getSound--) | Gets the sound of the vCard, which usually holds the pronunciation of the name of the contact. |
| [getUid()](#getUid--) | Gets the globally unique identifier of the contact. |
| [getUrls()](#getUrls--) | Gets the addresses of the websites of the contact. |
| [getVersion()](#getVersion--) | Gets the version of the vCard format the contact was read from. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCategories(System.Collections.Specialized.StringCollection value)](#setCategories-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Sets the categories the contact belongs to. |
| [setFbUrl(String value)](#setFbUrl-java.lang.String-) | Sets the address from which the free/busy information of the contact can be read. |
| [setNote(String value)](#setNote-java.lang.String-) | Sets free-text remarks about the contact. |
| [setProdId(String value)](#setProdId-java.lang.String-) | Sets the identifier of the product that created the vCard. |
| [setRevision(Date value)](#setRevision-java.util.Date-) | Sets the time the vCard was last revised. |
| [setSortString(String value)](#setSortString-java.lang.String-) | Sets the string to sort the contact by. |
| [setSound(VCardSound value)](#setSound-com.aspose.email.VCardSound-) | Sets the sound of the vCard, which usually holds the pronunciation of the name of the contact. |
| [setUid(String value)](#setUid-java.lang.String-) | Sets the globally unique identifier of the contact. |
| [setUrls(VCardUrlCollection value)](#setUrls-com.aspose.email.VCardUrlCollection-) | Sets the addresses of the websites of the contact. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardExplanatoryInfo() {#VCardExplanatoryInfo--}
```
public VCardExplanatoryInfo()
```


Initializes a new instance of the [VCardExplanatoryInfo](../../com.aspose.email/vcardexplanatoryinfo) class with empty category and URL collections.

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
### getCategories() {#getCategories--}
```
public final System.Collections.Specialized.StringCollection getCategories()
```


Gets the categories the contact belongs to.

This is the vCard CATEGORIES property. Use it to group contacts, for example by "Customers" or "Colleagues".

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection - A collection of category names, which is empty when none is set.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFbUrl() {#getFbUrl--}
```
public final String getFbUrl()
```


Gets the address from which the free/busy information of the contact can be read.

A scheduling application reads the calendar at this address to find out when the contact is available.

**Returns:**
java.lang.String - The value of the vCard FBURL property.
### getNote() {#getNote--}
```
public final String getNote()
```


Gets free-text remarks about the contact.

**Returns:**
java.lang.String - The text of the note, written to the vCard NOTE property.
### getProdId() {#getProdId--}
```
public final String getProdId()
```


Gets the identifier of the product that created the vCard.

**Returns:**
java.lang.String - The value of the vCard PRODID property, which names the application that wrote the file.
### getRevision() {#getRevision--}
```
public final Date getRevision()
```


Gets the time the vCard was last revised.

Update this value whenever the contact changes, so that a reader can tell which of two copies of the same vCard is the more recent one.

**Returns:**
java.util.Date - The date and time of the last change, written to the vCard REV property.
### getSortString() {#getSortString--}
```
public final String getSortString()
```


Gets the string to sort the contact by.

Use this property for a name whose sort order does not follow from its spelling, which is common for names that carry a prefix.

**Returns:**
java.lang.String - The value of the vCard SORT-STRING property, for example "Doe" for a contact named "Dr. John Doe".
### getSound() {#getSound--}
```
public final VCardSound getSound()
```


Gets the sound of the vCard, which usually holds the pronunciation of the name of the contact.

**Returns:**
[VCardSound](../../com.aspose.email/vcardsound) - A [VCardSound](../../com.aspose.email/vcardsound) with the audio, or  null  when the vCard carries none.
### getUid() {#getUid--}
```
public final String getUid()
```


Gets the globally unique identifier of the contact.

All copies of the same contact share this identifier, which is how an updated vCard is matched to the contact it replaces.

**Returns:**
java.lang.String - The value of the vCard UID property.
### getUrls() {#getUrls--}
```
public final VCardUrlCollection getUrls()
```


Gets the addresses of the websites of the contact.

Each entry carries a [VCardUrlType](../../com.aspose.email/vcardurltype) that says what kind of site it points at.

**Returns:**
[VCardUrlCollection](../../com.aspose.email/vcardurlcollection) - A [VCardUrlCollection](../../com.aspose.email/vcardurlcollection), which is empty when the vCard carries no URL.
### getVersion() {#getVersion--}
```
public final String getVersion()
```


Gets the version of the vCard format the contact was read from.

This property is read-only. To choose the version a contact is written in, use [VCardSaveOptions.VCardSaveOptions(int)](../../com.aspose.email/vcardsaveoptions\#VCardSaveOptions-int-).

**Returns:**
java.lang.String - The value of the vCard VERSION property, for example "2.1".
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




### setCategories(System.Collections.Specialized.StringCollection value) {#setCategories-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setCategories(System.Collections.Specialized.StringCollection value)
```


Sets the categories the contact belongs to.

This is the vCard CATEGORIES property. Use it to group contacts, for example by "Customers" or "Colleagues".

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection | A collection of category names, which is empty when none is set. |

### setFbUrl(String value) {#setFbUrl-java.lang.String-}
```
public final void setFbUrl(String value)
```


Sets the address from which the free/busy information of the contact can be read.

A scheduling application reads the calendar at this address to find out when the contact is available.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The value of the vCard FBURL property. |

### setNote(String value) {#setNote-java.lang.String-}
```
public final void setNote(String value)
```


Sets free-text remarks about the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The text of the note, written to the vCard NOTE property. |

### setProdId(String value) {#setProdId-java.lang.String-}
```
public final void setProdId(String value)
```


Sets the identifier of the product that created the vCard.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The value of the vCard PRODID property, which names the application that wrote the file. |

### setRevision(Date value) {#setRevision-java.util.Date-}
```
public final void setRevision(Date value)
```


Sets the time the vCard was last revised.

Update this value whenever the contact changes, so that a reader can tell which of two copies of the same vCard is the more recent one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.Date | The date and time of the last change, written to the vCard REV property. |

### setSortString(String value) {#setSortString-java.lang.String-}
```
public final void setSortString(String value)
```


Sets the string to sort the contact by.

Use this property for a name whose sort order does not follow from its spelling, which is common for names that carry a prefix.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The value of the vCard SORT-STRING property, for example "Doe" for a contact named "Dr. John Doe". |

### setSound(VCardSound value) {#setSound-com.aspose.email.VCardSound-}
```
public final void setSound(VCardSound value)
```


Sets the sound of the vCard, which usually holds the pronunciation of the name of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardSound](../../com.aspose.email/vcardsound) | A [VCardSound](../../com.aspose.email/vcardsound) with the audio, or  null  when the vCard carries none. |

### setUid(String value) {#setUid-java.lang.String-}
```
public final void setUid(String value)
```


Sets the globally unique identifier of the contact.

All copies of the same contact share this identifier, which is how an updated vCard is matched to the contact it replaces.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The value of the vCard UID property. |

### setUrls(VCardUrlCollection value) {#setUrls-com.aspose.email.VCardUrlCollection-}
```
public final void setUrls(VCardUrlCollection value)
```


Sets the addresses of the websites of the contact.

Each entry carries a [VCardUrlType](../../com.aspose.email/vcardurltype) that says what kind of site it points at.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardUrlCollection](../../com.aspose.email/vcardurlcollection) | A [VCardUrlCollection](../../com.aspose.email/vcardurlcollection), which is empty when the vCard carries no URL. |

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

