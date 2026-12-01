---
title: VCardContact.IsMultiContacts
second_title: Aspose.Email for .NET API Reference
description: VCardContact method. Checks whether the specified file holds more than one contact
type: docs
weight: 160
url: /net/aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/
---
## IsMultiContacts(string) {#ismulticontacts_1}

Checks whether the specified file holds more than one contact.

```csharp
public static bool IsMultiContacts(string filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The path of the vCard file to check. |

### Return Value

`true` if the file holds several contacts; otherwise, `false`.

## Remarks

Use this method to decide between [`Load`](../load/) and [`LoadAsMultiple`](../loadasmultiple/).

### See Also

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## IsMultiContacts(Stream) {#ismulticontacts}

Checks whether the specified stream holds more than one contact.

```csharp
public static bool IsMultiContacts(Stream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to check. |

### Return Value

`true` if the stream holds several contacts; otherwise, `false`.

## Remarks

The position of the stream is restored, so it can be read afterwards.

### See Also

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


