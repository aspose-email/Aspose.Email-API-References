---
title: "枚举 SecurityOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.SecurityOptions 枚举。邮件客户端的安全模式。"
type: docs
weight: 15870
url: /zh/net/aspose.email.clients/securityoptions/
---
## SecurityOptions enumeration

邮件客户端的安全模式

```csharp
[Flags]
public enum SecurityOptions
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `1` | 连接未加密。 |
| SSLExplicit | `2` | 使用 STARTTLS 命令启动 SSL/TLS 连接。 |
| SSLImplicit | `4` | 首先建立 SSL/TLS 连接。 |
| SSLAuto | `6` | 自动使用 SSL/TLS 隐式或显式模式。 |
| Auto | `7` | 自动选择模式 |

### 另请参见

* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


