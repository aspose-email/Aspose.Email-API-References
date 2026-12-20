---
title: "枚举 CanonicalizationType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.DKIM.CanonicalizationType 枚举。在对头部和正文进行哈希以生成 DKIM 签名之前应用的规范化"
type: docs
weight: 17360
url: /zh/net/aspose.email.dkim/canonicalizationtype/
---
## CanonicalizationType enumeration

在对 DKIM 签名进行哈希之前，对头部和正文进行的标准化处理。

```csharp
public enum CanonicalizationType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Simple | `0` | 在传输过程中几乎不会有任何变化，因此对头部或正文的任何重新格式化都会破坏签名。 |
| Relaxed | `1` | 容忍轻微的重新格式化，因此额外的空格或重新折叠的头部不会破坏签名。 |

### 另请参见

* namespace [Aspose.Email.DKIM](../../aspose.email.dkim/)
* assembly [Aspose.Email](../../)


