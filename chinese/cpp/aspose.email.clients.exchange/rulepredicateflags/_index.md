---
title: "RulePredicateFlags 枚举"
linktitle: "RulePredicateFlags"
articleTitle: "RulePredicateFlags"
second_title: "Aspose.Email for C++"
description: "表示 RulePredicate 标志"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange/rulepredicateflags/
---

## RulePredicateFlags enumeration (32 values)

表示 RulePredicate 标志

| 值 | 描述 |
| --- | --- |
| 无 | 未指定任何标志 |
| ApprovalRequest | 传入的消息必须是批准请求，条件或例外才会生效。 |
| NotApprovalRequest | 传入的消息必须不是批准请求，条件或例外才会生效。 |
| AutomaticForward | 传入的消息必须是自动转发，条件或例外才会生效。 |
| NotAutomaticForward | 传入的消息必须不是自动转发，条件或例外才会生效。 |
| AutomaticReply | 传入的消息必须是自动回复，条件或例外才会生效。 |
| NotAutomaticReply | 传入的消息必须不是自动回复，条件或例外才会生效。 |
| Encrypted | 传入的消息必须是 S/MIME 加密的，条件或例外才会生效。 |
| NotEncrypted | 传入的消息必须不是 S/MIME 加密的，条件或例外才会生效。 |
| MeetingRequest | 传入的消息必须是会议请求，条件或例外才会生效。 |
| NotMeetingRequest | 要使条件或例外生效，传入的邮件必须不是会议请求。 |
| MeetingResponse | 要使条件或例外生效，传入的邮件必须是会议响应。 |
| NotMeetingResponse | 要使条件或例外生效，传入的邮件必须不是会议响应。 |
| Ndr | 要使条件或例外生效，传入的邮件必须是不可送达报告（NDR）。 |
| NotNdr | 要使条件或例外生效，传入的邮件必须不是不可送达报告（NDR）。 |
| PermissionControlled | 要使条件或例外生效，传入的邮件必须受权限控制（RMS 受保护）。 |
| NotPermissionControlled | 要使条件或例外生效，传入的邮件必须不是受权限控制（RMS 受保护）。 |
| HasAttachment | An incoming messages have to have attachments in order for the condition or exception to apply |
| HasNotAttachment | An incoming messages have to have NOT attachments in order for the condition or exception to apply |
| ReadReceipt | 要使条件或例外生效，传入的邮件必须是已读回执 |
| NotReadReceipt | 要使条件或例外生效，传入的邮件必须不是已读回执 |
| Signed | 要使条件或例外生效，传入的邮件必须使用 S/MIME 签名。 |
| NotSigned | 要使条件或例外生效，传入的邮件必须未使用 S/MIME 签名。 |
| 语音邮件 | 必须是语音邮件的传入消息才能使条件或例外生效。 |
| 非语音邮件 | 传入消息不能不是语音邮件才能使条件或例外生效。 |
| 发送给我 | 邮箱所有者必须在传入消息的 ToRecipients 属性中，条件或例外才会生效。 |
| 未发送给我 | 邮箱所有者不能出现在传入消息的 ToRecipients 属性中，条件或例外才会生效。 |
| 抄送给我 | 邮箱所有者必须在传入消息的 CcRecipients 属性中，条件或例外才会生效。 |
| 未抄送给我 | 邮箱所有者不能出现在传入消息的 CcRecipients 属性中，条件或例外才会生效。 |
| 仅发送给我 | 邮箱所有者必须是传入消息的 ToRecipients 属性中唯一的收件人，条件或例外才会生效。 |
| 未仅发送给我 | 邮箱所有者不能是传入消息的 ToRecipients 属性中唯一的收件人，条件或例外才会生效。 |
| 发送给我或抄送给我 | 邮箱所有者必须出现在传入消息的 ToRecipients 或 CcRecipients 属性中，条件或例外才会生效。 |

