---
title: VCardSaveOptions.VCardSaveOptions
second_title: Aspose.Email for .NET API Reference
description: VCardSaveOptions constructor. Initializes a new instance of the VCardSaveOptions class with the default settings
type: docs
weight: 10
url: /net/aspose.email.personalinfo.vcard/vcardsaveoptions/vcardsaveoptions/
---
## VCardSaveOptions() {#constructor}

Initializes a new instance of the [`VCardSaveOptions`](../) class with the default settings.

```csharp
public VCardSaveOptions()
```

## Remarks

The extended properties are enabled. The version is the default of the base class, so set `Version` explicitly to write a particular one.

### See Also

* class [VCardSaveOptions](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsaveoptions/)
* assembly [Aspose.Email](../../../)

---

## VCardSaveOptions(VCardVersion, bool) {#constructor_2}

Initializes a new instance of the [`VCardSaveOptions`](../) class for the specified version.

```csharp
public VCardSaveOptions(VCardVersion version, bool useExtensions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| version | VCardVersion | The version of the vCard format to write. |
| useExtensions | Boolean | `true` to write the extended properties as well; `false` to write only the properties the format defines. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *version* is not defined in [`VCardVersion`](../../vcardversion/). |

### See Also

* enum [VCardVersion](../../vcardversion/)
* class [VCardSaveOptions](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsaveoptions/)
* assembly [Aspose.Email](../../../)

---

## VCardSaveOptions(VCardVersion) {#constructor_1}

Initializes a new instance of the [`VCardSaveOptions`](../) class for the specified version, with the extended properties enabled.

```csharp
public VCardSaveOptions(VCardVersion version)
```

| Parameter | Type | Description |
| --- | --- | --- |
| version | VCardVersion | The version of the vCard format to write. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | *version* is not defined in [`VCardVersion`](../../vcardversion/). |

### See Also

* enum [VCardVersion](../../vcardversion/)
* class [VCardSaveOptions](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsaveoptions/)
* assembly [Aspose.Email](../../../)


