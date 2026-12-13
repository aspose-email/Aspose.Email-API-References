---
title: VCardContact
second_title: Aspose.Email for Java API Reference
description: Represents a contact read from or written to a vCard VCF file with its properties kept in the groups the vCard format defines.
type: docs
weight: 742
url: /java/com.aspose.email/vcardcontact/
---

**Inheritance:**
java.lang.Object
```
public final class VCardContact
```

Represents a contact read from, or written to, a vCard (VCF) file, with its properties kept in the groups the vCard format defines.

Unlike [Contact](../../com.aspose.email/contact), which offers one flat set of properties, this class mirrors the structure of the file: the names and photograph are in \#getIdentificationInfo().getIdentificationInfo(), the employer in \#getOrganization().getOrganization(), the notes and websites in \#getExplanatoryInfo().getExplanatoryInfo(), and the public key in \#getSecurity().getSecurity(). Use it when the vCard properties themselves matter; use [Contact](../../com.aspose.email/contact) for everyday work with contact details.

Read a file with \#load(String).load(String), or with \#loadAsMultiple(String).loadAsMultiple(String) for a file that holds several contacts \\u2014 \#isMultiContacts(String).isMultiContacts(String) says which of the two to use. Write a contact back with \#save(String, ContactSaveOptions).save(String, ContactSaveOptions), passing [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) to choose the version.

This example reads a vCard, changes a detail and saves it as vCard 3.0.

