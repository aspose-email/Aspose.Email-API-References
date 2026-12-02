---
title: VCardContact.LoadAsMultipleAsync
second_title: Aspose.Email for .NET API Reference
description: VCardContact method. Reads every contact of a vCard file that holds several of them
type: docs
weight: 180
url: /net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/
---
## LoadAsMultipleAsync(string, VCardLoadOptions, CancellationToken) {#loadasmultipleasync_1}

Reads every contact of a vCard file that holds several of them.

```csharp
public static Task<List<VCardContact>> LoadAsMultipleAsync(string filePath, 
    VCardLoadOptions options, CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to read. |
| options | VCardLoadOptions | The options that control how the contacts are read. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value

The contacts read from the file, in the order they appear in it.

### See Also

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultipleAsync(Stream, VCardLoadOptions, CancellationToken) {#loadasmultipleasync}

Reads every contact of a stream that holds several of them.

```csharp
public static Task<List<VCardContact>> LoadAsMultipleAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to read from. |
| options | VCardLoadOptions | The options that control how the contacts are read. |
| token | CancellationToken | Propagates notification that operations should be canceled. |

### Return Value

The contacts read from the stream, in the order they appear in it.

### See Also

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


