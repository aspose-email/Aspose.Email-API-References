---
title: "Aspose::Email::Clients::Pop3::Pop3Client 类"
linktitle: "Pop3Client"
articleTitle: "Pop3Client"
second_title: "Aspose.Email for C++"
description: "允许应用程序通过使用邮局协议版本 3 (POP3) 来访问和操作消息。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.pop3/pop3client/
---

## Pop3Client class

**Inherits:** Aspose::Email::Clients::EmailClient

允许应用程序通过使用邮局协议版本 3 (POP3) 来访问和操作消息。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Pop3Client (13 overloads)](./pop3client/) | 初始化 Pop3Client 类的新实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [BeginCommitDeletes (6 overloads)](./begincommitdeletes/) | 开始提交删除。 |
| [BeginDeleteMessage (12 overloads)](./begindeletemessage/) | 异步开始 DeleteMessage 操作 |
| [BeginDeleteMessages (6 overloads)](./begindeletemessages/) | 异步开始删除所有消息 |
| [BeginFetchMessage (12 overloads)](./beginfetchmessage/) | 异步开始 FetchMessage 操作 |
| [BeginFetchMessages (12 overloads)](./beginfetchmessages/) | 异步开始 FetchMessages 操作 |
| [BeginGetMailboxInfo (7 overloads)](./begingetmailboxinfo/) | 开始获取邮箱状态信息 |
| [BeginGetMailboxSize (6 overloads)](./begingetmailboxsize/) | 异步开始 GetMailboxSize 操作 |
| [BeginGetMessageCount (12 overloads)](./begingetmessagecount/) | 异步开始 GetMessageCount 操作 |
| [BeginGetMessageHeaders (12 overloads)](./begingetmessageheaders/) | 开始获取消息头 |
| [BeginGetMessageInfo (24 overloads)](./begingetmessageinfo/) | 开始获取该消息的信息 |
| [BeginGetMessageSize (12 overloads)](./begingetmessagesize/) | 异步开始 GetMessageSize 操作 |
| [BeginGetMessageUniqueId (6 overloads)](./begingetmessageuniqueid/) | 开始获取消息唯一标识 |
| [BeginListMessages (25 overloads)](./beginlistmessages/) | 异步开始 ListMessages 操作 |
| [BeginLoadMessageInfoList (12 overloads)](./beginloadmessageinfolist/) | 异步开始加载 Pop3MessageInfo 列表 |
| [BeginNoop (6 overloads)](./beginnoop/) | 开始 'No operation' 命令。 |
| [BeginSaveMessage (12 overloads)](./beginsavemessage/) | 异步开始 SaveMessage 操作 |
| [BeginUndeleteMessages (6 overloads)](./beginundeletemessages/) | 开始撤销删除消息。如果有任何消息已被 POP3 服务器标记为已删除，则会取消标记。 |
| [BeginValidateCredentials (6 overloads)](./beginvalidatecredentials/) | 开始执行凭据验证 |
| [CommitDeletes (3 overloads)](./commitdeletes/) | 提交删除 |
| [DeleteMessage (4 overloads)](./deletemessage/) | 删除消息 |
| [DeleteMessages (2 overloads)](./deletemessages/) | 删除所有消息 |
| [EndCommitDeletes](./endcommitdeletes/) | 等待异步操作完成。 |
| [EndDeleteMessage](./enddeletemessage/) | 等待异步操作完成。 |
| [EndDeleteMessages](./enddeletemessages/) | 等待异步操作完成。 |
| [EndFetchMessage](./endfetchmessage/) | 等待异步操作完成。 |
| [EndFetchMessages](./endfetchmessages/) | 等待异步操作完成。 |
| [EndGetMailboxInfo](./endgetmailboxinfo/) | 等待异步操作完成。 |
| [EndGetMailboxSize](./endgetmailboxsize/) | 等待异步操作完成。 |
| [EndGetMessageCount](./endgetmessagecount/) | 等待异步操作完成。 |
| [EndGetMessageHeaders](./endgetmessageheaders/) | 等待异步操作完成。 |
| [EndGetMessageInfo](./endgetmessageinfo/) | 等待异步操作完成。 |
| [EndGetMessageSize](./endgetmessagesize/) | 等待异步操作完成。 |
| [EndGetMessageUniqueId](./endgetmessageuniqueid/) | 等待异步操作完成。 |
| [EndListMessages](./endlistmessages/) | 等待异步操作完成。 |
| [EndLoadMessageInfoList](./endloadmessageinfolist/) | 等待异步操作完成。 |
| [EndNoop](./endnoop/) | 等待异步操作完成。 |
| [EndSaveMessage](./endsavemessage/) | 等待异步操作完成。 |
| [EndUndeleteMessages](./endundeletemessages/) | 等待异步操作完成。 |
| [EndValidateCredentials](./endvalidatecredentials/) | 等待挂起的异步操作完成。 |
| [FetchMessage (4 overloads)](./fetchmessage/) | 获取消息 |
| [FetchMessages (4 overloads)](./fetchmessages/) | 获取消息 |
| [get_AllowedAuthentication](./get_allowedauthentication/) | 获取用户允许的身份验证类型的枚举 |
| [get_DefaultPort](./get_defaultport/) | 获取客户端的默认端口 |
| [get_Pool](./get_pool/) | 获取客户端的连接池 |
| [get_SupportedAuthentication](./get_supportedauthentication/) | 获取服务器支持的身份验证类型的枚举 |
| [GetMailboxInfo (4 overloads)](./getmailboxinfo/) | 获取邮箱状态信息 |
| [GetMailboxSize (2 overloads)](./getmailboxsize/) | 获取邮箱大小 |
| [GetMessageCount (4 overloads)](./getmessagecount/) | 获取消息计数 |
| [GetMessageHeaders (4 overloads)](./getmessageheaders/) | 获取消息头部 |
| [GetMessageInfo (8 overloads)](./getmessageinfo/) | 获取该消息的信息 |
| [GetMessageSize (4 overloads)](./getmessagesize/) | 获取消息大小 |
| [GetMessageUniqueId (2 overloads)](./getmessageuniqueid/) | 获取消息唯一标识 |
| [ListMessages (14 overloads)](./listmessages/) | 列出消息。获取每条消息的信息 |
| [LoadMessageInfoList (4 overloads)](./loadmessageinfolist/) | 加载 Pop3MessageInfo 列表 |
| [Noop (3 overloads)](./noop/) | “No operation” 命令 |
| [SaveMessage (8 overloads)](./savemessage/) | 获取并将消息保存为流 |
| [set_AllowedAuthentication](./set_allowedauthentication/) | 设置用户允许的身份验证类型的枚举 |
| [UndeleteMessages (2 overloads)](./undeletemessages/) | 取消删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。 |
| [ValidateCredentials (2 overloads)](./validatecredentials/) | 执行凭据验证 |