```

 VCardContact contact = VCardContact.load("john-doe.vcf");

 System.out.println(contact.getIdentificationInfo().getDisplayName());
 contact.getOrganization().setTitle("Senior Software Developer");

 contact.save("john-doe-v3.vcf", new VCardSaveOptions(VCardVersion.V30));
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [VCardContact()](#VCardContact--) | Initializes a new, empty instance of the [VCardContact](../../com.aspose.email/vcardcontact) class. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeliveryAddresses()](#getDeliveryAddresses--) | Gets the delivery addresses of the contact. |
| [getEmails()](#getEmails--) | Gets the email addresses of the contact. |
| [getExplanatoryInfo()](#getExplanatoryInfo--) | Gets the explanatory properties of the contact. |
| [getExtendedProperties()](#getExtendedProperties--) | Gets the properties that the vCard format does not define. |
| [getGeo()](#getGeo--) | Gets the geographical position of the contact. |
| [getIdentificationInfo()](#getIdentificationInfo--) | Gets the identification properties of the contact. |
| [getLabels()](#getLabels--) | Gets the delivery addresses of the contact as formatted text. |
| [getMailer()](#getMailer--) | Gets the email program the contact uses. |
| [getOrganization()](#getOrganization--) | Gets the organization properties of the contact. |
| [getSecurity()](#getSecurity--) | Gets the security properties of the contact. |
| [getTelephoneNumbers()](#getTelephoneNumbers--) | Gets the telephone numbers of the contact. |
| [getTimeZone()](#getTimeZone--) | Gets the time zone the contact lives in. |
| [hashCode()](#hashCode--) |  |
| [isMultiContacts(InputStream stream)](#isMultiContacts-java.io.InputStream-) | Checks whether the specified stream holds more than one contact. |
| [isMultiContacts(String filePath)](#isMultiContacts-java.lang.String-) | Checks whether the specified file holds more than one contact. |
| [load(InputStream stream)](#load-java.io.InputStream-) | Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified stream containing a vCard. |
| [load(InputStream stream, VCardLoadOptions options)](#load-java.io.InputStream-com.aspose.email.VCardLoadOptions-) | Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified stream containing a vCard. |
| [load(String filePath)](#load-java.lang.String-) | Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified vCard file. |
| [load(String filePath, VCardLoadOptions options)](#load-java.lang.String-com.aspose.email.VCardLoadOptions-) | Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified vCard file. |
| [loadAsMultiple(InputStream stream)](#loadAsMultiple-java.io.InputStream-) | Reads every contact of a stream that holds several of them. |
| [loadAsMultiple(InputStream stream, VCardLoadOptions options)](#loadAsMultiple-java.io.InputStream-com.aspose.email.VCardLoadOptions-) | Reads every contact of a stream that holds several of them, with the specified options. |
| [loadAsMultiple(String filePath)](#loadAsMultiple-java.lang.String-) | Reads every contact of a vCard file that holds several of them. |
| [loadAsMultiple(String filePath, VCardLoadOptions options)](#loadAsMultiple-java.lang.String-com.aspose.email.VCardLoadOptions-) | Reads every contact of a vCard file that holds several of them, with the specified options. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the given stream in vCard format. |
| [save(OutputStream stream, ContactSaveOptions saveOptions)](#save-java.io.OutputStream-com.aspose.email.ContactSaveOptions-) | Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the given stream using the specified save options. |
| [save(OutputStream stream, int saveFormat)](#save-java.io.OutputStream-int-) | Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the given stream in the specified format, using the default options. |
| [save(String filePath)](#save-java.lang.String-) | Saves this [VCardContact](../../com.aspose.email/vcardcontact) to a vCard file with the default options. |
| [save(String filePath, ContactSaveOptions saveOptions)](#save-java.lang.String-com.aspose.email.ContactSaveOptions-) | Saves this [VCardContact](../../com.aspose.email/vcardcontact) to a file using the specified save options. |
| [save(String filePath, int saveFormat)](#save-java.lang.String-int-) | Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the specified file in the given format, using the default options. |
| [setDeliveryAddresses(VCardDeliveryAddressCollection value)](#setDeliveryAddresses-com.aspose.email.VCardDeliveryAddressCollection-) | Sets the delivery addresses of the contact. |
| [setEmails(VCardEmailCollection value)](#setEmails-com.aspose.email.VCardEmailCollection-) | Sets the email addresses of the contact. |
| [setExplanatoryInfo(VCardExplanatoryInfo value)](#setExplanatoryInfo-com.aspose.email.VCardExplanatoryInfo-) | Sets the explanatory properties of the contact. |
| [setExtendedProperties(System.Collections.Specialized.StringCollection value)](#setExtendedProperties-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Sets the properties that the vCard format does not define. |
| [setGeo(VCardGeo value)](#setGeo-com.aspose.email.VCardGeo-) | Sets the geographical position of the contact. |
| [setIdentificationInfo(VCardIdentificationInfo value)](#setIdentificationInfo-com.aspose.email.VCardIdentificationInfo-) | Sets the identification properties of the contact. |
| [setLabels(VCardLabelCollection value)](#setLabels-com.aspose.email.VCardLabelCollection-) | Sets the delivery addresses of the contact as formatted text. |
| [setMailer(String value)](#setMailer-java.lang.String-) | Sets the email program the contact uses. |
| [setOrganization(VCardOrganization value)](#setOrganization-com.aspose.email.VCardOrganization-) | Sets the organization properties of the contact. |
| [setSecurity(VCardSecurity value)](#setSecurity-com.aspose.email.VCardSecurity-) | Sets the security properties of the contact. |
| [setTelephoneNumbers(VCardTelephoneNumberCollection value)](#setTelephoneNumbers-com.aspose.email.VCardTelephoneNumberCollection-) | Sets the telephone numbers of the contact. |
| [setTimeZone(String value)](#setTimeZone-java.lang.String-) | Sets the time zone the contact lives in. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardContact() {#VCardContact--}
```
public VCardContact()
```


Initializes a new, empty instance of the [VCardContact](../../com.aspose.email/vcardcontact) class.

Every group of properties is created along with the contact, so \#getIdentificationInfo().getIdentificationInfo() and its siblings can be filled in straight away.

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
### getDeliveryAddresses() {#getDeliveryAddresses--}
```
public final VCardDeliveryAddressCollection getDeliveryAddresses()
```


Gets the delivery addresses of the contact.

Each address is split into its parts. For the same addresses as formatted text, see \#getLabels().getLabels().

**Returns:**
[VCardDeliveryAddressCollection](../../com.aspose.email/vcarddeliveryaddresscollection) - A [VCardDeliveryAddressCollection](../../com.aspose.email/vcarddeliveryaddresscollection), which is empty for a new contact.
### getEmails() {#getEmails--}
```
public final VCardEmailCollection getEmails()
```


Gets the email addresses of the contact.

**Returns:**
[VCardEmailCollection](../../com.aspose.email/vcardemailcollection) - A [VCardEmailCollection](../../com.aspose.email/vcardemailcollection), which is empty for a new contact.
### getExplanatoryInfo() {#getExplanatoryInfo--}
```
public final VCardExplanatoryInfo getExplanatoryInfo()
```


Gets the explanatory properties of the contact.

**Returns:**
[VCardExplanatoryInfo](../../com.aspose.email/vcardexplanatoryinfo) - A [VCardExplanatoryInfo](../../com.aspose.email/vcardexplanatoryinfo) with the notes, categories, websites, sound and the details of the vCard itself.
### getExtendedProperties() {#getExtendedProperties--}
```
public final System.Collections.Specialized.StringCollection getExtendedProperties()
```


Gets the properties that the vCard format does not define.

Set [VCardSaveOptions.getUseExtensions()](../../com.aspose.email/vcardsaveoptions\#getUseExtensions--) to  false  to leave these properties out when the contact is saved.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection - A collection of the property lines whose names start with X-, as they appear in the file.
### getGeo() {#getGeo--}
```
public final VCardGeo getGeo()
```


Gets the geographical position of the contact.

**Returns:**
[VCardGeo](../../com.aspose.email/vcardgeo) - A [VCardGeo](../../com.aspose.email/vcardgeo) with the coordinates, or  null  when the vCard carries none.
### getIdentificationInfo() {#getIdentificationInfo--}
```
public final VCardIdentificationInfo getIdentificationInfo()
```


Gets the identification properties of the contact.

**Returns:**
[VCardIdentificationInfo](../../com.aspose.email/vcardidentificationinfo) - A [VCardIdentificationInfo](../../com.aspose.email/vcardidentificationinfo) with the names, nickname, photograph and personal dates.
### getLabels() {#getLabels--}
```
public final VCardLabelCollection getLabels()
```


Gets the delivery addresses of the contact as formatted text.

A label holds an address ready to be printed on an envelope. The same addresses split into their parts are in \#getDeliveryAddresses().getDeliveryAddresses().

**Returns:**
[VCardLabelCollection](../../com.aspose.email/vcardlabelcollection) - A [VCardLabelCollection](../../com.aspose.email/vcardlabelcollection), which is empty for a new contact.
### getMailer() {#getMailer--}
```
public final String getMailer()
```


Gets the email program the contact uses.

A sender can use this value to avoid the features that the program of the recipient does not support.

**Returns:**
java.lang.String - The value of the vCard MAILER property, for example "Microsoft Outlook".
### getOrganization() {#getOrganization--}
```
public final VCardOrganization getOrganization()
```


Gets the organization properties of the contact.

**Returns:**
[VCardOrganization](../../com.aspose.email/vcardorganization) - A [VCardOrganization](../../com.aspose.email/vcardorganization) with the employer, the job title, the logo and the agent.
### getSecurity() {#getSecurity--}
```
public final VCardSecurity getSecurity()
```


Gets the security properties of the contact.

**Returns:**
[VCardSecurity](../../com.aspose.email/vcardsecurity) - A [VCardSecurity](../../com.aspose.email/vcardsecurity) with the public key of the contact and its access class.
### getTelephoneNumbers() {#getTelephoneNumbers--}
```
public final VCardTelephoneNumberCollection getTelephoneNumbers()
```


Gets the telephone numbers of the contact.

**Returns:**
[VCardTelephoneNumberCollection](../../com.aspose.email/vcardtelephonenumbercollection) - A [VCardTelephoneNumberCollection](../../com.aspose.email/vcardtelephonenumbercollection), which is empty for a new contact.
### getTimeZone() {#getTimeZone--}
```
public final String getTimeZone()
```


Gets the time zone the contact lives in.

**Returns:**
java.lang.String - The value of the vCard TZ property, as an offset from UTC such as "-05:00".
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isMultiContacts(InputStream stream) {#isMultiContacts-java.io.InputStream-}
```
public static boolean isMultiContacts(InputStream stream)
```


Checks whether the specified stream holds more than one contact.

The position of the stream is restored, so it can be read afterwards.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to check. |

**Returns:**
boolean -  true  if the stream holds several contacts; otherwise,  false .
### isMultiContacts(String filePath) {#isMultiContacts-java.lang.String-}
```
public static boolean isMultiContacts(String filePath)
```


Checks whether the specified file holds more than one contact.

Use this method to decide between \#load(String).load(String) and \#loadAsMultiple(String).loadAsMultiple(String).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the vCard file to check. |

**Returns:**
boolean -  true  if the file holds several contacts; otherwise,  false .
### load(InputStream stream) {#load-java.io.InputStream-}
```
public static VCardContact load(InputStream stream)
```


Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0.

A stream that holds several contacts yields only the first one; use \#loadAsMultiple(InputStream).loadAsMultiple(InputStream) to read them all.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |

**Returns:**
[VCardContact](../../com.aspose.email/vcardcontact) - The contact read from the stream.
### load(InputStream stream, VCardLoadOptions options) {#load-java.io.InputStream-com.aspose.email.VCardLoadOptions-}
```
public static VCardContact load(InputStream stream, VCardLoadOptions options)
```


Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |
| options | [VCardLoadOptions](../../com.aspose.email/vcardloadoptions) | The options that control how the contact is read. |

**Returns:**
[VCardContact](../../com.aspose.email/vcardcontact) - The contact read from the stream.
### load(String filePath) {#load-java.lang.String-}
```
public static VCardContact load(String filePath)
```


Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified vCard file. The supported vCard versions are 2.1 and 3.0.

A file that holds several contacts yields only the first one; use \#loadAsMultiple(String).loadAsMultiple(String) to read them all.

```

 VCardContact contact = VCardContact.load("john-doe.vcf");
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the vCard file to read. |

