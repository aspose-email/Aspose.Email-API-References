---
title: "枚举 RulePredicateFlags"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.RulePredicateFlags 枚举。表示 RulePredicate 标志"
type: docs
weight: 2140
url: /zh/net/aspose.email.clients.exchange/rulepredicateflags/
---
## RulePredicateFlags enumeration

表示 RulePredicate 标志

```csharp
[Flags]
public enum RulePredicateFlags
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未指定任何标志 |
| ApprovalRequest | `1` | 必须是审批请求的传入邮件才能使条件或例外生效。 |
| NotApprovalRequest | `2` | 必须不是审批请求的传入邮件才能使条件或例外生效。 |
| AutomaticForward | `4` | 必须是自动转发的传入邮件才能使条件或例外生效。 |
| NotAutomaticForward | `8` | 必须不是自动转发的传入邮件才能使条件或例外生效。 |
| AutomaticReply | `10` | 必须是自动回复的传入邮件才能使条件或例外生效。 |
| NotAutomaticReply | `20` | 必须不是自动回复的传入邮件才能使条件或例外生效。 |
| Encrypted | `40` | 必须是 S/MIME 加密的传入邮件才能使条件或例外生效。 |
| NotEncrypted | `80` | 必须不是 S/MIME 加密的传入邮件才能使条件或例外生效。 |
| MeetingRequest | `100` | 必须是会议请求的传入邮件才能使条件或例外生效。 |
| NotMeetingRequest | `200` | 必须不是会议请求的传入邮件才能使条件或例外生效。 |
| MeetingResponse | `400` | 必须是会议响应的传入邮件才能使条件或例外生效。 |
| NotMeetingResponse | `800` | 必须不是会议响应的传入邮件才能使条件或例外生效。 |
| Ndr | `1000` | 必须是非送达报告 (NDR) 的传入邮件才能使条件或例外生效。 |
| NotNdr | `2000` | 必须不是非送达报告 (NDR) 的传入邮件才能使条件或例外生效。 |
| PermissionControlled | `4000` | 必须是受权限控制 (RMS 受保护) 的传入邮件才能使条件或例外生效。 |
| NotPermissionControlled | `8000` | 必须不是受权限控制 (RMS 受保护) 的传入邮件才能使条件或例外生效。 |
| HasAttachment | `10000` | 传入邮件必须包含附件才能使条件或例外生效 |
| HasNotAttachment | `20000` | 传入邮件必须不包含附件才能使条件或例外生效 |
| ReadReceipt | `40000` | 必须是已读回执的传入邮件才能使条件或例外生效 |
| NotReadReceipt | `80000` | 必须不是已读回执的传入邮件才能使条件或例外生效 |
| Signed | `100000` | 必须是 S/MIME 签名的传入邮件才能使条件或例外生效。 |
| NotSigned | `200000` | 必须不是 S/MIME 签名的传入邮件才能使条件或例外生效。 |
| Voicemail | `400000` | 必须是语音邮件的传入邮件才能使条件或例外生效。 |
| NotVoicemail | `800000` | 传入邮件不能不是语音邮件才能使条件或例外生效。 |
| SentToMe | `1000000` | 必须将邮箱的所有者放在传入邮件的 ToRecipients 属性中，条件或例外才会适用。 |
| NotSentToMe | `2000000` | 邮箱的所有者不能位于传入邮件的 ToRecipients 属性中，条件或例外才会适用。 |
| SentCcMe | `4000000` | 必须将邮箱的所有者放在传入邮件的 CcRecipients 属性中，条件或例外才会适用。 |
| NotSentCcMe | `8000000` | 邮箱的所有者不能位于传入邮件的 CcRecipients 属性中，条件或例外才会适用。 |
| SentOnlyToMe | `10000000` | 必须使邮箱的所有者成为传入邮件的 ToRecipients 属性中唯一的收件人，条件或例外才会适用。 |
| NotSentOnlyToMe | `20000000` | 邮箱的所有者不能成为传入邮件的 ToRecipients 属性中唯一的收件人，条件或例外才会适用。 |
| SentToOrCcMe | `40000000` | 必须将邮箱的所有者放在传入邮件的 ToRecipients 或 CcRecipients 属性中，条件或例外才会适用 |

### 另请参见

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


