---
title: "VCardContact.LoadAsMultiple"
second_title: "Aspose.Email 的 .NET API 参考"
description: "VCardContact 方法。读取包含多个联系人的流中的每个联系人。"
type: docs
weight: 170
url: /zh/net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/
---
## LoadAsMultiple(Stream) {#loadasmultiple}

读取包含多个联系人的流中的每个联系人。

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

从流中读取的联系人，按它们出现的顺序排列。

### 另请参见

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(Stream, VCardLoadOptions) {#loadasmultiple_1}

使用指定的选项读取包含多个联系人的流中的每个联系人。

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream, VCardLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |

### 返回值

从流中读取的联系人，按它们出现的顺序排列。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |
| NotSupportedException | *stream* 不支持读取。 |

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(string) {#loadasmultiple_2}

读取包含多个联系人的 vCard 文件中的每个联系人。

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的 vCard 文件路径。 |

### 返回值

从文件中读取的联系人，按它们出现的顺序排列。

## 示例

[C#]

```csharp
foreach (VCardContact contact in VCardContact.LoadAsMultiple("contacts.vcf"))
{
    Console.WriteLine(contact.IdentificationInfo.DisplayName);
}
```

### 另请参见

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(string, VCardLoadOptions) {#loadasmultiple_3}

使用指定的选项读取包含多个联系人的 vCard 文件中的每个联系人。

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath, VCardLoadOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的 vCard 文件路径。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |

### 返回值

从文件中读取的联系人，按它们出现的顺序排列。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