**Returns:**
[VCardContact](../../com.aspose.email/vcardcontact) - The contact read from the file.
### load(String filePath, VCardLoadOptions options) {#load-java.lang.String-com.aspose.email.VCardLoadOptions-}
```
public static VCardContact load(String filePath, VCardLoadOptions options)
```


Reads a [VCardContact](../../com.aspose.email/vcardcontact) from the specified vCard file. The supported vCard versions are 2.1 and 3.0.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the vCard file to read. |
| options | [VCardLoadOptions](../../com.aspose.email/vcardloadoptions) | The options that control how the contact is read. |

**Returns:**
[VCardContact](../../com.aspose.email/vcardcontact) - The contact read from the file.
### loadAsMultiple(InputStream stream) {#loadAsMultiple-java.io.InputStream-}
```
public static List<VCardContact> loadAsMultiple(InputStream stream)
```


Reads every contact of a stream that holds several of them.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |

**Returns:**
java.util.List<com.aspose.email.VCardContact> - The contacts read from the stream, in the order they appear in it.
### loadAsMultiple(InputStream stream, VCardLoadOptions options) {#loadAsMultiple-java.io.InputStream-com.aspose.email.VCardLoadOptions-}
```
public static List<VCardContact> loadAsMultiple(InputStream stream, VCardLoadOptions options)
```


