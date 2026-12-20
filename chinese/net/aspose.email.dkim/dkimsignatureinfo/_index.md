---
title: "类 DKIMSignatureInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.DKIM.DKIMSignatureInfo 类。描述消息如何使用 DKIM 签名以及 DKIMSignature 标头中包含的内容"
type: docs
weight: 17380
url: /zh/net/aspose.email.dkim/dkimsignatureinfo/
---
## DKIMSignatureInfo class

描述邮件如何使用 DKIM 进行签名以及 DKIM-Signature 头部包含的内容。

```csharp
public class DKIMSignatureInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [DKIMSignatureInfo](dkimsignatureinfo/)(string, string) | 使用公钥的 DNS 选择器和域初始化 `DKIMSignatureInfo` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BodyCanonicalization](../../aspose.email.dkim/dkimsignatureinfo/bodycanonicalization/) { get; set; } | 获取或设置在对消息正文进行哈希之前的规范化方式（c= 标记的正文部分）。默认值为 `Relaxed`。 |
| [Domain](../../aspose.email.dkim/dkimsignatureinfo/domain/) { get; set; } | 获取或设置其 DNS TXT 记录发布公钥的域（d= 标记）。 |
| [HashAlgorithm](../../aspose.email.dkim/dkimsignatureinfo/hashalgorithm/) { get; set; } | 获取或设置用于对已签名的头部和正文进行哈希的算法（a= 标记）。默认值为 `RSASha1`。 |
| [HeaderCanonicalization](../../aspose.email.dkim/dkimsignatureinfo/headercanonicalization/) { get; set; } | 获取或设置在对已签名的头部进行哈希之前的规范化方式（c= 标记的头部部分）。默认值为 `Relaxed`。 |
| [Headers](../../aspose.email.dkim/dkimsignatureinfo/headers/) { get; } | 获取要包含在签名中的头部名称（h= 标记）。至少添加 From，否则签名无效。 |
| [Selector](../../aspose.email.dkim/dkimsignatureinfo/selector/) { get; set; } | 获取或设置指示验证者使用域的哪个公钥的选择器（s= 标记）。 |
| [Time](../../aspose.email.dkim/dkimsignatureinfo/time/) { get; set; } | 获取或设置签名时间戳——此签名创建的时间（t=）。默认值（null）表示未知的创建时间。 |

## 备注

设置已发布公钥的 DNS 选择器和域，在 `Headers` 中列出要签名的头部，然后将实例连同由 `PemReader` 加载的私钥一起传递给 `MailMessage.DKIMSign`。

### 另请参见

* namespace [Aspose.Email.DKIM](../../aspose.email.dkim/)
* assembly [Aspose.Email](../../)


