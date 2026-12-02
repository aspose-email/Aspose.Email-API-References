---
title: VCardContact.LoadAsMultiple
second_title: Aspose.Email for .NET API Reference
description: VCardContact method. Reads every contact of a stream that holds several of them
type: docs
weight: 170
url: /net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/
---
## LoadAsMultiple(Stream) {#loadasmultiple}

Reads every contact of a stream that holds several of them.

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to read from. |

### Return Value

The contacts read from the stream, in the order they appear in it.

### See Also

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(Stream, VCardLoadOptions) {#loadasmultiple_1}

Reads every contact of a stream that holds several of them, with the specified options.

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to read from. |
| options | VCardLoadOptions | The options that control how the contacts are read. |

### Return Value

The contacts read from the stream, in the order they appear in it.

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

---

## LoadAsMultiple(string) {#loadasmultiple_2}

Reads every contact of a vCard file that holds several of them.

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to read. |

### Return Value

The contacts read from the file, in the order they appear in it.

## Examples

[C#]

```csharp
foreach (VCardContact contact in VCardContact.LoadAsMultiple("contacts.vcf"))
{
    Console.WriteLine(contact.IdentificationInfo.DisplayName);
}
```

### See Also

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(string, VCardLoadOptions) {#loadasmultiple_3}

Reads every contact of a vCard file that holds several of them, with the specified options.

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath, VCardLoadOptions options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to read. |
| options | VCardLoadOptions | The options that control how the contacts are read. |

### Return Value

The contacts read from the file, in the order they appear in it.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *filePath* is `null` or empty. |

### See Also

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


