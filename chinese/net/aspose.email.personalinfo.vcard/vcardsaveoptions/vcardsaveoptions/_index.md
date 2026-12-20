---
title: "VCardSaveOptions.VCardSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "VCardSaveOptions 构造函数。使用默认设置初始化 VCardSaveOptions 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.personalinfo.vcard/vcardsaveoptions/vcardsaveoptions/
---
## VCardSaveOptions() {#constructor}

使用默认设置初始化 [`VCardSaveOptions`](../) 类的新实例。

```csharp
public VCardSaveOptions()
```

## 备注

已启用扩展属性。版本是基类的默认值，因此请显式设置 `Version` 以写入特定版本。

### 另请参见

* class [VCardSaveOptions](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsaveoptions/)
* assembly [Aspose.Email](../../../)

---

## VCardSaveOptions(VCardVersion, bool) {#constructor_2}

为指定的版本初始化 [`VCardSaveOptions`](../) 类的新实例。

```csharp
public VCardSaveOptions(VCardVersion version, bool useExtensions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 版本 | VCardVersion | 要写入的 vCard 格式的版本。 |
| useExtensions | 布尔 | `true` 表示同时写入扩展属性；`false` 表示仅写入格式定义的属性。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *version* 未在 [`VCardVersion`](../../vcardversion/) 中定义。 |

### 另请参见

* enum [VCardVersion](../../vcardversion/)
* class [VCardSaveOptions](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsaveoptions/)
* assembly [Aspose.Email](../../../)

---

## VCardSaveOptions(VCardVersion) {#constructor_1}

为指定的版本初始化一个新的 [`VCardSaveOptions`](../) 类实例，并启用扩展属性。

```csharp
public VCardSaveOptions(VCardVersion version)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 版本 | VCardVersion | 要写入的 vCard 格式的版本。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *version* 未在 [`VCardVersion`](../../vcardversion/) 中定义。 |

### 另请参见

* enum [VCardVersion](../../vcardversion/)
* class [VCardSaveOptions](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsaveoptions/)
* assembly [Aspose.Email](../../../)


