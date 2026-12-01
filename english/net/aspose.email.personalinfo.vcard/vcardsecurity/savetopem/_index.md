---
title: VCardSecurity.SaveToPEM
second_title: Aspose.Email for .NET API Reference
description: VCardSecurity method. Saves the key to a file in PEM format
type: docs
weight: 70
url: /net/aspose.email.personalinfo.vcard/vcardsecurity/savetopem/
---
## SaveToPEM(string) {#savetopem_1}

Saves the key to a file in PEM format.

```csharp
public void SaveToPEM(string path)
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | String | The path of the file to create. An existing file is overwritten. |

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | [`Encoding`](../encoding/) is not `TransferEncoding.Base64`, so the key cannot be written as PEM. |

## Remarks

The key is wrapped in the BEGIN CERTIFICATE and END CERTIFICATE lines that PEM requires.

### See Also

* class [VCardSecurity](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsecurity/)
* assembly [Aspose.Email](../../../)

---

## SaveToPEM(Stream) {#savetopem}

Saves the key to a stream in PEM format.

```csharp
public void SaveToPEM(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to write to. |

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | [`Encoding`](../encoding/) is not `TransferEncoding.Base64`, so the key cannot be written as PEM. |

### See Also

* class [VCardSecurity](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsecurity/)
* assembly [Aspose.Email](../../../)