Reads every contact of a stream that holds several of them, with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.InputStream | The stream to read from. |
| options | [VCardLoadOptions](../../com.aspose.email/vcardloadoptions) | The options that control how the contacts are read. |

**Returns:**
java.util.List<com.aspose.email.VCardContact> - The contacts read from the stream, in the order they appear in it.
### loadAsMultiple(String filePath) {#loadAsMultiple-java.lang.String-}
```
public static List<VCardContact> loadAsMultiple(String filePath)
```


Reads every contact of a vCard file that holds several of them.

```

 for (VCardContact contact : VCardContact.loadAsMultiple("contacts.vcf")) {
     System.out.println(contact.getIdentificationInfo().getDisplayName());
 }
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the vCard file to read. |

**Returns:**
java.util.List<com.aspose.email.VCardContact> - The contacts read from the file, in the order they appear in it.
### loadAsMultiple(String filePath, VCardLoadOptions options) {#loadAsMultiple-java.lang.String-com.aspose.email.VCardLoadOptions-}
```
public static List<VCardContact> loadAsMultiple(String filePath, VCardLoadOptions options)
```


Reads every contact of a vCard file that holds several of them, with the specified options.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the vCard file to read. |
| options | [VCardLoadOptions](../../com.aspose.email/vcardloadoptions) | The options that control how the contacts are read. |

**Returns:**
java.util.List<com.aspose.email.VCardContact> - The contacts read from the file, in the order they appear in it.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public final void save(OutputStream stream)
```


Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the given stream in vCard format. The supported vCard version is 2.1.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |

