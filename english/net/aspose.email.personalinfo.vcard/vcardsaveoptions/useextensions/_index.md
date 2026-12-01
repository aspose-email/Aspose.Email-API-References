---
title: VCardSaveOptions.UseExtensions
second_title: Aspose.Email for .NET API Reference
description: VCardSaveOptions property. Gets or sets a value indicating whether the extended properties can be used
type: docs
weight: 40
url: /net/aspose.email.personalinfo.vcard/vcardsaveoptions/useextensions/
---
## VCardSaveOptions.UseExtensions property

Gets or sets a value indicating whether the extended properties can be used.

```csharp
public bool UseExtensions { get; set; }
```

### Property Value

`true`, the default, to write the extended properties as well; `false` to write only the properties the format defines.

## Remarks

The extended properties are the ones whose names start with X-, such as X-MS-CARDPICTURE. They let a vCard carry details the standard has no property for, at the cost of being understood by fewer applications.

### See Also

* class [VCardSaveOptions](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsaveoptions/)
* assembly [Aspose.Email](../../../)


