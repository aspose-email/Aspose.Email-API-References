---
title: "Pop3Client"
second_title: "Aspose.Email for Java API 参考"
description: "允许应用程序通过使用邮局协议版本 3（POP3）访问和操作消息。"
type: docs
weight: 597
url: /zh/java/com.aspose.email/pop3client/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.EmailClient](../../com.aspose.email/emailclient)
```
public final class Pop3Client extends EmailClient
```

允许应用程序使用邮局协议版本 3（POP3）访问和操作邮件。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [Pop3Client()](#Pop3Client--) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host)](#Pop3Client-java.lang.String-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, short securityOptions)](#Pop3Client-java.lang.String-short-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, int port)](#Pop3Client-java.lang.String-int-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, int port, int securityOptions)](#Pop3Client-java.lang.String-int-int-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, String username, String password)](#Pop3Client-java.lang.String-java.lang.String-java.lang.String-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, String username, String password, int securityOptions)](#Pop3Client-java.lang.String-java.lang.String-java.lang.String-int-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, int port, String username, String password)](#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, int port, String username, String password, int securityOptions)](#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-int-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)](#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
| [Pop3Client(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)](#Pop3Client-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-) | 初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [beginCommitDeletes()](#beginCommitDeletes--) | 开始提交删除操作。 |
| [beginCommitDeletes(IConnection connection)](#beginCommitDeletes-com.aspose.email.IConnection-) | 开始提交删除操作。 |
| [beginCommitDeletes(IConnection connection, System.AsyncCallback callback)](#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始提交删除操作。 |
| [beginCommitDeletes(IConnection connection, System.AsyncCallback callback, Object state)](#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始提交删除操作。 |
| [beginCommitDeletes(System.AsyncCallback callback)](#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-) | 开始提交删除操作。 |
| [beginCommitDeletes(System.AsyncCallback callback, Object state)](#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始提交删除操作。 |
| [beginDeleteMessage(IConnection connection, int sequenceNumber)](#beginDeleteMessage-com.aspose.email.IConnection-int-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(IConnection connection, String uniqueId)](#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(int sequenceNumber)](#beginDeleteMessage-int-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback)](#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(String uniqueId)](#beginDeleteMessage-java.lang.String-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(String uniqueId, System.AsyncCallback callback)](#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessage(String uniqueId, System.AsyncCallback callback, Object state)](#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 异步开始 DeleteMessage 操作 |
| [beginDeleteMessages()](#beginDeleteMessages--) | 开始异步删除所有消息 |
| [beginDeleteMessages(IConnection connection)](#beginDeleteMessages-com.aspose.email.IConnection-) | 开始异步删除所有消息 |
| [beginDeleteMessages(IConnection connection, System.AsyncCallback callback)](#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始异步删除所有消息 |
| [beginDeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)](#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步删除所有消息 |
| [beginDeleteMessages(System.AsyncCallback callback)](#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-) | 开始异步删除所有消息 |
| [beginDeleteMessages(System.AsyncCallback callback, Object state)](#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步删除所有消息 |
| [beginFetchMessage(IConnection connection, int sequenceNumber)](#beginFetchMessage-com.aspose.email.IConnection-int-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(IConnection connection, String uniqueId)](#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(int sequenceNumber)](#beginFetchMessage-int-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(int sequenceNumber, System.AsyncCallback callback)](#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(String uniqueId)](#beginFetchMessage-java.lang.String-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(String uniqueId, System.AsyncCallback callback)](#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessage(String uniqueId, System.AsyncCallback callback, Object state)](#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessage 操作 |
| [beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)](#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)](#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)](#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers)](#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)](#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)](#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesByUids(IConnection connection, Iterable<String> uids)](#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback)](#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback, Object state)](#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesByUids(Iterable<String> uids)](#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback)](#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-) | 开始异步执行 FetchMessages 操作 |
| [beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback, Object state)](#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 FetchMessages 操作 |
| [beginGetMailboxInfo()](#beginGetMailboxInfo--) | 开始获取邮箱状态信息 |
| [beginGetMailboxInfo(IConnection connection)](#beginGetMailboxInfo-com.aspose.email.IConnection-) | 开始获取邮箱状态信息 |
| [beginGetMailboxInfo(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)](#beginGetMailboxInfo-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取邮箱状态信息 |
| [beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback)](#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始获取邮箱状态信息 |
| [beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback, Object state)](#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取邮箱状态信息 |
| [beginGetMailboxInfo(System.AsyncCallback callback)](#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-) | 开始获取邮箱状态信息 |
| [beginGetMailboxInfo(System.AsyncCallback callback, Object state)](#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取邮箱状态信息 |
| [beginGetMailboxSize()](#beginGetMailboxSize--) | 开始异步执行 GetMailboxSize 操作 |
| [beginGetMailboxSize(IConnection connection)](#beginGetMailboxSize-com.aspose.email.IConnection-) | 开始异步执行 GetMailboxSize 操作 |
| [beginGetMailboxSize(IConnection connection, System.AsyncCallback callback)](#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMailboxSize 操作 |
| [beginGetMailboxSize(IConnection connection, System.AsyncCallback callback, Object state)](#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMailboxSize 操作 |
| [beginGetMailboxSize(System.AsyncCallback callback)](#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMailboxSize 操作 |
| [beginGetMailboxSize(System.AsyncCallback callback, Object state)](#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMailboxSize 操作 |
| [beginGetMessageCount()](#beginGetMessageCount--) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(boolean closeTransaction)](#beginGetMessageCount-boolean-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback)](#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback, Object state)](#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(IConnection connection)](#beginGetMessageCount-com.aspose.email.IConnection-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(IConnection connection, boolean closeTransaction)](#beginGetMessageCount-com.aspose.email.IConnection-boolean-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback)](#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)](#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(IConnection connection, System.AsyncCallback callback)](#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(IConnection connection, System.AsyncCallback callback, Object state)](#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(System.AsyncCallback callback)](#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageCount(System.AsyncCallback callback, Object state)](#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageCount 操作 |
| [beginGetMessageHeaders(IConnection connection, int sequenceNumber)](#beginGetMessageHeaders-com.aspose.email.IConnection-int-) | 开始获取消息头部 |
| [beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | 开始获取消息头部 |
| [beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取消息头部 |
| [beginGetMessageHeaders(IConnection connection, String uniqueId)](#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-) | 开始获取消息头部 |
| [beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始获取消息头部 |
| [beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取消息头部 |
| [beginGetMessageHeaders(int sequenceNumber)](#beginGetMessageHeaders-int-) | 开始获取消息头部 |
| [beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-) | 开始获取消息头部 |
| [beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取消息头部 |
| [beginGetMessageHeaders(String uniqueId)](#beginGetMessageHeaders-java.lang.String-) | 开始获取消息头部 |
| [beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback)](#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始获取消息头部 |
| [beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取消息头部 |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber)](#beginGetMessageInfo-com.aspose.email.IConnection-int-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields)](#beginGetMessageInfo-com.aspose.email.IConnection-int-int-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, String uniqueId)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, String uniqueId, int fields)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(int sequenceNumber)](#beginGetMessageInfo-int-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(int sequenceNumber, int fields)](#beginGetMessageInfo-int-int-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(String uniqueId)](#beginGetMessageInfo-java.lang.String-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(String uniqueId, System.AsyncCallback callback)](#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(String uniqueId, int fields)](#beginGetMessageInfo-java.lang.String-int-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-) | 开始获取该消息的信息 |
| [beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取该消息的信息 |
| [beginGetMessageSize(IConnection connection, int sequenceNumber)](#beginGetMessageSize-com.aspose.email.IConnection-int-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(IConnection connection, String uniqueId)](#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(int sequenceNumber)](#beginGetMessageSize-int-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(String uniqueId)](#beginGetMessageSize-java.lang.String-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(String uniqueId, System.AsyncCallback callback)](#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageSize(String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 GetMessageSize 操作 |
| [beginGetMessageUniqueId(IConnection connection, int sequenceNumber)](#beginGetMessageUniqueId-com.aspose.email.IConnection-int-) | 开始获取消息唯一标识 |
| [beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | 开始获取消息唯一标识 |
| [beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取消息唯一标识 |
| [beginGetMessageUniqueId(int sequenceNumber)](#beginGetMessageUniqueId-int-) | 开始获取消息唯一标识 |
| [beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-) | 开始获取消息唯一标识 |
| [beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始获取消息唯一标识 |
| [beginListMessages()](#beginListMessages--) | 开始异步执行 ListMessages 操作 |
| [beginListMessages(IConnection connection)](#beginListMessages-com.aspose.email.IConnection-) | 开始异步执行 ListMessages 操作 |
| [beginListMessages(IConnection connection, MailQuery query)](#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-) | 开始异步执行 ListMessage 操作 |
| [beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback)](#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 ListMessage 操作 |
| [beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 ListMessage 操作 |
| [beginListMessages(IConnection connection, System.AsyncCallback callback)](#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 ListMessages 操作 |
| [beginListMessages(IConnection connection, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 ListMessages 操作 |
| [beginListMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 ListMessage 操作 |
| [beginListMessages(MailQuery query)](#beginListMessages-com.aspose.email.MailQuery-) | 开始异步执行 ListMessage 操作 |
| [beginListMessages(MailQuery query, System.AsyncCallback callback)](#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 ListMessage 操作 |
| [beginListMessages(MailQuery query, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 ListMessage 操作 |
| [beginListMessages(System.AsyncCallback callback)](#beginListMessages-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 ListMessages 操作 |
| [beginListMessages(System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 ListMessages 操作 |
| [beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)](#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)](#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)](#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)](#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)](#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)](#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)](#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)](#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步加载 Pop3MessageInfo 列表 |
| [beginNoop()](#beginNoop--) | 开始 'No operation' 命令。 |
| [beginNoop(IConnection connection)](#beginNoop-com.aspose.email.IConnection-) | 开始 'No operation' 命令。 |
| [beginNoop(IConnection connection, System.AsyncCallback callback)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始 'No operation' 命令。 |
| [beginNoop(IConnection connection, System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始 'No operation' 命令。 |
| [beginNoop(System.AsyncCallback callback)](#beginNoop-com.aspose.ms.System.AsyncCallback-) | 开始 'No operation' 命令。 |
| [beginNoop(System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始 'No operation' 命令。 |
| [beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)](#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream)](#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(int sequenceNumber, OutputStream outputStream)](#beginSaveMessage-int-java.io.OutputStream-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(String uniqueId, OutputStream outputStream)](#beginSaveMessage-java.lang.String-java.io.OutputStream-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | 开始异步执行 SaveMessage 操作 |
| [beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始异步执行 SaveMessage 操作 |
| [beginUndeleteMessages()](#beginUndeleteMessages--) | 开始恢复已删除的消息。 |
| [beginUndeleteMessages(IConnection connection)](#beginUndeleteMessages-com.aspose.email.IConnection-) | 开始恢复已删除的消息。 |
| [beginUndeleteMessages(IConnection connection, System.AsyncCallback callback)](#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始恢复已删除的消息。 |
| [beginUndeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)](#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始恢复已删除的消息。 |
| [beginUndeleteMessages(System.AsyncCallback callback)](#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-) | 开始恢复已删除的消息。 |
| [beginUndeleteMessages(System.AsyncCallback callback, Object state)](#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始恢复已删除的消息。 |
| [beginValidateCredentials()](#beginValidateCredentials--) | 开始执行凭据验证 |
| [beginValidateCredentials(IConnection connection)](#beginValidateCredentials-com.aspose.email.IConnection-) | 开始执行凭据验证 |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | 开始执行凭据验证 |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始执行凭据验证 |
| [beginValidateCredentials(System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-) | 开始执行凭据验证 |
| [beginValidateCredentials(System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | 开始执行凭据验证 |
| [bindIPEndPoint(BindIPEndPointHandler handler)](#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | 将 Socket 与本地端点关联。 |
| [cancelAsyncOperation(System.IAsyncResult asyncResult)](#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-) | 取消异步操作。 |
| [close()](#close--) |  |
| [commitDeletes()](#commitDeletes--) | 提交删除操作 |
| [commitDeletes(IConnection connection)](#commitDeletes-com.aspose.email.IConnection-) | 提交删除操作 |
| [commitDeletes(int sleep)](#commitDeletes-int-) | 提交删除操作 |
| [connectIPEndPoint(BindIPEndPointHandler handler)](#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | 将 Socket 与远程端点关联。 |
| [createConnection()](#createConnection--) | 为未绑定到线程的操作创建新的独立连接（非默认连接）。 |
| [createConnection(boolean createAsDefaultConnection)](#createConnection-boolean-) | 为操作创建新的（默认或独立）连接。 |
| [deleteMessage(IConnection connection, int sequenceNumber)](#deleteMessage-com.aspose.email.IConnection-int-) | 删除该消息 |
| [deleteMessage(IConnection connection, String uniqueId)](#deleteMessage-com.aspose.email.IConnection-java.lang.String-) | 删除该消息 |
| [deleteMessage(int sequenceNumber)](#deleteMessage-int-) | 删除该消息 |
| [deleteMessage(String uniqueId)](#deleteMessage-java.lang.String-) | 删除该消息 |
| [deleteMessages()](#deleteMessages--) | 删除所有消息 |
| [deleteMessages(IConnection connection)](#deleteMessages-com.aspose.email.IConnection-) | 删除所有消息 |
| [dispose()](#dispose--) | 完成与服务器的所有操作。 |
| [endCommitDeletes(System.IAsyncResult asyncResult)](#endCommitDeletes-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endDeleteMessage(System.IAsyncResult asyncResult)](#endDeleteMessage-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endDeleteMessages(System.IAsyncResult asyncResult)](#endDeleteMessages-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endFetchMessage(System.IAsyncResult asyncResult)](#endFetchMessage-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endFetchMessages(System.IAsyncResult asyncResult)](#endFetchMessages-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endGetMailboxInfo(System.IAsyncResult asyncResult)](#endGetMailboxInfo-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endGetMailboxSize(System.IAsyncResult asyncResult)](#endGetMailboxSize-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endGetMessageCount(System.IAsyncResult asyncResult)](#endGetMessageCount-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endGetMessageHeaders(System.IAsyncResult asyncResult)](#endGetMessageHeaders-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endGetMessageInfo(System.IAsyncResult asyncResult)](#endGetMessageInfo-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endGetMessageSize(System.IAsyncResult asyncResult)](#endGetMessageSize-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endGetMessageUniqueId(System.IAsyncResult asyncResult)](#endGetMessageUniqueId-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endListMessages(System.IAsyncResult asyncResult)](#endListMessages-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endLoadMessageInfoList(System.IAsyncResult asyncResult)](#endLoadMessageInfoList-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endNoop(System.IAsyncResult asyncResult)](#endNoop-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endSaveMessage(System.IAsyncResult asyncResult)](#endSaveMessage-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endUndeleteMessages(System.IAsyncResult asyncResult)](#endUndeleteMessages-com.aspose.ms.System.IAsyncResult-) | 等待异步操作完成。 |
| [endValidateCredentials(System.IAsyncResult asyncResult)](#endValidateCredentials-com.aspose.ms.System.IAsyncResult-) | 等待挂起的异步操作完成。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fetchMessage(IConnection connection, int sequenceNumber)](#fetchMessage-com.aspose.email.IConnection-int-) | 获取消息 |
| [fetchMessage(IConnection connection, String uniqueId)](#fetchMessage-com.aspose.email.IConnection-java.lang.String-) | 获取消息 |
| [fetchMessage(int sequenceNumber)](#fetchMessage-int-) | 获取消息 |
| [fetchMessage(String uniqueId)](#fetchMessage-java.lang.String-) | 获取消息 |
| [fetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)](#fetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | 获取多条消息 |
| [fetchMessagesBySequences(Iterable<Integer> sequenceNumbers)](#fetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--) | 获取多条消息 |
| [fetchMessagesByUids(IConnection connection, Iterable<String> uids)](#fetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--) | 获取多条消息 |
| [fetchMessagesByUids(Iterable<String> uids)](#fetchMessagesByUids-java.lang.Iterable-java.lang.String--) | 获取多条消息 |
| [getAccessToken()](#getAccessToken--) | 获取或设置访问令牌。 |
| [getAllowedAuthentication()](#getAllowedAuthentication--) | 获取或设置用户允许的身份验证类型枚举 |
| [getCapabilities()](#getCapabilities--) | 获取功能。 |
| [getClass()](#getClass--) |  |
| [getClientCertificates()](#getClientCertificates--) | 包含客户端证书集合 |
| [getConnectionAsgmtMode()](#getConnectionAsgmtMode--) | 获取或设置在多线程环境中定义连接分配模式的值。以下是连接类型：- 主连接是随邮件客户端一起创建和释放的连接，不能手动创建或释放。 |
| [getConnectionCheckupPeriod()](#getConnectionCheckupPeriod--) | 连接检查周期（毫秒）。 |
| [getConnectionState()](#getConnectionState--) | 获取连接的当前状态。 |
| [getConnectionsQuantity()](#getConnectionsQuantity--) | 获取或设置多连接模式下的连接数量 |
| [getCurrentConnection()](#getCurrentConnection--) | 根据 ConnectionAsgmtMode 选项获取当前连接 |
| [getDefaultPort()](#getDefaultPort--) | 获取客户端的默认端口 |
| [getEnableLogger()](#getEnableLogger--) | 获取或设置允许启用/禁用日志记录器的值 |
| [getGreetingTimeout()](#getGreetingTimeout--) | 获取或设置建立连接时使用的问候超时时间。 |
| [getHost()](#getHost--) | 获取或设置主机名。 |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getMailboxInfo()](#getMailboxInfo--) | 获取邮箱状态信息 |
| [getMailboxInfo(boolean closeTransaction)](#getMailboxInfo-boolean-) | 获取邮箱状态信息 |
| [getMailboxInfo(IConnection connection)](#getMailboxInfo-com.aspose.email.IConnection-) | 获取邮箱状态信息 |
| [getMailboxInfo(IConnection connection, boolean closeTransaction)](#getMailboxInfo-com.aspose.email.IConnection-boolean-) | 获取邮箱状态信息 |
| [getMailboxSize()](#getMailboxSize--) | 获取邮箱大小 |
| [getMailboxSize(IConnection connection)](#getMailboxSize-com.aspose.email.IConnection-) | 获取邮箱大小 |
| [getMessageCount()](#getMessageCount--) | 获取消息计数 |
| [getMessageCount(boolean closeTransaction)](#getMessageCount-boolean-) | 获取消息计数 |
| [getMessageCount(IConnection connection)](#getMessageCount-com.aspose.email.IConnection-) | 获取消息计数 |
| [getMessageCount(IConnection connection, boolean closeTransaction)](#getMessageCount-com.aspose.email.IConnection-boolean-) | 获取消息计数 |
| [getMessageHeaders(IConnection connection, int sequenceNumber)](#getMessageHeaders-com.aspose.email.IConnection-int-) | 获取消息头部 |
| [getMessageHeaders(IConnection connection, String uniqueId)](#getMessageHeaders-com.aspose.email.IConnection-java.lang.String-) | 获取消息头部 |
| [getMessageHeaders(int sequenceNumber)](#getMessageHeaders-int-) | 获取消息头部 |
| [getMessageHeaders(String uniqueId)](#getMessageHeaders-java.lang.String-) | 获取消息头部 |
| [getMessageInfo(IConnection connection, int sequenceNumber)](#getMessageInfo-com.aspose.email.IConnection-int-) | 获取该消息的信息 |
| [getMessageInfo(IConnection connection, int sequenceNumber, int fields)](#getMessageInfo-com.aspose.email.IConnection-int-int-) | 获取该消息的信息 |
| [getMessageInfo(IConnection connection, String uniqueId)](#getMessageInfo-com.aspose.email.IConnection-java.lang.String-) | 获取该消息的信息 |
| [getMessageInfo(IConnection connection, String uniqueId, int fields)](#getMessageInfo-com.aspose.email.IConnection-java.lang.String-int-) | 获取该消息的信息 |
| [getMessageInfo(int sequenceNumber)](#getMessageInfo-int-) | 获取该消息的信息 |
| [getMessageInfo(int sequenceNumber, int fields)](#getMessageInfo-int-int-) | 获取该消息的信息 |
| [getMessageInfo(String uniqueId)](#getMessageInfo-java.lang.String-) | 获取该消息的信息 |
| [getMessageInfo(String uniqueId, int fields)](#getMessageInfo-java.lang.String-int-) | 获取该消息的信息 |
| [getMessageSize(IConnection connection, int sequenceNumber)](#getMessageSize-com.aspose.email.IConnection-int-) | 获取消息大小 |
| [getMessageSize(IConnection connection, String uniqueId)](#getMessageSize-com.aspose.email.IConnection-java.lang.String-) | 获取消息大小 |
| [getMessageSize(int sequenceNumber)](#getMessageSize-int-) | 获取消息大小 |
| [getMessageSize(String uniqueId)](#getMessageSize-java.lang.String-) | 获取消息大小 |
| [getMessageUniqueId(IConnection connection, int sequenceNumber)](#getMessageUniqueId-com.aspose.email.IConnection-int-) | 获取消息唯一标识 |
| [getMessageUniqueId(int sequenceNumber)](#getMessageUniqueId-int-) | 获取消息唯一标识 |
| [getPassword()](#getPassword--) | 获取或设置密码。 |
| [getPort()](#getPort--) | 获取或设置端口。 |
| [getProxy()](#getProxy--) | 获取或设置客户端的代理 |
| [getSecurityOptions()](#getSecurityOptions--) | 邮件客户端的安全模式 |
| [getSupportedAuthentication()](#getSupportedAuthentication--) | 获取服务器支持的身份验证类型的枚举 |
| [getSupportedEncryption()](#getSupportedEncryption--) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [getTimeout()](#getTimeout--) | 获取或设置邮件操作的超时时间 |
| [getTokenProvider()](#getTokenProvider--) | 获取或设置用于检索访问令牌的 TokenProvider。 |
| [getUseAuthentication()](#getUseAuthentication--) | 指示是否使用身份验证。 |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | 获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。 |
| [getUseMultiConnection()](#getUseMultiConnection--) | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。 |
| [getUsePipelining()](#getUsePipelining--) | 获取或设置指示是否启用流水线模式的对象。 |
| [getUsername()](#getUsername--) | 获取或设置用户名。 |
| [hashCode()](#hashCode--) |  |
| [listMessages()](#listMessages--) | 列出消息。 |
| [listMessages(boolean closeTransaction)](#listMessages-boolean-) | 列出消息。 |
| [listMessages(IConnection connection)](#listMessages-com.aspose.email.IConnection-) | 列出消息。 |
| [listMessages(IConnection connection, boolean closeTransaction)](#listMessages-com.aspose.email.IConnection-boolean-) | 列出消息。 |
| [listMessages(IConnection connection, MailQuery query)](#listMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-) | 列出消息。 |
| [listMessages(IConnection connection, int fields)](#listMessages-com.aspose.email.IConnection-int-) | 列出消息。 |
| [listMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query)](#listMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-) | 列出消息。 |
| [listMessages(MailQuery query)](#listMessages-com.aspose.email.MailQuery-) | 列出消息。 |
| [listMessages(int fields)](#listMessages-int-) | 列出消息。 |
| [listMessages(int fields, boolean closeTransaction, MailQuery query)](#listMessages-int-boolean-com.aspose.email.MailQuery-) | 列出消息。 |
| [listMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumberLst)](#listMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | 列出消息。 |
| [listMessagesBySequences(Iterable<Integer> sequenceNumberLst)](#listMessagesBySequences-java.lang.Iterable-java.lang.Integer--) | 列出消息。 |
| [listMessagesByUids(IConnection connection, Iterable<String> uniqueIdLst)](#listMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--) | 列出消息。 |
| [listMessagesByUids(Iterable<String> uniqueIdLst)](#listMessagesByUids-java.lang.Iterable-java.lang.String--) | 列出消息。 |
| [loadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)](#loadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | 加载 Pop3MessageInfo 列表 |
| [loadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)](#loadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | 加载 Pop3MessageInfo 列表 |
| [loadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)](#loadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | 加载 Pop3MessageInfo 列表 |
| [loadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)](#loadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--) | 加载 Pop3MessageInfo 列表 |
| [noop()](#noop--) | “No operation” 命令 |
| [noop(IConnection connection)](#noop-com.aspose.email.IConnection-) | “No operation” 命令 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | 将日志设置重置为默认值. |
| [saveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)](#saveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-) | 获取并将消息保存为流 |
| [saveMessage(IConnection connection, int sequenceNumber, String fileName)](#saveMessage-com.aspose.email.IConnection-int-java.lang.String-) | 获取并将消息保存到文件 |
| [saveMessage(IConnection connection, String uniqueId, OutputStream outputStream)](#saveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-) | 获取并将消息保存为流 |
| [saveMessage(IConnection connection, String uniqueId, String fileName)](#saveMessage-com.aspose.email.IConnection-java.lang.String-java.lang.String-) | 获取并将消息保存到文件 |
| [saveMessage(int sequenceNumber, OutputStream outputStream)](#saveMessage-int-java.io.OutputStream-) | 获取并将消息保存为流 |
| [saveMessage(int sequenceNumber, String fileName)](#saveMessage-int-java.lang.String-) | 获取并将消息保存到文件 |
| [saveMessage(String uniqueId, OutputStream outputStream)](#saveMessage-java.lang.String-java.io.OutputStream-) | 获取并将消息保存为流 |
| [saveMessage(String uniqueId, String fileName)](#saveMessage-java.lang.String-java.lang.String-) | 获取并将消息保存到文件 |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | 获取或设置访问令牌。 |
| [setAllowedAuthentication(long value)](#setAllowedAuthentication-long-) | 获取或设置用户允许的身份验证类型枚举 |
| [setConnectionAsgmtMode(int value)](#setConnectionAsgmtMode-int-) | 获取或设置在多线程环境中定义连接分配模式的值。以下是连接类型：- 主连接是随邮件客户端一起创建和释放的连接，不能手动创建或释放。 |
| [setConnectionCheckupPeriod(int value)](#setConnectionCheckupPeriod-int-) | 连接检查周期（毫秒）。 |
| [setConnectionsQuantity(int value)](#setConnectionsQuantity-int-) | 获取或设置多连接模式下的连接数量 |
| [setEnableLogger(boolean value)](#setEnableLogger-boolean-) | 获取或设置允许启用/禁用日志记录器的值 |
| [setGreetingTimeout(int value)](#setGreetingTimeout-int-) | 获取或设置建立连接时使用的问候超时时间。 |
| [setHost(String value)](#setHost-java.lang.String-) | 获取或设置主机名。 |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setLogFileName(String value, boolean showDebugLog)](#setLogFileName-java.lang.String-boolean-) | 获取或设置日志文件名 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 获取或设置密码。 |
| [setPort(int value)](#setPort-int-) | 获取或设置端口。 |
| [setProxy(Proxy value)](#setProxy-com.aspose.email.Proxy-) | 获取或设置客户端的代理 |
| [setSecurityOptions(int value)](#setSecurityOptions-int-) | 邮件客户端的安全模式 |
| [setShowCredentialsInLog(boolean value)](#setShowCredentialsInLog-boolean-) | 设置指示是否在日志中显示凭据的值。 |
| [setSocketsLayerVersion2(boolean value)](#setSocketsLayerVersion2-boolean-) | 设置指示是否使用套接字层版本 2 的值。 |
| [setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)](#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-) | 禁用套接字层版本 2 的 SSL 证书验证 |
| [setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)](#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-) | 为套接字层版本 2 设置 SSL 套接字工厂 |
| [setSupportedEncryption(int value)](#setSupportedEncryption-int-) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [setSupportedEncryptionUnsafe(int value)](#setSupportedEncryptionUnsafe-int-) | 定义要使用的 SSL/TLS 加密协议版本。 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置邮件操作的超时时间 |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | 获取或设置用于检索访问令牌的 TokenProvider。 |
| [setUseAuthentication(boolean value)](#setUseAuthentication-boolean-) | 指示是否使用身份验证。 |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | 获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。 |
| [setUseMultiConnection(int value)](#setUseMultiConnection-int-) | 获取或设置指示客户端在高负载操作中是否需要使用多个连接的值。 |
| [setUsePipelining(PipeliningStatus value)](#setUsePipelining-com.aspose.email.PipeliningStatus-) | 获取或设置指示是否启用流水线模式的对象。 |
| [setUsername(String value)](#setUsername-java.lang.String-) | 获取或设置用户名。 |
| [toString()](#toString--) |  |
| [undeleteMessages()](#undeleteMessages--) | 恢复删除的消息。 |
| [undeleteMessages(IConnection connection)](#undeleteMessages-com.aspose.email.IConnection-) | 恢复删除的消息。 |
| [usePasswordQuotes(boolean value)](#usePasswordQuotes-boolean-) | 设置指示在包含特殊字符的登录密码语法中是否使用引号的值。 |
| [validateCredentials()](#validateCredentials--) | 执行凭据验证 |
| [validateCredentials(IConnection connection)](#validateCredentials-com.aspose.email.IConnection-) | 执行凭据验证 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Pop3Client() {#Pop3Client--}
```
public Pop3Client()
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

### Pop3Client(String host) {#Pop3Client-java.lang.String-}
```
public Pop3Client(String host)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |

### Pop3Client(String host, short securityOptions) {#Pop3Client-java.lang.String-short-}
```
public Pop3Client(String host, short securityOptions)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| securityOptions | short | 邮件客户端的安全模式 |

### Pop3Client(String host, int port) {#Pop3Client-java.lang.String-int-}
```
public Pop3Client(String host, int port)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| 端口 | int | 端口号 |

### Pop3Client(String host, int port, int securityOptions) {#Pop3Client-java.lang.String-int-int-}
```
public Pop3Client(String host, int port, int securityOptions)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| 端口 | int | 端口号 |
| securityOptions | int | 邮件客户端的安全模式 |

### Pop3Client(String host, String username, String password) {#Pop3Client-java.lang.String-java.lang.String-java.lang.String-}
```
public Pop3Client(String host, String username, String password)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |

### Pop3Client(String host, String username, String password, int securityOptions) {#Pop3Client-java.lang.String-java.lang.String-java.lang.String-int-}
```
public Pop3Client(String host, String username, String password, int securityOptions)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |
| securityOptions | int | 邮件客户端的安全模式 |

### Pop3Client(String host, int port, String username, String password) {#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-}
```
public Pop3Client(String host, int port, String username, String password)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| 端口 | int | 端口号 |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |

### Pop3Client(String host, int port, String username, String password, int securityOptions) {#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-int-}
```
public Pop3Client(String host, int port, String username, String password, int securityOptions)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| 端口 | int | 端口号 |
| username | java.lang.String | 用户名 |
| 密码 | java.lang.String | 密码 |
| securityOptions | int | 邮件客户端的安全模式 |

### Pop3Client(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions) {#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-}
```
public Pop3Client(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| 端口 | int | 端口号 |
| username | java.lang.String | 用户名 |
| authInfo | java.lang.String | 用户密码或 XOAUTH2 访问令牌 |
| useOAuth | boolean | 定义是否使用 SASL XOAUTH2 机制登录服务器 |
| securityOptions | int | 邮件客户端的安全模式 |

### Pop3Client(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions) {#Pop3Client-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-}
```
public Pop3Client(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)
```


初始化 [Pop3Client](../../com.aspose.email/pop3client) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主机 | java.lang.String | 主机名 |
| 端口 | int | 端口号 |
| username | java.lang.String | 用户名 |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider 用于检索访问令牌。 |
| securityOptions | int | 邮件客户端的安全模式 |

### beginCommitDeletes() {#beginCommitDeletes--}
```
public final System.IAsyncResult beginCommitDeletes()
```


开始提交删除操作。

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginCommitDeletes(IConnection connection) {#beginCommitDeletes-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginCommitDeletes(IConnection connection)
```


开始提交删除操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginCommitDeletes(IConnection connection, System.AsyncCallback callback) {#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginCommitDeletes(IConnection connection, System.AsyncCallback callback)
```


开始提交删除操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginCommitDeletes(IConnection connection, System.AsyncCallback callback, Object state) {#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginCommitDeletes(IConnection connection, System.AsyncCallback callback, Object state)
```


开始提交删除操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginCommitDeletes(System.AsyncCallback callback) {#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginCommitDeletes(System.AsyncCallback callback)
```


开始提交删除操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginCommitDeletes(System.AsyncCallback callback, Object state) {#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginCommitDeletes(System.AsyncCallback callback, Object state)
```


开始提交删除操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(IConnection connection, int sequenceNumber) {#beginDeleteMessage-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, int sequenceNumber)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | sequenceNumber | int | 消息的序列号 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
|  | callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
|  | state | java.lang.Object | 状态。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(IConnection connection, String uniqueId) {#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, String uniqueId)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | uniqueId | java.lang.String | 消息的唯一标识符 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
|  | callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
|  | state | java.lang.Object | 状态。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(int sequenceNumber) {#beginDeleteMessage-int-}
```
public final System.IAsyncResult beginDeleteMessage(int sequenceNumber)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | sequenceNumber | int | 消息的序列号 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback) {#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
|  | callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback, Object state)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
|  | state | java.lang.Object | 状态。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(String uniqueId) {#beginDeleteMessage-java.lang.String-}
```
public final System.IAsyncResult beginDeleteMessage(String uniqueId)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | uniqueId | java.lang.String | 消息的唯一标识符 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(String uniqueId, System.AsyncCallback callback) {#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(String uniqueId, System.AsyncCallback callback)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
|  | callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessage(String uniqueId, System.AsyncCallback callback, Object state) {#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(String uniqueId, System.AsyncCallback callback, Object state)
```


异步开始 DeleteMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
|  | state | java.lang.Object | 状态。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessages() {#beginDeleteMessages--}
```
public final System.IAsyncResult beginDeleteMessages()
```


开始异步删除所有消息

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。
### beginDeleteMessages(IConnection connection) {#beginDeleteMessages-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginDeleteMessages(IConnection connection)
```


开始异步删除所有消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessages(IConnection connection, System.AsyncCallback callback) {#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessages(IConnection connection, System.AsyncCallback callback)
```


开始异步删除所有消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessages(IConnection connection, System.AsyncCallback callback, Object state) {#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)
```


开始异步删除所有消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
|  | state | java.lang.Object | 状态。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessages(System.AsyncCallback callback) {#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessages(System.AsyncCallback callback)
```


开始异步删除所有消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginDeleteMessages(System.AsyncCallback callback, Object state) {#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessages(System.AsyncCallback callback, Object state)
```


开始异步删除所有消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
|  | state | java.lang.Object | 状态。 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(IConnection connection, int sequenceNumber) {#beginFetchMessage-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, int sequenceNumber)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(IConnection connection, String uniqueId) {#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, String uniqueId)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(int sequenceNumber) {#beginFetchMessage-int-}
```
public final System.IAsyncResult beginFetchMessage(int sequenceNumber)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(int sequenceNumber, System.AsyncCallback callback) {#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(int sequenceNumber, System.AsyncCallback callback)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(String uniqueId) {#beginFetchMessage-java.lang.String-}
```
public final System.IAsyncResult beginFetchMessage(String uniqueId)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(String uniqueId, System.AsyncCallback callback) {#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(String uniqueId, System.AsyncCallback callback)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessage(String uniqueId, System.AsyncCallback callback, Object state) {#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(String uniqueId, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers) {#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback) {#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state) {#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers) {#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback) {#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state) {#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesByUids(IConnection connection, Iterable<String> uids) {#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--}
```
public final System.IAsyncResult beginFetchMessagesByUids(IConnection connection, Iterable<String> uids)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback) {#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback, Object state) {#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesByUids(Iterable<String> uids) {#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--}
```
public final System.IAsyncResult beginFetchMessagesByUids(Iterable<String> uids)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback) {#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback, Object state) {#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback, Object state)
```


开始异步执行 FetchMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxInfo() {#beginGetMailboxInfo--}
```
public final System.IAsyncResult beginGetMailboxInfo()
```


开始获取邮箱状态信息

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxInfo(IConnection connection) {#beginGetMailboxInfo-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection)
```


开始获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxInfo(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state) {#beginGetMailboxInfo-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)
```


开始获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback) {#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback)
```


开始获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback, Object state) {#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback, Object state)
```


开始获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxInfo(System.AsyncCallback callback) {#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxInfo(System.AsyncCallback callback)
```


开始获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxInfo(System.AsyncCallback callback, Object state) {#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxInfo(System.AsyncCallback callback, Object state)
```


开始获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxSize() {#beginGetMailboxSize--}
```
public final System.IAsyncResult beginGetMailboxSize()
```


开始异步执行 GetMailboxSize 操作

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxSize(IConnection connection) {#beginGetMailboxSize-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginGetMailboxSize(IConnection connection)
```


开始异步执行 GetMailboxSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxSize(IConnection connection, System.AsyncCallback callback) {#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxSize(IConnection connection, System.AsyncCallback callback)
```


开始异步执行 GetMailboxSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxSize(IConnection connection, System.AsyncCallback callback, Object state) {#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxSize(IConnection connection, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMailboxSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxSize(System.AsyncCallback callback) {#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxSize(System.AsyncCallback callback)
```


开始异步执行 GetMailboxSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMailboxSize(System.AsyncCallback callback, Object state) {#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxSize(System.AsyncCallback callback, Object state)
```


开始异步执行 GetMailboxSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount() {#beginGetMessageCount--}
```
public final System.IAsyncResult beginGetMessageCount()
```


开始异步执行 GetMessageCount 操作

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(boolean closeTransaction) {#beginGetMessageCount-boolean-}
```
public final System.IAsyncResult beginGetMessageCount(boolean closeTransaction)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback) {#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback, Object state) {#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(IConnection connection) {#beginGetMessageCount-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(IConnection connection, boolean closeTransaction) {#beginGetMessageCount-com.aspose.email.IConnection-boolean-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, boolean closeTransaction)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback) {#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state) {#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(IConnection connection, System.AsyncCallback callback) {#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, System.AsyncCallback callback)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(IConnection connection, System.AsyncCallback callback, Object state) {#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(System.AsyncCallback callback) {#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(System.AsyncCallback callback)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageCount(System.AsyncCallback callback, Object state) {#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageCount 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(IConnection connection, int sequenceNumber) {#beginGetMessageHeaders-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, int sequenceNumber)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(IConnection connection, String uniqueId) {#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, String uniqueId)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(int sequenceNumber) {#beginGetMessageHeaders-int-}
```
public final System.IAsyncResult beginGetMessageHeaders(int sequenceNumber)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(String uniqueId) {#beginGetMessageHeaders-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageHeaders(String uniqueId)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback) {#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback, Object state)
```


开始获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, int sequenceNumber) {#beginGetMessageInfo-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields) {#beginGetMessageInfo-com.aspose.email.IConnection-int-int-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, String uniqueId) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, String uniqueId, int fields) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, int fields)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(int sequenceNumber) {#beginGetMessageInfo-int-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(int sequenceNumber, int fields) {#beginGetMessageInfo-int-int-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, int fields)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(String uniqueId) {#beginGetMessageInfo-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(String uniqueId, System.AsyncCallback callback) {#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(String uniqueId, int fields) {#beginGetMessageInfo-java.lang.String-int-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, int fields)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback, Object state)
```


开始获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(IConnection connection, int sequenceNumber) {#beginGetMessageSize-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, int sequenceNumber)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(IConnection connection, String uniqueId) {#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, String uniqueId)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(int sequenceNumber) {#beginGetMessageSize-int-}
```
public final System.IAsyncResult beginGetMessageSize(int sequenceNumber)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(String uniqueId) {#beginGetMessageSize-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageSize(String uniqueId)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(String uniqueId, System.AsyncCallback callback) {#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(String uniqueId, System.AsyncCallback callback)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageSize(String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(String uniqueId, System.AsyncCallback callback, Object state)
```


开始异步执行 GetMessageSize 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageUniqueId(IConnection connection, int sequenceNumber) {#beginGetMessageUniqueId-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageUniqueId(IConnection connection, int sequenceNumber)
```


开始获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


开始获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageUniqueId(int sequenceNumber) {#beginGetMessageUniqueId-int-}
```
public final System.IAsyncResult beginGetMessageUniqueId(int sequenceNumber)
```


开始获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback)
```


开始获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback, Object state)
```


开始获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages() {#beginListMessages--}
```
public final System.IAsyncResult beginListMessages()
```


开始异步执行 ListMessages 操作

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(IConnection connection) {#beginListMessages-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginListMessages(IConnection connection)
```


开始异步执行 ListMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(IConnection connection, MailQuery query) {#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, MailQuery query)
```


开始异步执行 ListMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示搜索查询。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback) {#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback)
```


开始异步执行 ListMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback, Object state)
```


开始异步执行 ListMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(IConnection connection, System.AsyncCallback callback) {#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, System.AsyncCallback callback)
```


开始异步执行 ListMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(IConnection connection, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, System.AsyncCallback callback, Object state)
```


开始异步执行 ListMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query, System.AsyncCallback callback, Object state)
```


开始异步执行 ListMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| fields | int | 我们想获取的字段 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(MailQuery query) {#beginListMessages-com.aspose.email.MailQuery-}
```
public final System.IAsyncResult beginListMessages(MailQuery query)
```


开始异步执行 ListMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示搜索查询。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(MailQuery query, System.AsyncCallback callback) {#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(MailQuery query, System.AsyncCallback callback)
```


开始异步执行 ListMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(MailQuery query, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(MailQuery query, System.AsyncCallback callback, Object state)
```


开始异步执行 ListMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(System.AsyncCallback callback) {#beginListMessages-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(System.AsyncCallback callback)
```


开始异步执行 ListMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginListMessages(System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(System.AsyncCallback callback, Object state)
```


开始异步执行 ListMessages 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList) {#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final System.IAsyncResult beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 要加载的消息信息列表 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback) {#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 要加载的消息信息列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 要加载的消息信息列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList) {#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final System.IAsyncResult beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 要加载的消息信息列表 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback) {#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 要加载的消息信息列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 要加载的消息信息列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList) {#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback) {#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList) {#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback) {#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)
```


开始异步加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop() {#beginNoop--}
```
public final System.IAsyncResult beginNoop()
```


开始 'No operation' 命令。

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(IConnection connection) {#beginNoop-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginNoop(IConnection connection)
```


开始 'No operation' 命令。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(IConnection connection, System.AsyncCallback callback) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback)
```


开始 'No operation' 命令。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(IConnection connection, System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback, Object state)
```


开始 'No operation' 命令。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(System.AsyncCallback callback) {#beginNoop-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback)
```


开始 'No operation' 命令。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginNoop(System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback, Object state)
```


开始 'No operation' 命令。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream) {#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream) {#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(int sequenceNumber, OutputStream outputStream) {#beginSaveMessage-int-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(int sequenceNumber, OutputStream outputStream)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(String uniqueId, OutputStream outputStream) {#beginSaveMessage-java.lang.String-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(String uniqueId, OutputStream outputStream)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


开始异步执行 SaveMessage 操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginUndeleteMessages() {#beginUndeleteMessages--}
```
public final System.IAsyncResult beginUndeleteMessages()
```


开始撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginUndeleteMessages(IConnection connection) {#beginUndeleteMessages-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginUndeleteMessages(IConnection connection)
```


开始撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginUndeleteMessages(IConnection connection, System.AsyncCallback callback) {#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginUndeleteMessages(IConnection connection, System.AsyncCallback callback)
```


开始撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginUndeleteMessages(IConnection connection, System.AsyncCallback callback, Object state) {#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginUndeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)
```


开始撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginUndeleteMessages(System.AsyncCallback callback) {#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginUndeleteMessages(System.AsyncCallback callback)
```


开始撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginUndeleteMessages(System.AsyncCallback callback, Object state) {#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginUndeleteMessages(System.AsyncCallback callback, Object state)
```


开始撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials() {#beginValidateCredentials--}
```
public final System.IAsyncResult beginValidateCredentials()
```


开始执行凭据验证

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(IConnection connection) {#beginValidateCredentials-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### beginValidateCredentials(System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback, Object state)
```


开始执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | 引用在相应的异步操作完成时要调用的方法。 |
| state | java.lang.Object | 状态。 |

**Returns:**
com.aspose.ms.System.IAsyncResult - 表示异步操作状态的 IAsyncResult。
### bindIPEndPoint(BindIPEndPointHandler handler) {#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void bindIPEndPoint(BindIPEndPointHandler handler)
```


将 Socket 与本地端点关联。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### cancelAsyncOperation(System.IAsyncResult asyncResult) {#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-}
```
public final void cancelAsyncOperation(System.IAsyncResult asyncResult)
```


取消异步操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 定义要取消的异步操作。 |

### close() {#close--}
```
public void close()
```




### commitDeletes() {#commitDeletes--}
```
public final void commitDeletes()
```


提交删除操作

### commitDeletes(IConnection connection) {#commitDeletes-com.aspose.email.IConnection-}
```
public final void commitDeletes(IConnection connection)
```


提交删除操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

### commitDeletes(int sleep) {#commitDeletes-int-}
```
public final void commitDeletes(int sleep)
```


提交删除操作

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sleep | int | 以毫秒为单位的超时时间 |

### connectIPEndPoint(BindIPEndPointHandler handler) {#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void connectIPEndPoint(BindIPEndPointHandler handler)
```


将 Socket 与远程端点关联。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### createConnection() {#createConnection--}
```
public IConnection createConnection()
```


为未关联线程的操作创建新的独立连接（非默认连接）。此方法的调用方式类似于调用 CreateConnection(createAsDefaultConnection = false)。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### createConnection(boolean createAsDefaultConnection) {#createConnection-boolean-}
```
public IConnection createConnection(boolean createAsDefaultConnection)
```


为操作创建新的（默认或独立）连接。请参阅 EmailClient.ConnectionAsgmtMode 属性的文档获取更多信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| createAsDefaultConnection | boolean | 指示是否必须为当前线程创建默认连接 |

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### deleteMessage(IConnection connection, int sequenceNumber) {#deleteMessage-com.aspose.email.IConnection-int-}
```
public final void deleteMessage(IConnection connection, int sequenceNumber)
```


删除该消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | sequenceNumber | int | 消息的序列号 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

### deleteMessage(IConnection connection, String uniqueId) {#deleteMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final void deleteMessage(IConnection connection, String uniqueId)
```


删除该消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | uniqueId | java.lang.String | 消息的唯一标识符 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

### deleteMessage(int sequenceNumber) {#deleteMessage-int-}
```
public final void deleteMessage(int sequenceNumber)
```


删除该消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | sequenceNumber | int | 消息的序列号 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

### deleteMessage(String uniqueId) {#deleteMessage-java.lang.String-}
```
public final void deleteMessage(String uniqueId)
```


删除该消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | uniqueId | java.lang.String | 消息的唯一标识符 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

### deleteMessages() {#deleteMessages--}
```
public final void deleteMessages()
```


删除所有消息

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。

### deleteMessages(IConnection connection) {#deleteMessages-com.aspose.email.IConnection-}
```
public final void deleteMessages(IConnection connection)
```


删除所有消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

--------------------

POP3 服务器将消息标记为已删除。POP3 服务器实际上在 POP3 会话进入 UPDATE 状态之前不会删除该消息。 |

### dispose() {#dispose--}
```
public void dispose()
```


完成与服务器的所有操作。

### endCommitDeletes(System.IAsyncResult asyncResult) {#endCommitDeletes-com.aspose.ms.System.IAsyncResult-}
```
public final void endCommitDeletes(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endDeleteMessage(System.IAsyncResult asyncResult) {#endDeleteMessage-com.aspose.ms.System.IAsyncResult-}
```
public final void endDeleteMessage(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endDeleteMessages(System.IAsyncResult asyncResult) {#endDeleteMessages-com.aspose.ms.System.IAsyncResult-}
```
public final void endDeleteMessages(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endFetchMessage(System.IAsyncResult asyncResult) {#endFetchMessage-com.aspose.ms.System.IAsyncResult-}
```
public final MailMessage endFetchMessage(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### endFetchMessages(System.IAsyncResult asyncResult) {#endFetchMessages-com.aspose.ms.System.IAsyncResult-}
```
public final Iterable<MailMessage> endFetchMessages(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - [MailMessage](../../com.aspose.email/mailmessage) 对象的列表
### endGetMailboxInfo(System.IAsyncResult asyncResult) {#endGetMailboxInfo-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MailboxInfo endGetMailboxInfo(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### endGetMailboxSize(System.IAsyncResult asyncResult) {#endGetMailboxSize-com.aspose.ms.System.IAsyncResult-}
```
public final long endGetMailboxSize(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
long - 邮箱大小（字节）
### endGetMessageCount(System.IAsyncResult asyncResult) {#endGetMessageCount-com.aspose.ms.System.IAsyncResult-}
```
public final int endGetMessageCount(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
int - 消息数量
### endGetMessageHeaders(System.IAsyncResult asyncResult) {#endGetMessageHeaders-com.aspose.ms.System.IAsyncResult-}
```
public final HeaderCollection endGetMessageHeaders(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection)
### endGetMessageInfo(System.IAsyncResult asyncResult) {#endGetMessageInfo-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MessageInfo endGetMessageInfo(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo)
### endGetMessageSize(System.IAsyncResult asyncResult) {#endGetMessageSize-com.aspose.ms.System.IAsyncResult-}
```
public final long endGetMessageSize(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
long - 消息大小（字节）
### endGetMessageUniqueId(System.IAsyncResult asyncResult) {#endGetMessageUniqueId-com.aspose.ms.System.IAsyncResult-}
```
public final String endGetMessageUniqueId(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult |  |

**Returns:**
java.lang.String - 表示消息 uid 的字符串
### endListMessages(System.IAsyncResult asyncResult) {#endListMessages-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MessageInfoCollection endListMessages(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Returns collection of Pop3MessageInfo
### endLoadMessageInfoList(System.IAsyncResult asyncResult) {#endLoadMessageInfoList-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MessageInfoCollection endLoadMessageInfoList(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### endNoop(System.IAsyncResult asyncResult) {#endNoop-com.aspose.ms.System.IAsyncResult-}
```
public final void endNoop(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endSaveMessage(System.IAsyncResult asyncResult) {#endSaveMessage-com.aspose.ms.System.IAsyncResult-}
```
public final void endSaveMessage(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endUndeleteMessages(System.IAsyncResult asyncResult) {#endUndeleteMessages-com.aspose.ms.System.IAsyncResult-}
```
public final void endUndeleteMessages(System.IAsyncResult asyncResult)
```


等待异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

### endValidateCredentials(System.IAsyncResult asyncResult) {#endValidateCredentials-com.aspose.ms.System.IAsyncResult-}
```
public final boolean endValidateCredentials(System.IAsyncResult asyncResult)
```


等待挂起的异步操作完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | 要等待的挂起异步请求的引用。 |

**Returns:**
boolean - 如果身份验证成功则为 True，否则为 false。
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### fetchMessage(IConnection connection, int sequenceNumber) {#fetchMessage-com.aspose.email.IConnection-int-}
```
public final MailMessage fetchMessage(IConnection connection, int sequenceNumber)
```


获取消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessage(IConnection connection, String uniqueId) {#fetchMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final MailMessage fetchMessage(IConnection connection, String uniqueId)
```


获取消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessage(int sequenceNumber) {#fetchMessage-int-}
```
public final MailMessage fetchMessage(int sequenceNumber)
```


获取消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessage(String uniqueId) {#fetchMessage-java.lang.String-}
```
public final MailMessage fetchMessage(String uniqueId)
```


获取消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers) {#fetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final Iterable<MailMessage> fetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)
```


获取多条消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> | 消息的序列号 |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - [MailMessage](../../com.aspose.email/mailmessage) 对象的列表
### fetchMessagesBySequences(Iterable<Integer> sequenceNumbers) {#fetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--}
```
public final Iterable<MailMessage> fetchMessagesBySequences(Iterable<Integer> sequenceNumbers)
```


获取多条消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> | 消息的序列号 |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - [MailMessage](../../com.aspose.email/mailmessage) 对象的列表
### fetchMessagesByUids(IConnection connection, Iterable<String> uids) {#fetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--}
```
public final Iterable<MailMessage> fetchMessagesByUids(IConnection connection, Iterable<String> uids)
```


获取多条消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - [MailMessage](../../com.aspose.email/mailmessage) 对象的列表
### fetchMessagesByUids(Iterable<String> uids) {#fetchMessagesByUids-java.lang.Iterable-java.lang.String--}
```
public final Iterable<MailMessage> fetchMessagesByUids(Iterable<String> uids)
```


获取多条消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | 消息的序列号 |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - [MailMessage](../../com.aspose.email/mailmessage) 对象的列表
### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


获取或设置访问令牌。

Value: 表示访问令牌的字符串。

**Returns:**
java.lang.String
### getAllowedAuthentication() {#getAllowedAuthentication--}
```
public final long getAllowedAuthentication()
```


获取或设置用户允许的身份验证类型枚举

**Returns:**
long
### getCapabilities() {#getCapabilities--}
```
public String[] getCapabilities()
```


获取功能。

**Returns:**
java.lang.String[]
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientCertificates() {#getClientCertificates--}
```
public System.Security.Cryptography.X509Certificates.X509CertificateCollection getClientCertificates()
```


包含客户端证书集合

**Returns:**
com.aspose.ms.System.Security.Cryptography.X509Certificates.X509CertificateCollection
### getConnectionAsgmtMode() {#getConnectionAsgmtMode--}
```
public int getConnectionAsgmtMode()
```


获取或设置定义多线程环境中连接分配模式的值 以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。 可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建这些连接。 如果未使用默认连接（取决于连接分配模式），则会隐式使用主连接代替它。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。 以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。如果未创建默认连接，或连接未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法会隐式使用它。如果未创建默认连接，则使用主连接处理该线程中调用的所有电子邮件客户端方法。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接也非默认连接），必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某个线程尚未创建默认连接（首次调用电子邮件客户端方法时），电子邮件客户端会在执行首次操作前为该线程隐式创建默认连接。用户无法使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当线程的默认连接被创建后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接。

**Returns:**
int
### getConnectionCheckupPeriod() {#getConnectionCheckupPeriod--}
```
public int getConnectionCheckupPeriod()
```


连接检查的周期（毫秒）。默认值为 5 分钟。

**Returns:**
int
### getConnectionState() {#getConnectionState--}
```
public final int getConnectionState()
```


获取连接的当前状态。

**Returns:**
int
### getConnectionsQuantity() {#getConnectionsQuantity--}
```
public int getConnectionsQuantity()
```


获取或设置多连接模式下的连接数量

**Returns:**
int
### getCurrentConnection() {#getCurrentConnection--}
```
public IConnection getCurrentConnection()
```


根据 ConnectionAsgmtMode 选项获取当前连接

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getDefaultPort() {#getDefaultPort--}
```
public int getDefaultPort()
```


获取客户端的默认端口

**Returns:**
int
### getEnableLogger() {#getEnableLogger--}
```
public final boolean getEnableLogger()
```


获取或设置允许启用/禁用日志记录器的值

**Returns:**
boolean
### getGreetingTimeout() {#getGreetingTimeout--}
```
public final int getGreetingTimeout()
```


获取或设置在建立连接时使用的问候超时。请注意，问候超时不能为无限。电子邮件客户端可能会执行足够长的操作。为了限制操作时间，用户必须使用 EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)) 属性。此属性的值必须具有较长的间隔，以免阻止长时间操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会花费很长时间。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到建立连接。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时达到问候字符串，客户端会转到下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，并缩短自动连接建立的时间。

值：问候超时（毫秒）

**Returns:**
int
### getHost() {#getHost--}
```
public String getHost()
```


获取或设置主机名。

值：主机名。

**Returns:**
java.lang.String
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


获取或设置日志文件名

**Returns:**
java.lang.String
### getMailboxInfo() {#getMailboxInfo--}
```
public final Pop3MailboxInfo getMailboxInfo()
```


获取邮箱状态信息

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxInfo(boolean closeTransaction) {#getMailboxInfo-boolean-}
```
public final Pop3MailboxInfo getMailboxInfo(boolean closeTransaction)
```


获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxInfo(IConnection connection) {#getMailboxInfo-com.aspose.email.IConnection-}
```
public final Pop3MailboxInfo getMailboxInfo(IConnection connection)
```


获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxInfo(IConnection connection, boolean closeTransaction) {#getMailboxInfo-com.aspose.email.IConnection-boolean-}
```
public final Pop3MailboxInfo getMailboxInfo(IConnection connection, boolean closeTransaction)
```


获取邮箱状态信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxSize() {#getMailboxSize--}
```
public final long getMailboxSize()
```


获取邮箱大小

**Returns:**
long - 邮箱大小（字节）
### getMailboxSize(IConnection connection) {#getMailboxSize-com.aspose.email.IConnection-}
```
public final long getMailboxSize(IConnection connection)
```


获取邮箱大小

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
long - 邮箱大小（字节）
### getMessageCount() {#getMessageCount--}
```
public final int getMessageCount()
```


获取消息计数

**Returns:**
int - 消息数量
### getMessageCount(boolean closeTransaction) {#getMessageCount-boolean-}
```
public final int getMessageCount(boolean closeTransaction)
```


获取消息计数

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

**Returns:**
int - 消息数量
### getMessageCount(IConnection connection) {#getMessageCount-com.aspose.email.IConnection-}
```
public final int getMessageCount(IConnection connection)
```


获取消息计数

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
int - 消息数量
### getMessageCount(IConnection connection, boolean closeTransaction) {#getMessageCount-com.aspose.email.IConnection-boolean-}
```
public final int getMessageCount(IConnection connection, boolean closeTransaction)
```


获取消息计数

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

**Returns:**
int - 消息数量
### getMessageHeaders(IConnection connection, int sequenceNumber) {#getMessageHeaders-com.aspose.email.IConnection-int-}
```
public final HeaderCollection getMessageHeaders(IConnection connection, int sequenceNumber)
```


获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageHeaders(IConnection connection, String uniqueId) {#getMessageHeaders-com.aspose.email.IConnection-java.lang.String-}
```
public final HeaderCollection getMessageHeaders(IConnection connection, String uniqueId)
```


获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageHeaders(int sequenceNumber) {#getMessageHeaders-int-}
```
public final HeaderCollection getMessageHeaders(int sequenceNumber)
```


获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageHeaders(String uniqueId) {#getMessageHeaders-java.lang.String-}
```
public final HeaderCollection getMessageHeaders(String uniqueId)
```


获取消息头部

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageInfo(IConnection connection, int sequenceNumber) {#getMessageInfo-com.aspose.email.IConnection-int-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, int sequenceNumber)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(IConnection connection, int sequenceNumber, int fields) {#getMessageInfo-com.aspose.email.IConnection-int-int-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, int sequenceNumber, int fields)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(IConnection connection, String uniqueId) {#getMessageInfo-com.aspose.email.IConnection-java.lang.String-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, String uniqueId)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(IConnection connection, String uniqueId, int fields) {#getMessageInfo-com.aspose.email.IConnection-java.lang.String-int-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, String uniqueId, int fields)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(int sequenceNumber) {#getMessageInfo-int-}
```
public final Pop3MessageInfo getMessageInfo(int sequenceNumber)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(int sequenceNumber, int fields) {#getMessageInfo-int-int-}
```
public final Pop3MessageInfo getMessageInfo(int sequenceNumber, int fields)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| fields | int | 我们想获取的字段 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(String uniqueId) {#getMessageInfo-java.lang.String-}
```
public final Pop3MessageInfo getMessageInfo(String uniqueId)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(String uniqueId, int fields) {#getMessageInfo-java.lang.String-int-}
```
public final Pop3MessageInfo getMessageInfo(String uniqueId, int fields)
```


获取该消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |
| fields | int | 我们想获取的字段 |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageSize(IConnection connection, int sequenceNumber) {#getMessageSize-com.aspose.email.IConnection-int-}
```
public final long getMessageSize(IConnection connection, int sequenceNumber)
```


获取消息大小

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
long - 消息大小（字节）
### getMessageSize(IConnection connection, String uniqueId) {#getMessageSize-com.aspose.email.IConnection-java.lang.String-}
```
public final long getMessageSize(IConnection connection, String uniqueId)
```


获取消息大小

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
long - 消息大小（字节）
### getMessageSize(int sequenceNumber) {#getMessageSize-int-}
```
public final long getMessageSize(int sequenceNumber)
```


获取消息大小

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
long - 消息大小（字节）
### getMessageSize(String uniqueId) {#getMessageSize-java.lang.String-}
```
public final long getMessageSize(String uniqueId)
```


获取消息大小

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识符 |

**Returns:**
long - 消息大小（字节）
### getMessageUniqueId(IConnection connection, int sequenceNumber) {#getMessageUniqueId-com.aspose.email.IConnection-int-}
```
public final String getMessageUniqueId(IConnection connection, int sequenceNumber)
```


获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
java.lang.String - 表示消息 uid 的字符串
### getMessageUniqueId(int sequenceNumber) {#getMessageUniqueId-int-}
```
public final String getMessageUniqueId(int sequenceNumber)
```


获取消息唯一标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |

**Returns:**
java.lang.String - 表示消息 uid 的字符串
### getPassword() {#getPassword--}
```
public String getPassword()
```


获取或设置密码。密码限制由服务器实现决定，客户端连接的服务器决定。

值：表示密码的字符串。

**Returns:**
java.lang.String
### getPort() {#getPort--}
```
public int getPort()
```


获取或设置端口。

值：端口号。

**Returns:**
int
### getProxy() {#getProxy--}
```
public Proxy getProxy()
```


获取或设置客户端的代理

**Returns:**
[Proxy](../../com.aspose.email/proxy)
### getSecurityOptions() {#getSecurityOptions--}
```
public int getSecurityOptions()
```


邮件客户端的安全模式

**Returns:**
int
### getSupportedAuthentication() {#getSupportedAuthentication--}
```
public final long getSupportedAuthentication()
```


获取服务器支持的身份验证类型的枚举

**Returns:**
long
### getSupportedEncryption() {#getSupportedEncryption--}
```
public int getSupportedEncryption()
```


定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果某些协议版本不受当前框架版本支持，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) 文档以获取更多详细信息。如果您想在不进行兼容性检查的情况下设置加密协议，请使用 \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int) 方法。默认值为：Tls | Tls11 | Tls12 | Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本）

**Returns:**
int
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


获取或设置邮件操作的超时时间

值：超时（毫秒）

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public final ITokenProvider getTokenProvider()
```


获取或设置用于检索访问令牌的 TokenProvider。

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### getUseAuthentication() {#getUseAuthentication--}
```
public boolean getUseAuthentication()
```


指示是否使用身份验证。

**Returns:**
boolean
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Returns:**
boolean
### getUseDefaultCredentials() {#getUseDefaultCredentials--}
```
public boolean getUseDefaultCredentials()
```


获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。此选项仅用于 NTLM 身份验证！

**Returns:**
boolean
### getUseMultiConnection() {#getUseMultiConnection--}
```
public int getUseMultiConnection()
```


获取或设置一个值，指示客户端在高负载操作时是否必须使用多个连接。请注意，使用此模式不一定会提升性能。

**Returns:**
int
### getUsePipelining() {#getUsePipelining--}
```
public PipeliningStatus getUsePipelining()
```


获取或设置指示是否启用流水线模式的对象。

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus)
### getUsername() {#getUsername--}
```
public String getUsername()
```


获取或设置用户名。

值：用户名字符串。

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### listMessages() {#listMessages--}
```
public final Pop3MessageInfoCollection listMessages()
```


列出消息。获取每条消息的信息

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection

--------------------

请注意，标记为已删除的消息不会被列出
### listMessages(boolean closeTransaction) {#listMessages-boolean-}
```
public final Pop3MessageInfoCollection listMessages(boolean closeTransaction)
```


列出消息。获取每条消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection) {#listMessages-com.aspose.email.IConnection-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection)
```


列出消息。获取每条消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection, boolean closeTransaction) {#listMessages-com.aspose.email.IConnection-boolean-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, boolean closeTransaction)
```


列出消息。获取每条消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection, MailQuery query) {#listMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, MailQuery query)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Collection of Pop3MessageInfo objects.
### listMessages(IConnection connection, int fields) {#listMessages-com.aspose.email.IConnection-int-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, int fields)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | fields | int | 我们想获取的字段 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query) {#listMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| fields | int | 我们想获取的字段 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(MailQuery query) {#listMessages-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(MailQuery query)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Collection of Pop3MessageInfo objects.
### listMessages(int fields) {#listMessages-int-}
```
public final Pop3MessageInfoCollection listMessages(int fields)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | fields | int | 我们想获取的字段 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(int fields, boolean closeTransaction, MailQuery query) {#listMessages-int-boolean-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(int fields, boolean closeTransaction, MailQuery query)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fields | int | 我们想获取的字段 |
| closeTransaction | boolean | 指示在检索列表之前是否必须关闭当前事务。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 该 [MailQuery](../../com.aspose.email/mailquery) 对象。 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumberLst) {#listMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection listMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumberLst)
```


列出消息。获取每条消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | sequenceNumberLst | java.lang.Iterable<java.lang.Integer> | 用于从服务器检索的 [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) 的 sequenceNumber 列表。 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesBySequences(Iterable<Integer> sequenceNumberLst) {#listMessagesBySequences-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection listMessagesBySequences(Iterable<Integer> sequenceNumberLst)
```


列出消息。获取每条消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | sequenceNumberLst | java.lang.Iterable<java.lang.Integer> | 用于从服务器检索的 [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) 的 sequenceNumber 列表。 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesByUids(IConnection connection, Iterable<String> uniqueIdLst) {#listMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--}
```
public final Pop3MessageInfoCollection listMessagesByUids(IConnection connection, Iterable<String> uniqueIdLst)
```


列出消息。获取每条消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
|  | uniqueIdLst | java.lang.Iterable<java.lang.String> | 用于从服务器检索的 [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) 的 UniqueId 列表。 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesByUids(Iterable<String> uniqueIdLst) {#listMessagesByUids-java.lang.Iterable-java.lang.String--}
```
public final Pop3MessageInfoCollection listMessagesByUids(Iterable<String> uniqueIdLst)
```


列出消息。获取每条消息的信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | uniqueIdLst | java.lang.Iterable<java.lang.String> | 用于从服务器检索的 [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) 的 UniqueId 列表。 |

--------------------

请注意，标记为已删除的消息不会被列出 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList) {#loadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final Pop3MessageInfoCollection loadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)
```


加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 消息信息列表 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList) {#loadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final Pop3MessageInfoCollection loadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)
```


加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | 消息信息列表 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList) {#loadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection loadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)
```


加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList) {#loadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection loadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)
```


加载 Pop3MessageInfo 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | 消息的序列号列表 |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### noop() {#noop--}
```
public void noop()
```


“No operation” 命令

### noop(IConnection connection) {#noop-com.aspose.email.IConnection-}
```
public void noop(IConnection connection)
```


“No operation” 命令

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### resetLogSettings() {#resetLogSettings--}
```
public final void resetLogSettings()
```


将日志设置重置为默认值.

### saveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream) {#saveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-}
```
public final void saveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)
```


获取并将消息保存为流

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |

### saveMessage(IConnection connection, int sequenceNumber, String fileName) {#saveMessage-com.aspose.email.IConnection-int-java.lang.String-}
```
public final void saveMessage(IConnection connection, int sequenceNumber, String fileName)
```


获取并将消息保存到文件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| sequenceNumber | int | 消息的序列号 |
| fileName | java.lang.String | 消息的文件名 |

### saveMessage(IConnection connection, String uniqueId, OutputStream outputStream) {#saveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-}
```
public final void saveMessage(IConnection connection, String uniqueId, OutputStream outputStream)
```


获取并将消息保存为流

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |

### saveMessage(IConnection connection, String uniqueId, String fileName) {#saveMessage-com.aspose.email.IConnection-java.lang.String-java.lang.String-}
```
public final void saveMessage(IConnection connection, String uniqueId, String fileName)
```


获取并将消息保存到文件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |
| uniqueId | java.lang.String | 消息的唯一标识 |
| fileName | java.lang.String | 消息的文件名 |

### saveMessage(int sequenceNumber, OutputStream outputStream) {#saveMessage-int-java.io.OutputStream-}
```
public final void saveMessage(int sequenceNumber, OutputStream outputStream)
```


获取并将消息保存为流

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| outputStream | java.io.OutputStream | 保存消息的流 |

### saveMessage(int sequenceNumber, String fileName) {#saveMessage-int-java.lang.String-}
```
public final void saveMessage(int sequenceNumber, String fileName)
```


获取并将消息保存到文件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumber | int | 消息的序列号 |
| fileName | java.lang.String | 消息的文件名 |

### saveMessage(String uniqueId, OutputStream outputStream) {#saveMessage-java.lang.String-java.io.OutputStream-}
```
public final void saveMessage(String uniqueId, OutputStream outputStream)
```


获取并将消息保存为流

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识 |
| outputStream | java.io.OutputStream | 保存消息的流 |

### saveMessage(String uniqueId, String fileName) {#saveMessage-java.lang.String-java.lang.String-}
```
public final void saveMessage(String uniqueId, String fileName)
```


获取并将消息保存到文件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 消息的唯一标识 |
| fileName | java.lang.String | 消息的文件名 |

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public void setAccessToken(String value)
```


获取或设置访问令牌。

Value: 表示访问令牌的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setAllowedAuthentication(long value) {#setAllowedAuthentication-long-}
```
public final void setAllowedAuthentication(long value)
```


获取或设置用户允许的身份验证类型枚举

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | long |  |

### setConnectionAsgmtMode(int value) {#setConnectionAsgmtMode-int-}
```
public void setConnectionAsgmtMode(int value)
```


获取或设置定义多线程环境中连接分配模式的值 以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。 可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建这些连接。 如果未使用默认连接（取决于连接分配模式），则会隐式使用主连接代替它。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。 以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。如果未创建默认连接，或连接未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法会隐式使用它。如果未创建默认连接，则使用主连接处理该线程中调用的所有电子邮件客户端方法。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接也非默认连接），必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是与电子邮件客户端同时创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某个线程尚未创建默认连接（首次调用电子邮件客户端方法时），电子邮件客户端会在执行首次操作前为该线程隐式创建默认连接。用户无法使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当线程的默认连接被创建后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（既非主连接也非默认连接），必须将该连接显式作为所需方法的参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户必须在该线程执行的代码结束时手动释放默认连接。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setConnectionCheckupPeriod(int value) {#setConnectionCheckupPeriod-int-}
```
public void setConnectionCheckupPeriod(int value)
```


连接检查的周期（毫秒）。默认值为 5 分钟。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setConnectionsQuantity(int value) {#setConnectionsQuantity-int-}
```
public void setConnectionsQuantity(int value)
```


获取或设置多连接模式下的连接数量

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setEnableLogger(boolean value) {#setEnableLogger-boolean-}
```
public final void setEnableLogger(boolean value)
```


获取或设置允许启用/禁用日志记录器的值

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setGreetingTimeout(int value) {#setGreetingTimeout-int-}
```
public final void setGreetingTimeout(int value)
```


获取或设置在建立连接时使用的问候超时。请注意，问候超时不能为无限。电子邮件客户端可能会执行足够长的操作。为了限制操作时间，用户必须使用 EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)) 属性。此属性的值必须具有较长的间隔，以免阻止长时间操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能会花费很长时间。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到建立连接。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接，但客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时达到问候字符串，客户端会转到下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，并缩短自动连接建立的时间。

值：问候超时（毫秒）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setHost(String value) {#setHost-java.lang.String-}
```
public void setHost(String value)
```


获取或设置主机名。

值：主机名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 日志文件名 |

### setLogFileName(String value, boolean showDebugLog) {#setLogFileName-java.lang.String-boolean-}
```
public final void setLogFileName(String value, boolean showDebugLog)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 日志文件名 |
| showDebugLog | boolean | 指示是否应显示调试日志 |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```


获取或设置密码。密码限制由服务器实现决定，客户端连接的服务器决定。

值：表示密码的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPort(int value) {#setPort-int-}
```
public void setPort(int value)
```


获取或设置端口。

值：端口号。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setProxy(Proxy value) {#setProxy-com.aspose.email.Proxy-}
```
public void setProxy(Proxy value)
```


获取或设置客户端的代理

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Proxy](../../com.aspose.email/proxy) |  |

### setSecurityOptions(int value) {#setSecurityOptions-int-}
```
public void setSecurityOptions(int value)
```


邮件客户端的安全模式

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setShowCredentialsInLog(boolean value) {#setShowCredentialsInLog-boolean-}
```
public static void setShowCredentialsInLog(boolean value)
```


设置值，指示是否应在日志中显示 Credentials。默认情况下为 False。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果应在日志中显示 Credentials，则为 True。 |

### setSocketsLayerVersion2(boolean value) {#setSocketsLayerVersion2-boolean-}
```
public static void setSocketsLayerVersion2(boolean value)
```


设置值，指示是否使用 Sockets Layer 版本 2。默认情况下使用 Sockets Layer 版本 2。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果应使用 Sockets Layer 版本 1，则为 False。 |

### setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value) {#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-}
```
public static void setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)
```


禁用套接字层版本 2 的 SSL 证书验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value) {#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-}
```
public static void setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)
```


为套接字层版本 2 设置 SSL 套接字工厂

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | javax.net.ssl.SSLSocketFactory |  |

### setSupportedEncryption(int value) {#setSupportedEncryption-int-}
```
public void setSupportedEncryption(int value)
```


定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果某些协议版本不受当前框架版本支持，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) 文档以获取更多详细信息。如果您想在不进行兼容性检查的情况下设置加密协议，请使用 \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int) 方法。默认值为：Tls | Tls11 | Tls12 | Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSupportedEncryptionUnsafe(int value) {#setSupportedEncryptionUnsafe-int-}
```
public final void setSupportedEncryptionUnsafe(int value)
```


定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。使用 SupportedEncryption (\#getSupportedEncryption.getSupportedEncryption/\#setSupportedEncryption(int).setSupportedEncryption(int)) 属性，以安全地仅设置框架明确支持的协议。请注意，如果当前框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


获取或设置邮件操作的超时时间

值：超时（毫秒）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public final void setTokenProvider(ITokenProvider value)
```


获取或设置用于检索访问令牌的 TokenProvider。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

### setUseAuthentication(boolean value) {#setUseAuthentication-boolean-}
```
public void setUseAuthentication(boolean value)
```


指示是否使用身份验证。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUseDefaultCredentials(boolean value) {#setUseDefaultCredentials-boolean-}
```
public void setUseDefaultCredentials(boolean value)
```


获取或设置一个布尔值，以控制是否在请求中发送 DefaultCredentials。此选项仅用于 NTLM 身份验证！

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUseMultiConnection(int value) {#setUseMultiConnection-int-}
```
public void setUseMultiConnection(int value)
```


获取或设置一个值，指示客户端在高负载操作时是否必须使用多个连接。请注意，使用此模式不一定会提升性能。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setUsePipelining(PipeliningStatus value) {#setUsePipelining-com.aspose.email.PipeliningStatus-}
```
public void setUsePipelining(PipeliningStatus value)
```


获取或设置指示是否启用流水线模式的对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |  |

### setUsername(String value) {#setUsername-java.lang.String-}
```
public void setUsername(String value)
```


获取或设置用户名。

值：用户名字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### undeleteMessages() {#undeleteMessages--}
```
public final void undeleteMessages()
```


撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

### undeleteMessages(IConnection connection) {#undeleteMessages-com.aspose.email.IConnection-}
```
public final void undeleteMessages(IConnection connection)
```


撤销删除消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

### usePasswordQuotes(boolean value) {#usePasswordQuotes-boolean-}
```
public static void usePasswordQuotes(boolean value)
```


设置一个值，指示在包含特殊字符的登录密码语法中是否应使用引号。默认情况下为 True。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean | 如果登录密码语法中不应使用引号，则为 False。 |

### validateCredentials() {#validateCredentials--}
```
public boolean validateCredentials()
```


执行凭据验证

**Returns:**
boolean - 如果身份验证成功则为 True，否则为 false。
### validateCredentials(IConnection connection) {#validateCredentials-com.aspose.email.IConnection-}
```
public final boolean validateCredentials(IConnection connection)
```


执行凭据验证

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | 到服务器的连接 |

**Returns:**
boolean - 如果身份验证成功则为 True，否则为 false。
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

