---
title: "枚举 AccessRole"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.AccessRole 枚举。已认证用户在日历上拥有的有效访问角色"
type: docs
weight: 14190
url: /zh/net/aspose.email.clients.google/accessrole/
---
## AccessRole enumeration

已认证用户在日历上拥有的有效访问角色。

```csharp
public enum AccessRole
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| none | `0` | 未定义 |
| freeBusyReader | `1` | 提供对忙/闲信息的读取访问。 |
| reader | `2` | 提供对日历的读取访问。私有事件将对具有读取者访问权限的用户显示，但事件详情将被隐藏。 |
| writer | `3` | 提供对日历的读取和写入访问。私有事件将对具有写入者访问权限的用户显示，且事件详情将可见。 |
| owner | `4` | 提供对日历的所有权。此角色拥有写入者角色的所有权限，并额外具备查看和操作 ACL 的能力。 |

### 另请参见

* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


