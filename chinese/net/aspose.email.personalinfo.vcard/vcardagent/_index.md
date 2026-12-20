---
title: "类 VCardAgent"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardAgent 类。表示 vCard AGENT 的代理属性，即代表联系人行动的其他人，例如助理或秘书。"
type: docs
weight: 18550
url: /zh/net/aspose.email.personalinfo.vcard/vcardagent/
---
## VCardAgent class

表示 vCard (AGENT) 的代理属性：代表联系人行事的其他人，例如助理或秘书。

```csharp
public sealed class VCardAgent
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardAgent](vcardagent/)() | 使用未设置代理初始化 `VCardAgent` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AgentCard](../../aspose.email.personalinfo.vcard/vcardagent/agentcard/) { get; set; } | 获取或设置代理的 vCard，该 vCard 嵌入在此对象中。 |
| [Uri](../../aspose.email.personalinfo.vcard/vcardagent/uri/) { get; set; } | 获取或设置存放代理 vCard 的地址。 |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardagent/valuelocation/) { get; set; } | 获取或设置代理是通过嵌入的 vCard 还是通过对其的引用来描述。 |

## 备注

联系人的代理存放在 [`Agent`](../vcardorganization/agent/)，该信息由 [`Organization`](../vcardcontact/organization/) 提供。

代理可以通过其自身的 vCard（嵌入在此并可在 [`AgentCard`](./agentcard/) 中获取），也可以通过指向该 vCard 的地址（在 [`Uri`](./uri/) 中）。[`ValueLocation`](./valuelocation/) 指示使用哪一种方式。

## 示例

[C#]

```csharp
var agent = new VCardAgent();
agent.ValueLocation = VCardValueLocation.URI;
agent.Uri = "https://www.company.com/assistant.vcf";
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