### save(OutputStream stream, ContactSaveOptions saveOptions) {#save-java.io.OutputStream-com.aspose.email.ContactSaveOptions-}
```
public final void save(OutputStream stream, ContactSaveOptions saveOptions)
```


Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the given stream using the specified save options. The supported save options are [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |
| saveOptions | [ContactSaveOptions](../../com.aspose.email/contactsaveoptions) | The options that control how the contact is written. |

### save(OutputStream stream, int saveFormat) {#save-java.io.OutputStream-int-}
```
public final void save(OutputStream stream, int saveFormat)
```


Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the given stream in the specified format, using the default options. The supported save format is vCard.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to write to. |
| saveFormat | int | The format to save the contact in. |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Saves this [VCardContact](../../com.aspose.email/vcardcontact) to a vCard file with the default options. The supported vCard version is 2.1.

Use \#save(String, ContactSaveOptions).save(String, ContactSaveOptions) with [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) to write another version of the format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |

### save(String filePath, ContactSaveOptions saveOptions) {#save-java.lang.String-com.aspose.email.ContactSaveOptions-}
```
public final void save(String filePath, ContactSaveOptions saveOptions)
```


Saves this [VCardContact](../../com.aspose.email/vcardcontact) to a file using the specified save options. The supported save options are [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions).

```

 contact.save("john-doe.vcf", new VCardSaveOptions(VCardVersion.V40));
 
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |
| saveOptions | [ContactSaveOptions](../../com.aspose.email/contactsaveoptions) | The options that control how the contact is written. |

### save(String filePath, int saveFormat) {#save-java.lang.String-int-}
```
public final void save(String filePath, int saveFormat)
```


Saves this [VCardContact](../../com.aspose.email/vcardcontact) to the specified file in the given format, using the default options. The supported save format is vCard.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The path of the file to create. An existing file is overwritten. |
| saveFormat | int | The format to save the contact in. |

### setDeliveryAddresses(VCardDeliveryAddressCollection value) {#setDeliveryAddresses-com.aspose.email.VCardDeliveryAddressCollection-}
```
public final void setDeliveryAddresses(VCardDeliveryAddressCollection value)
```


Sets the delivery addresses of the contact.

Each address is split into its parts. For the same addresses as formatted text, see \#getLabels().getLabels().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardDeliveryAddressCollection](../../com.aspose.email/vcarddeliveryaddresscollection) | A [VCardDeliveryAddressCollection](../../com.aspose.email/vcarddeliveryaddresscollection), which is empty for a new contact. |

### setEmails(VCardEmailCollection value) {#setEmails-com.aspose.email.VCardEmailCollection-}
```
public final void setEmails(VCardEmailCollection value)
```


Sets the email addresses of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardEmailCollection](../../com.aspose.email/vcardemailcollection) | A [VCardEmailCollection](../../com.aspose.email/vcardemailcollection), which is empty for a new contact. |

### setExplanatoryInfo(VCardExplanatoryInfo value) {#setExplanatoryInfo-com.aspose.email.VCardExplanatoryInfo-}
```
public final void setExplanatoryInfo(VCardExplanatoryInfo value)
```


Sets the explanatory properties of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardExplanatoryInfo](../../com.aspose.email/vcardexplanatoryinfo) | A [VCardExplanatoryInfo](../../com.aspose.email/vcardexplanatoryinfo) with the notes, categories, websites, sound and the details of the vCard itself. |

### setExtendedProperties(System.Collections.Specialized.StringCollection value) {#setExtendedProperties-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setExtendedProperties(System.Collections.Specialized.StringCollection value)
```


Sets the properties that the vCard format does not define.

Set [VCardSaveOptions.getUseExtensions()](../../com.aspose.email/vcardsaveoptions\#getUseExtensions--) to  false  to leave these properties out when the contact is saved.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection | A collection of the property lines whose names start with X-, as they appear in the file. |

### setGeo(VCardGeo value) {#setGeo-com.aspose.email.VCardGeo-}
```
public final void setGeo(VCardGeo value)
```


Sets the geographical position of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardGeo](../../com.aspose.email/vcardgeo) | A [VCardGeo](../../com.aspose.email/vcardgeo) with the coordinates, or  null  when the vCard carries none. |

### setIdentificationInfo(VCardIdentificationInfo value) {#setIdentificationInfo-com.aspose.email.VCardIdentificationInfo-}
```
public final void setIdentificationInfo(VCardIdentificationInfo value)
```


Sets the identification properties of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardIdentificationInfo](../../com.aspose.email/vcardidentificationinfo) | A [VCardIdentificationInfo](../../com.aspose.email/vcardidentificationinfo) with the names, nickname, photograph and personal dates. |

