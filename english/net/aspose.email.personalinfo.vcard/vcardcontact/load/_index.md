---
title: VCardContact.Load
second_title: Aspose.Email for .NET API Reference
description: VCardContact method. Reads a VCardContact from the specified vCard file. The supported vCard versions are 2.1 and 3.0
type: docs
weight: 20
url: /net/aspose.email.personalinfo.vcard/vcardcontact/load/
---
## Load(string) {#load_2}

Reads a [`VCardContact`](../) from the specified vCard file. The supported vCard versions are 2.1 and 3.0.

```csharp
public static VCardContact Load(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to read. |

### Return Value

The contact read from the file.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or empty. |

## Remarks

A file that holds several contacts yields only the first one; use [`LoadAsMultiple`](../loadasmultiple/) to read them all.

## Examples

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
```

### See Also

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(string, VCardLoadOptions) {#load_3}

Reads a [`VCardContact`](../) from the specified vCard file. The supported vCard versions are 2.1 and 3.0.

```csharp
public static VCardContact Load(string filePath, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to read. |
| options | VCardLoadOptions | The options that control how the contact is read. |

### Return Value

The contact read from the file.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or empty. |

### See Also

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Reads a [`VCardContact`](../) from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0.

```csharp
public static VCardContact Load(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to read from. |

### Return Value

The contact read from the stream.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null`. |
| NotSupportedException | *stream* does not support reading. |

## Remarks

A stream that holds several contacts yields only the first one; use [`LoadAsMultiple`](../loadasmultiple/) to read them all.

### See Also

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, VCardLoadOptions) {#load_1}

Reads a [`VCardContact`](../) from the specified stream containing a vCard. The supported vCard versions are 2.1 and 3.0.

```csharp
public static VCardContact Load(Stream stream, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to read from. |
| options | VCardLoadOptions | The options that control how the contact is read. |

### Return Value

The contact read from the stream.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *stream* is `null`. |
| NotSupportedException | *stream* does not support reading. |

### See Also

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


