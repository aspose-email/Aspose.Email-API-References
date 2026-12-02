---
title: Contact.Save
second_title: Aspose.Email for .NET API Reference
description: Contact method. Saves this Contact to the given stream in vCard format. The supported vCard version is 2.1
type: docs
weight: 400
url: /net/aspose.email.personalinfo/contact/save/
---
## Save(Stream) {#save}

Saves this [`Contact`](../) to the given stream in vCard format. The supported vCard version is 2.1.

```csharp
public void Save(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to write to. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null`. |
| NotSupportedException | *stream* does not support writing. |

### See Also

* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_3}

Saves this [`Contact`](../) to a vCard file with the default options. The supported vCard version is 2.1.

```csharp
public void Save(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to create. An existing file is overwritten. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or empty. |

## Examples

[C#]

```csharp
contact.Save("john-doe.vcf");
```

### See Also

* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

Saves this [`Contact`](../) to a file using the specified save options. The supported save options are [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/).

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to create. An existing file is overwritten. |
| saveOptions | ContactSaveOptions | The options that control how the contact is written. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or empty. |
| ArgumentNullException | *saveOptions* is `null`. |
| NotSupportedException | The specified save options are not supported. |

### See Also

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

Saves this [`Contact`](../) to the specified file in the given format, using the default options. The supported save format is vCard.

```csharp
public void Save(string filePath, ContactSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the file to create. An existing file is overwritten. |
| saveFormat | ContactSaveFormat | The format to save the contact in. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or empty. |
| NotSupportedException | *saveFormat* is not a supported format. |

### See Also

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

Saves this [`Contact`](../) to the given stream in the specified format, using the default options.

```csharp
public void Save(Stream stream, ContactSaveFormat saveFormat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to write to. |
| saveFormat | ContactSaveFormat | The format to save the contact in. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null`. |
| NotSupportedException | *saveFormat* is not a supported format. |

### See Also

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

Saves this [`Contact`](../) to the given stream using the specified save options.

```csharp
public void Save(Stream stream, ContactSaveOptions saveOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to write to. |
| saveOptions | ContactSaveOptions | The options that control how the contact is written. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* or *saveOptions* is `null`. |
| NotSupportedException | The specified save options are not supported. |

### See Also

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)