### setLabels(VCardLabelCollection value) {#setLabels-com.aspose.email.VCardLabelCollection-}
```
public final void setLabels(VCardLabelCollection value)
```


Sets the delivery addresses of the contact as formatted text.

A label holds an address ready to be printed on an envelope. The same addresses split into their parts are in \#getDeliveryAddresses().getDeliveryAddresses().

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardLabelCollection](../../com.aspose.email/vcardlabelcollection) | A [VCardLabelCollection](../../com.aspose.email/vcardlabelcollection), which is empty for a new contact. |

### setMailer(String value) {#setMailer-java.lang.String-}
```
public final void setMailer(String value)
```


Sets the email program the contact uses.

A sender can use this value to avoid the features that the program of the recipient does not support.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The value of the vCard MAILER property, for example "Microsoft Outlook". |

### setOrganization(VCardOrganization value) {#setOrganization-com.aspose.email.VCardOrganization-}
```
public final void setOrganization(VCardOrganization value)
```


Sets the organization properties of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardOrganization](../../com.aspose.email/vcardorganization) | A [VCardOrganization](../../com.aspose.email/vcardorganization) with the employer, the job title, the logo and the agent. |

### setSecurity(VCardSecurity value) {#setSecurity-com.aspose.email.VCardSecurity-}
```
public final void setSecurity(VCardSecurity value)
```


Sets the security properties of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardSecurity](../../com.aspose.email/vcardsecurity) | A [VCardSecurity](../../com.aspose.email/vcardsecurity) with the public key of the contact and its access class. |

### setTelephoneNumbers(VCardTelephoneNumberCollection value) {#setTelephoneNumbers-com.aspose.email.VCardTelephoneNumberCollection-}
```
public final void setTelephoneNumbers(VCardTelephoneNumberCollection value)
```


Sets the telephone numbers of the contact.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [VCardTelephoneNumberCollection](../../com.aspose.email/vcardtelephonenumbercollection) | A [VCardTelephoneNumberCollection](../../com.aspose.email/vcardtelephonenumbercollection), which is empty for a new contact. |

### setTimeZone(String value) {#setTimeZone-java.lang.String-}
```
public final void setTimeZone(String value)
```


Sets the time zone the contact lives in.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The value of the vCard TZ property, as an offset from UTC such as "-05:00". |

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

