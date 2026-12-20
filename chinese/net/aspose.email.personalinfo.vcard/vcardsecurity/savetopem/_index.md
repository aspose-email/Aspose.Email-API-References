---
title: "VCardSecurity.SaveToPEM"
second_title: "Aspose.Email 的 .NET API 参考"
description: "VCardSecurity 方法。将密钥保存为 PEM 格式的文件。"
type: docs
weight: 70
url: /zh/net/aspose.email.personalinfo.vcard/vcardsecurity/savetopem/
---
## SaveToPEM(string) {#savetopem_1}

以 PEM 格式将密钥保存到文件中。

```csharp
public void SaveToPEM(string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | [`Encoding`](../encoding/) 不是 `TransferEncoding.Base64`，因此密钥无法写入为 PEM。 |

## 备注

该密钥被包装在 PEM 所需的 BEGIN CERTIFICATE 和 END CERTIFICATE 行之间。

### 另请参见

* class [VCardSecurity](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsecurity/)
* assembly [Aspose.Email](../../../)

---

## SaveToPEM(Stream) {#savetopem}

以 PEM 格式将密钥保存到流中。

```csharp
public void SaveToPEM(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | [`Encoding`](../encoding/) 不是 `TransferEncoding.Base64`，因此密钥无法写入为 PEM。 |

### 另请参见

* class [VCardSecurity](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsecurity/)
* assembly [Aspose.Email](../../../)


