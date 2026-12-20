---
title: "VCardContact.LoadAsMultipleAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "VCardContact 方法。读取包含多个联系人的 vCard 文件中的每个联系人。"
type: docs
weight: 180
url: /zh/net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/
---
## LoadAsMultipleAsync(string, VCardLoadOptions, CancellationToken) {#loadasmultipleasync_1}

读取包含多个联系人的 vCard 文件中的每个联系人。

```csharp
public static Task<List<VCardContact>> LoadAsMultipleAsync(string filePath, 
    VCardLoadOptions options, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要读取的 vCard 文件路径。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

从文件中读取的联系人，按它们出现的顺序排列。

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultipleAsync(Stream, VCardLoadOptions, CancellationToken) {#loadasmultipleasync}

读取包含多个联系人的流中的每个联系人。

```csharp
public static Task<List<VCardContact>> LoadAsMultipleAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |
| options | VCardLoadOptions | 控制读取联系人方式的选项。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

从流中读取的联系人，按它们出现的顺序排列。

### 另请参见

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


