---
title: "枚举 SwayAuditOperation"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.SwayAuditOperation 枚举。Sway 审计操作"
type: docs
weight: 1390
url: /zh/net/aspose.email.clients.activity/swayauditoperation/
---
## SwayAuditOperation enumeration

Sway 审计操作

```csharp
public enum SwayAuditOperation
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Create | `1` | 用户创建了一个 Sway。 |
| Delete | `2` | 用户删除了一个 Sway。 |
| View | `3` | 用户查看了一个 Sway。 |
| Edit | `4` | 用户编辑了一个 Sway。 |
| Duplicate | `5` | 用户复制了一个 Sway。 |
| Share | `7` | 用户发起共享 Sway。此事件捕获用户在 Sway 分享菜单中点击特定分享目标的操作。该事件并不表示用户实际完成了分享操作。 |
| ChangeShareLevel | `8` | 用户更改 Sway 的共享级别。此事件捕获用户更改与 Sway 关联的共享范围。例如，公开与组织内部共享的比较。 |
| RevokeShare | `9` | 用户通过撤销访问来停止共享 Sway。撤销访问会更改与 Sway 关联的链接。 |
| EnableDuplication | `10` | 用户启用 Sway 的复制（默认开启）。 |
| DisableDuplication | `11` | 用户禁用 Sway 的复制（默认关闭）。 |
| ServiceOn | `12` | 用户通过 Office 365 管理中心为整个组织启用 Sway（默认开启）。 |
| ServiceOff | `13` | 用户通过 Office 365 管理中心为整个组织禁用 Sway（默认关闭）。 |
| ExternalSharingOn | `14` | 用户通过 Office 365 管理中心为整个组织启用外部共享。 |
| ExternalSharingOff | `15` | 用户通过 Office 365 管理中心为整个组织禁用外部共享。 |

### 另请参见

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


