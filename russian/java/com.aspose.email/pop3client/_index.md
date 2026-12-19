---
title: "Pop3Client"
second_title: "Aspose.Email for Java API Reference"
description: "Позволяет приложениям получать доступ к сообщениям и управлять ими, используя протокол Post Office Protocol версии 3 (POP3)."
type: docs
weight: 597
url: /ru/java/com.aspose.email/pop3client/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.EmailClient](../../com.aspose.email/emailclient)
```
public final class Pop3Client extends EmailClient
```

Позволяет приложениям получать доступ и манипулировать сообщениями с использованием протокола Post Office Protocol Version 3 (POP3).
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Pop3Client()](#Pop3Client--) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host)](#Pop3Client-java.lang.String-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, short securityOptions)](#Pop3Client-java.lang.String-short-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, int port)](#Pop3Client-java.lang.String-int-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, int port, int securityOptions)](#Pop3Client-java.lang.String-int-int-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, String username, String password)](#Pop3Client-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, String username, String password, int securityOptions)](#Pop3Client-java.lang.String-java.lang.String-java.lang.String-int-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, int port, String username, String password)](#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, int port, String username, String password, int securityOptions)](#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-int-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)](#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
| [Pop3Client(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)](#Pop3Client-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-) | Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client) |
## Методы

| Метод | Описание |
| --- | --- |
| [beginCommitDeletes()](#beginCommitDeletes--) | Начинает фиксировать удаления. |
| [beginCommitDeletes(IConnection connection)](#beginCommitDeletes-com.aspose.email.IConnection-) | Начинает фиксировать удаления. |
| [beginCommitDeletes(IConnection connection, System.AsyncCallback callback)](#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает фиксировать удаления. |
| [beginCommitDeletes(IConnection connection, System.AsyncCallback callback, Object state)](#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает фиксировать удаления. |
| [beginCommitDeletes(System.AsyncCallback callback)](#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-) | Начинает фиксировать удаления. |
| [beginCommitDeletes(System.AsyncCallback callback, Object state)](#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает фиксировать удаления. |
| [beginDeleteMessage(IConnection connection, int sequenceNumber)](#beginDeleteMessage-com.aspose.email.IConnection-int-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(IConnection connection, String uniqueId)](#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(int sequenceNumber)](#beginDeleteMessage-int-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback)](#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(String uniqueId)](#beginDeleteMessage-java.lang.String-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(String uniqueId, System.AsyncCallback callback)](#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessage(String uniqueId, System.AsyncCallback callback, Object state)](#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию DeleteMessage. |
| [beginDeleteMessages()](#beginDeleteMessages--) | Начинает асинхронно удалять все сообщения |
| [beginDeleteMessages(IConnection connection)](#beginDeleteMessages-com.aspose.email.IConnection-) | Начинает асинхронно удалять все сообщения |
| [beginDeleteMessages(IConnection connection, System.AsyncCallback callback)](#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно удалять все сообщения |
| [beginDeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)](#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно удалять все сообщения |
| [beginDeleteMessages(System.AsyncCallback callback)](#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно удалять все сообщения |
| [beginDeleteMessages(System.AsyncCallback callback, Object state)](#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно удалять все сообщения |
| [beginFetchMessage(IConnection connection, int sequenceNumber)](#beginFetchMessage-com.aspose.email.IConnection-int-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(IConnection connection, String uniqueId)](#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(int sequenceNumber)](#beginFetchMessage-int-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(int sequenceNumber, System.AsyncCallback callback)](#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(String uniqueId)](#beginFetchMessage-java.lang.String-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(String uniqueId, System.AsyncCallback callback)](#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessage(String uniqueId, System.AsyncCallback callback, Object state)](#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessage |
| [beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)](#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)](#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)](#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers)](#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)](#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)](#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesByUids(IConnection connection, Iterable<String> uids)](#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback)](#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback, Object state)](#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesByUids(Iterable<String> uids)](#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback)](#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback, Object state)](#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию FetchMessages |
| [beginGetMailboxInfo()](#beginGetMailboxInfo--) | Начинает получать информацию о статусе почтового ящика |
| [beginGetMailboxInfo(IConnection connection)](#beginGetMailboxInfo-com.aspose.email.IConnection-) | Начинает получать информацию о статусе почтового ящика |
| [beginGetMailboxInfo(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)](#beginGetMailboxInfo-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию о статусе почтового ящика |
| [beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback)](#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию о статусе почтового ящика |
| [beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback, Object state)](#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию о статусе почтового ящика |
| [beginGetMailboxInfo(System.AsyncCallback callback)](#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию о статусе почтового ящика |
| [beginGetMailboxInfo(System.AsyncCallback callback, Object state)](#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию о статусе почтового ящика |
| [beginGetMailboxSize()](#beginGetMailboxSize--) | Начинает асинхронно выполнять операцию GetMailboxSize |
| [beginGetMailboxSize(IConnection connection)](#beginGetMailboxSize-com.aspose.email.IConnection-) | Начинает асинхронно выполнять операцию GetMailboxSize |
| [beginGetMailboxSize(IConnection connection, System.AsyncCallback callback)](#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMailboxSize |
| [beginGetMailboxSize(IConnection connection, System.AsyncCallback callback, Object state)](#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMailboxSize |
| [beginGetMailboxSize(System.AsyncCallback callback)](#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMailboxSize |
| [beginGetMailboxSize(System.AsyncCallback callback, Object state)](#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMailboxSize |
| [beginGetMessageCount()](#beginGetMessageCount--) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(boolean closeTransaction)](#beginGetMessageCount-boolean-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback)](#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback, Object state)](#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(IConnection connection)](#beginGetMessageCount-com.aspose.email.IConnection-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(IConnection connection, boolean closeTransaction)](#beginGetMessageCount-com.aspose.email.IConnection-boolean-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback)](#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)](#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(IConnection connection, System.AsyncCallback callback)](#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(IConnection connection, System.AsyncCallback callback, Object state)](#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(System.AsyncCallback callback)](#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageCount(System.AsyncCallback callback, Object state)](#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageCount |
| [beginGetMessageHeaders(IConnection connection, int sequenceNumber)](#beginGetMessageHeaders-com.aspose.email.IConnection-int-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(IConnection connection, String uniqueId)](#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(int sequenceNumber)](#beginGetMessageHeaders-int-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(String uniqueId)](#beginGetMessageHeaders-java.lang.String-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback)](#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает получать заголовки сообщения |
| [beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать заголовки сообщения |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber)](#beginGetMessageInfo-com.aspose.email.IConnection-int-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields)](#beginGetMessageInfo-com.aspose.email.IConnection-int-int-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, String uniqueId)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, String uniqueId, int fields)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(int sequenceNumber)](#beginGetMessageInfo-int-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(int sequenceNumber, int fields)](#beginGetMessageInfo-int-int-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(String uniqueId)](#beginGetMessageInfo-java.lang.String-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(String uniqueId, System.AsyncCallback callback)](#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(String uniqueId, int fields)](#beginGetMessageInfo-java.lang.String-int-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback)](#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback, Object state)](#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать информацию об этом сообщении |
| [beginGetMessageSize(IConnection connection, int sequenceNumber)](#beginGetMessageSize-com.aspose.email.IConnection-int-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(IConnection connection, String uniqueId)](#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback)](#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(int sequenceNumber)](#beginGetMessageSize-int-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(String uniqueId)](#beginGetMessageSize-java.lang.String-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(String uniqueId, System.AsyncCallback callback)](#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageSize(String uniqueId, System.AsyncCallback callback, Object state)](#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию GetMessageSize |
| [beginGetMessageUniqueId(IConnection connection, int sequenceNumber)](#beginGetMessageUniqueId-com.aspose.email.IConnection-int-) | Начинает получать уникальный идентификатор сообщения |
| [beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать уникальный идентификатор сообщения |
| [beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать уникальный идентификатор сообщения |
| [beginGetMessageUniqueId(int sequenceNumber)](#beginGetMessageUniqueId-int-) | Начинает получать уникальный идентификатор сообщения |
| [beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback)](#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-) | Начинает получать уникальный идентификатор сообщения |
| [beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback, Object state)](#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает получать уникальный идентификатор сообщения |
| [beginListMessages()](#beginListMessages--) | Начинает асинхронно выполнять операцию ListMessages |
| [beginListMessages(IConnection connection)](#beginListMessages-com.aspose.email.IConnection-) | Начинает асинхронно выполнять операцию ListMessages |
| [beginListMessages(IConnection connection, MailQuery query)](#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-) | Начинает асинхронно выполнять операцию ListMessage |
| [beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback)](#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию ListMessage |
| [beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию ListMessage |
| [beginListMessages(IConnection connection, System.AsyncCallback callback)](#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию ListMessages |
| [beginListMessages(IConnection connection, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию ListMessages |
| [beginListMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию ListMessage |
| [beginListMessages(MailQuery query)](#beginListMessages-com.aspose.email.MailQuery-) | Начинает асинхронно выполнять операцию ListMessage |
| [beginListMessages(MailQuery query, System.AsyncCallback callback)](#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию ListMessage |
| [beginListMessages(MailQuery query, System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию ListMessage |
| [beginListMessages(System.AsyncCallback callback)](#beginListMessages-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию ListMessages |
| [beginListMessages(System.AsyncCallback callback, Object state)](#beginListMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию ListMessages |
| [beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)](#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)](#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)](#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)](#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)](#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)](#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)](#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)](#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)](#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно загружать список Pop3MessageInfo |
| [beginNoop()](#beginNoop--) | Начинает команду 'No operation'. |
| [beginNoop(IConnection connection)](#beginNoop-com.aspose.email.IConnection-) | Начинает команду 'No operation'. |
| [beginNoop(IConnection connection, System.AsyncCallback callback)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает команду 'No operation'. |
| [beginNoop(IConnection connection, System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает команду 'No operation'. |
| [beginNoop(System.AsyncCallback callback)](#beginNoop-com.aspose.ms.System.AsyncCallback-) | Начинает команду 'No operation'. |
| [beginNoop(System.AsyncCallback callback, Object state)](#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает команду 'No operation'. |
| [beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)](#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream)](#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(int sequenceNumber, OutputStream outputStream)](#beginSaveMessage-int-java.io.OutputStream-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(String uniqueId, OutputStream outputStream)](#beginSaveMessage-java.lang.String-java.io.OutputStream-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback)](#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)](#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает асинхронно выполнять операцию SaveMessage |
| [beginUndeleteMessages()](#beginUndeleteMessages--) | Начинает восстанавливать сообщения. |
| [beginUndeleteMessages(IConnection connection)](#beginUndeleteMessages-com.aspose.email.IConnection-) | Начинает восстанавливать сообщения. |
| [beginUndeleteMessages(IConnection connection, System.AsyncCallback callback)](#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает восстанавливать сообщения. |
| [beginUndeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)](#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает восстанавливать сообщения. |
| [beginUndeleteMessages(System.AsyncCallback callback)](#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-) | Начинает восстанавливать сообщения. |
| [beginUndeleteMessages(System.AsyncCallback callback, Object state)](#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает восстанавливать сообщения. |
| [beginValidateCredentials()](#beginValidateCredentials--) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(IConnection connection)](#beginValidateCredentials-com.aspose.email.IConnection-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(System.AsyncCallback callback)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-) | Начинает выполнять проверку учетных данных |
| [beginValidateCredentials(System.AsyncCallback callback, Object state)](#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-) | Начинает выполнять проверку учетных данных |
| [bindIPEndPoint(BindIPEndPointHandler handler)](#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | Связывает сокет с локальной конечной точкой. |
| [cancelAsyncOperation(System.IAsyncResult asyncResult)](#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-) | Отменяет асинхронную операцию. |
| [close()](#close--) |  |
| [commitDeletes()](#commitDeletes--) | Подтверждает удаление |
| [commitDeletes(IConnection connection)](#commitDeletes-com.aspose.email.IConnection-) | Подтверждает удаление |
| [commitDeletes(int sleep)](#commitDeletes-int-) | Подтверждает удаление |
| [connectIPEndPoint(BindIPEndPointHandler handler)](#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-) | Связывает сокет с удалённой конечной точкой. |
| [createConnection()](#createConnection--) | Создаёт новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). |
| [createConnection(boolean createAsDefaultConnection)](#createConnection-boolean-) | Создаёт новое (по умолчанию или независимое) соединение для операций. |
| [deleteMessage(IConnection connection, int sequenceNumber)](#deleteMessage-com.aspose.email.IConnection-int-) | Удаляет сообщение |
| [deleteMessage(IConnection connection, String uniqueId)](#deleteMessage-com.aspose.email.IConnection-java.lang.String-) | Удаляет сообщение |
| [deleteMessage(int sequenceNumber)](#deleteMessage-int-) | Удаляет сообщение |
| [deleteMessage(String uniqueId)](#deleteMessage-java.lang.String-) | Удаляет сообщение |
| [deleteMessages()](#deleteMessages--) | Удаляет все сообщения |
| [deleteMessages(IConnection connection)](#deleteMessages-com.aspose.email.IConnection-) | Удаляет все сообщения |
| [dispose()](#dispose--) | Завершает все операции с сервером. |
| [endCommitDeletes(System.IAsyncResult asyncResult)](#endCommitDeletes-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endDeleteMessage(System.IAsyncResult asyncResult)](#endDeleteMessage-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endDeleteMessages(System.IAsyncResult asyncResult)](#endDeleteMessages-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endFetchMessage(System.IAsyncResult asyncResult)](#endFetchMessage-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endFetchMessages(System.IAsyncResult asyncResult)](#endFetchMessages-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endGetMailboxInfo(System.IAsyncResult asyncResult)](#endGetMailboxInfo-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endGetMailboxSize(System.IAsyncResult asyncResult)](#endGetMailboxSize-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endGetMessageCount(System.IAsyncResult asyncResult)](#endGetMessageCount-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endGetMessageHeaders(System.IAsyncResult asyncResult)](#endGetMessageHeaders-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endGetMessageInfo(System.IAsyncResult asyncResult)](#endGetMessageInfo-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endGetMessageSize(System.IAsyncResult asyncResult)](#endGetMessageSize-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endGetMessageUniqueId(System.IAsyncResult asyncResult)](#endGetMessageUniqueId-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endListMessages(System.IAsyncResult asyncResult)](#endListMessages-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endLoadMessageInfoList(System.IAsyncResult asyncResult)](#endLoadMessageInfoList-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endNoop(System.IAsyncResult asyncResult)](#endNoop-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endSaveMessage(System.IAsyncResult asyncResult)](#endSaveMessage-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endUndeleteMessages(System.IAsyncResult asyncResult)](#endUndeleteMessages-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения асинхронной операции. |
| [endValidateCredentials(System.IAsyncResult asyncResult)](#endValidateCredentials-com.aspose.ms.System.IAsyncResult-) | Ожидает завершения ожидающей асинхронной операции. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fetchMessage(IConnection connection, int sequenceNumber)](#fetchMessage-com.aspose.email.IConnection-int-) | Получает сообщение |
| [fetchMessage(IConnection connection, String uniqueId)](#fetchMessage-com.aspose.email.IConnection-java.lang.String-) | Получает сообщение |
| [fetchMessage(int sequenceNumber)](#fetchMessage-int-) | Получает сообщение |
| [fetchMessage(String uniqueId)](#fetchMessage-java.lang.String-) | Получает сообщение |
| [fetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)](#fetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | Получает сообщения |
| [fetchMessagesBySequences(Iterable<Integer> sequenceNumbers)](#fetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--) | Получает сообщения |
| [fetchMessagesByUids(IConnection connection, Iterable<String> uids)](#fetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--) | Получает сообщения |
| [fetchMessagesByUids(Iterable<String> uids)](#fetchMessagesByUids-java.lang.Iterable-java.lang.String--) | Получает сообщения |
| [getAccessToken()](#getAccessToken--) | Получает или задает токен доступа. |
| [getAllowedAuthentication()](#getAllowedAuthentication--) | Получает или задает перечисление разрешённых пользователем типов аутентификации |
| [getCapabilities()](#getCapabilities--) | Получает возможности. |
| [getClass()](#getClass--) |  |
| [getClientCertificates()](#getClientCertificates--) | Содержит коллекцию клиентских сертификатов |
| [getConnectionAsgmtMode()](#getConnectionAsgmtMode--) | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. |
| [getConnectionCheckupPeriod()](#getConnectionCheckupPeriod--) | Период проверки соединения в миллисекундах. |
| [getConnectionState()](#getConnectionState--) | Получает текущее состояние соединения. |
| [getConnectionsQuantity()](#getConnectionsQuantity--) | Получает или задает количество соединений в режиме множественного соединения |
| [getCurrentConnection()](#getCurrentConnection--) | Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode |
| [getDefaultPort()](#getDefaultPort--) | Получает порт по умолчанию для клиента |
| [getEnableLogger()](#getEnableLogger--) | Получает или задает значение, позволяющее включать/выключать журналирование |
| [getGreetingTimeout()](#getGreetingTimeout--) | Получает или задает тайм‑аут приветствия, используемый при установлении соединения. |
| [getHost()](#getHost--) | Получает или задает имя хоста. |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getMailboxInfo()](#getMailboxInfo--) | Получает информацию о статусе почтового ящика |
| [getMailboxInfo(boolean closeTransaction)](#getMailboxInfo-boolean-) | Получает информацию о статусе почтового ящика |
| [getMailboxInfo(IConnection connection)](#getMailboxInfo-com.aspose.email.IConnection-) | Получает информацию о статусе почтового ящика |
| [getMailboxInfo(IConnection connection, boolean closeTransaction)](#getMailboxInfo-com.aspose.email.IConnection-boolean-) | Получает информацию о статусе почтового ящика |
| [getMailboxSize()](#getMailboxSize--) | Получает размер почтового ящика |
| [getMailboxSize(IConnection connection)](#getMailboxSize-com.aspose.email.IConnection-) | Получает размер почтового ящика |
| [getMessageCount()](#getMessageCount--) | Получает количество сообщений |
| [getMessageCount(boolean closeTransaction)](#getMessageCount-boolean-) | Получает количество сообщений |
| [getMessageCount(IConnection connection)](#getMessageCount-com.aspose.email.IConnection-) | Получает количество сообщений |
| [getMessageCount(IConnection connection, boolean closeTransaction)](#getMessageCount-com.aspose.email.IConnection-boolean-) | Получает количество сообщений |
| [getMessageHeaders(IConnection connection, int sequenceNumber)](#getMessageHeaders-com.aspose.email.IConnection-int-) | Получает заголовки сообщения |
| [getMessageHeaders(IConnection connection, String uniqueId)](#getMessageHeaders-com.aspose.email.IConnection-java.lang.String-) | Получает заголовки сообщения |
| [getMessageHeaders(int sequenceNumber)](#getMessageHeaders-int-) | Получает заголовки сообщения |
| [getMessageHeaders(String uniqueId)](#getMessageHeaders-java.lang.String-) | Получает заголовки сообщения |
| [getMessageInfo(IConnection connection, int sequenceNumber)](#getMessageInfo-com.aspose.email.IConnection-int-) | Получает информацию об этом сообщении |
| [getMessageInfo(IConnection connection, int sequenceNumber, int fields)](#getMessageInfo-com.aspose.email.IConnection-int-int-) | Получает информацию об этом сообщении |
| [getMessageInfo(IConnection connection, String uniqueId)](#getMessageInfo-com.aspose.email.IConnection-java.lang.String-) | Получает информацию об этом сообщении |
| [getMessageInfo(IConnection connection, String uniqueId, int fields)](#getMessageInfo-com.aspose.email.IConnection-java.lang.String-int-) | Получает информацию об этом сообщении |
| [getMessageInfo(int sequenceNumber)](#getMessageInfo-int-) | Получает информацию об этом сообщении |
| [getMessageInfo(int sequenceNumber, int fields)](#getMessageInfo-int-int-) | Получает информацию об этом сообщении |
| [getMessageInfo(String uniqueId)](#getMessageInfo-java.lang.String-) | Получает информацию об этом сообщении |
| [getMessageInfo(String uniqueId, int fields)](#getMessageInfo-java.lang.String-int-) | Получает информацию об этом сообщении |
| [getMessageSize(IConnection connection, int sequenceNumber)](#getMessageSize-com.aspose.email.IConnection-int-) | Получает размер сообщения |
| [getMessageSize(IConnection connection, String uniqueId)](#getMessageSize-com.aspose.email.IConnection-java.lang.String-) | Получает размер сообщения |
| [getMessageSize(int sequenceNumber)](#getMessageSize-int-) | Получает размер сообщения |
| [getMessageSize(String uniqueId)](#getMessageSize-java.lang.String-) | Получает размер сообщения |
| [getMessageUniqueId(IConnection connection, int sequenceNumber)](#getMessageUniqueId-com.aspose.email.IConnection-int-) | Получает уникальный идентификатор сообщения |
| [getMessageUniqueId(int sequenceNumber)](#getMessageUniqueId-int-) | Получает уникальный идентификатор сообщения |
| [getPassword()](#getPassword--) | Получает или задает пароль. |
| [getPort()](#getPort--) | Получает или задает порт. |
| [getProxy()](#getProxy--) | Получает или задает прокси для клиента |
| [getSecurityOptions()](#getSecurityOptions--) | Режим безопасности для почтового клиента |
| [getSupportedAuthentication()](#getSupportedAuthentication--) | Получает перечисление поддерживаемых сервером типов аутентификации |
| [getSupportedEncryption()](#getSupportedEncryption--) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [getTimeout()](#getTimeout--) | Получает или задает тайм‑аут для почтовых операций |
| [getTokenProvider()](#getTokenProvider--) | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| [getUseAuthentication()](#getUseAuthentication--) | Указывает, используется ли аутентификация. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. |
| [getUseMultiConnection()](#getUseMultiConnection--) | Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. |
| [getUsePipelining()](#getUsePipelining--) | Получает или задает объект, указывающий, включен ли режим конвейеризации. |
| [getUsername()](#getUsername--) | Получает или задает имя пользователя. |
| [hashCode()](#hashCode--) |  |
| [listMessages()](#listMessages--) | Перечисляет сообщения. |
| [listMessages(boolean closeTransaction)](#listMessages-boolean-) | Перечисляет сообщения. |
| [listMessages(IConnection connection)](#listMessages-com.aspose.email.IConnection-) | Перечисляет сообщения. |
| [listMessages(IConnection connection, boolean closeTransaction)](#listMessages-com.aspose.email.IConnection-boolean-) | Перечисляет сообщения. |
| [listMessages(IConnection connection, MailQuery query)](#listMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-) | Перечисляет сообщения. |
| [listMessages(IConnection connection, int fields)](#listMessages-com.aspose.email.IConnection-int-) | Перечисляет сообщения. |
| [listMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query)](#listMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-) | Перечисляет сообщения. |
| [listMessages(MailQuery query)](#listMessages-com.aspose.email.MailQuery-) | Перечисляет сообщения. |
| [listMessages(int fields)](#listMessages-int-) | Перечисляет сообщения. |
| [listMessages(int fields, boolean closeTransaction, MailQuery query)](#listMessages-int-boolean-com.aspose.email.MailQuery-) | Перечисляет сообщения. |
| [listMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumberLst)](#listMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | Перечисляет сообщения. |
| [listMessagesBySequences(Iterable<Integer> sequenceNumberLst)](#listMessagesBySequences-java.lang.Iterable-java.lang.Integer--) | Перечисляет сообщения. |
| [listMessagesByUids(IConnection connection, Iterable<String> uniqueIdLst)](#listMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--) | Перечисляет сообщения. |
| [listMessagesByUids(Iterable<String> uniqueIdLst)](#listMessagesByUids-java.lang.Iterable-java.lang.String--) | Перечисляет сообщения. |
| [loadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)](#loadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | Загружает список Pop3MessageInfo |
| [loadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)](#loadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--) | Загружает список Pop3MessageInfo |
| [loadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)](#loadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--) | Загружает список Pop3MessageInfo |
| [loadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)](#loadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--) | Загружает список Pop3MessageInfo |
| [noop()](#noop--) | Команда 'No operation' |
| [noop(IConnection connection)](#noop-com.aspose.email.IConnection-) | Команда 'No operation' |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [saveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)](#saveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-) | Получает и сохраняет сообщение как поток |
| [saveMessage(IConnection connection, int sequenceNumber, String fileName)](#saveMessage-com.aspose.email.IConnection-int-java.lang.String-) | Получает и сохраняет сообщение в файл |
| [saveMessage(IConnection connection, String uniqueId, OutputStream outputStream)](#saveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-) | Получает и сохраняет сообщение как поток |
| [saveMessage(IConnection connection, String uniqueId, String fileName)](#saveMessage-com.aspose.email.IConnection-java.lang.String-java.lang.String-) | Получает и сохраняет сообщение в файл |
| [saveMessage(int sequenceNumber, OutputStream outputStream)](#saveMessage-int-java.io.OutputStream-) | Получает и сохраняет сообщение как поток |
| [saveMessage(int sequenceNumber, String fileName)](#saveMessage-int-java.lang.String-) | Получает и сохраняет сообщение в файл |
| [saveMessage(String uniqueId, OutputStream outputStream)](#saveMessage-java.lang.String-java.io.OutputStream-) | Получает и сохраняет сообщение как поток |
| [saveMessage(String uniqueId, String fileName)](#saveMessage-java.lang.String-java.lang.String-) | Получает и сохраняет сообщение в файл |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | Получает или задает токен доступа. |
| [setAllowedAuthentication(long value)](#setAllowedAuthentication-long-) | Получает или задает перечисление разрешённых пользователем типов аутентификации |
| [setConnectionAsgmtMode(int value)](#setConnectionAsgmtMode-int-) | Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. |
| [setConnectionCheckupPeriod(int value)](#setConnectionCheckupPeriod-int-) | Период проверки соединения в миллисекундах. |
| [setConnectionsQuantity(int value)](#setConnectionsQuantity-int-) | Получает или задает количество соединений в режиме множественного соединения |
| [setEnableLogger(boolean value)](#setEnableLogger-boolean-) | Получает или задает значение, позволяющее включать/выключать журналирование |
| [setGreetingTimeout(int value)](#setGreetingTimeout-int-) | Получает или задает тайм‑аут приветствия, используемый при установлении соединения. |
| [setHost(String value)](#setHost-java.lang.String-) | Получает или задает имя хоста. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setLogFileName(String value, boolean showDebugLog)](#setLogFileName-java.lang.String-boolean-) | Получает или задает имя файла журнала. |
| [setPassword(String value)](#setPassword-java.lang.String-) | Получает или задает пароль. |
| [setPort(int value)](#setPort-int-) | Получает или задает порт. |
| [setProxy(Proxy value)](#setProxy-com.aspose.email.Proxy-) | Получает или задает прокси для клиента |
| [setSecurityOptions(int value)](#setSecurityOptions-int-) | Режим безопасности для почтового клиента |
| [setShowCredentialsInLog(boolean value)](#setShowCredentialsInLog-boolean-) | Устанавливает значение, указывающее, должны ли учётные данные отображаться в журнале. |
| [setSocketsLayerVersion2(boolean value)](#setSocketsLayerVersion2-boolean-) | Устанавливает значение, указывающее, используется ли версия 2 протокола Sockets Layer. |
| [setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)](#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-) | Отключить проверку SSL‑сертификата для версии 2 протокола Sockets Layer |
| [setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)](#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-) | Установить SSL Socket Factory для версии 2 протокола Sockets Layer |
| [setSupportedEncryption(int value)](#setSupportedEncryption-int-) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [setSupportedEncryptionUnsafe(int value)](#setSupportedEncryptionUnsafe-int-) | Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает тайм‑аут для почтовых операций |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | Получает или задает TokenProvider, позволяющий получать токен доступа. |
| [setUseAuthentication(boolean value)](#setUseAuthentication-boolean-) | Указывает, используется ли аутентификация. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | Получает или задает логическое значение, которое контролирует, отправляются ли DefaultCredentials с запросами. |
| [setUseMultiConnection(int value)](#setUseMultiConnection-int-) | Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. |
| [setUsePipelining(PipeliningStatus value)](#setUsePipelining-com.aspose.email.PipeliningStatus-) | Получает или задает объект, указывающий, включен ли режим конвейеризации. |
| [setUsername(String value)](#setUsername-java.lang.String-) | Получает или задает имя пользователя. |
| [toString()](#toString--) |  |
| [undeleteMessages()](#undeleteMessages--) | Восстанавливает сообщения. |
| [undeleteMessages(IConnection connection)](#undeleteMessages-com.aspose.email.IConnection-) | Восстанавливает сообщения. |
| [usePasswordQuotes(boolean value)](#usePasswordQuotes-boolean-) | Устанавливает значение, указывающее, следует ли использовать кавычки в синтаксисе пароля при входе с особыми символами. |
| [validateCredentials()](#validateCredentials--) | Выполняет проверку учётных данных |
| [validateCredentials(IConnection connection)](#validateCredentials-com.aspose.email.IConnection-) | Выполняет проверку учётных данных |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Pop3Client() {#Pop3Client--}
```
public Pop3Client()
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

### Pop3Client(String host) {#Pop3Client-java.lang.String-}
```
public Pop3Client(String host)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |

### Pop3Client(String host, short securityOptions) {#Pop3Client-java.lang.String-short-}
```
public Pop3Client(String host, short securityOptions)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| securityOptions | short | Режим безопасности для почтового клиента |

### Pop3Client(String host, int port) {#Pop3Client-java.lang.String-int-}
```
public Pop3Client(String host, int port)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| порт | int | Номер порта |

### Pop3Client(String host, int port, int securityOptions) {#Pop3Client-java.lang.String-int-int-}
```
public Pop3Client(String host, int port, int securityOptions)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| порт | int | Номер порта |
| securityOptions | int | Режим безопасности для почтового клиента |

### Pop3Client(String host, String username, String password) {#Pop3Client-java.lang.String-java.lang.String-java.lang.String-}
```
public Pop3Client(String host, String username, String password)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |

### Pop3Client(String host, String username, String password, int securityOptions) {#Pop3Client-java.lang.String-java.lang.String-java.lang.String-int-}
```
public Pop3Client(String host, String username, String password, int securityOptions)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |
| securityOptions | int | Режим безопасности для почтового клиента |

### Pop3Client(String host, int port, String username, String password) {#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-}
```
public Pop3Client(String host, int port, String username, String password)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| порт | int | Номер порта |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |

### Pop3Client(String host, int port, String username, String password, int securityOptions) {#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-int-}
```
public Pop3Client(String host, int port, String username, String password, int securityOptions)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| порт | int | Номер порта |
| username | java.lang.String | Имя пользователя |
| пароль | java.lang.String | Пароль |
| securityOptions | int | Режим безопасности для почтового клиента |

### Pop3Client(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions) {#Pop3Client-java.lang.String-int-java.lang.String-java.lang.String-boolean-int-}
```
public Pop3Client(String host, int port, String username, String authInfo, boolean useOAuth, int securityOptions)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| порт | int | Номер порта |
| username | java.lang.String | Имя пользователя |
| authInfo | java.lang.String | Пароль пользователя или токен доступа XOAUTH2 |
| useOAuth | boolean | Определяет, используется ли механизм SASL XOAUTH2 для входа на сервер |
| securityOptions | int | Режим безопасности для почтового клиента |

### Pop3Client(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions) {#Pop3Client-java.lang.String-int-java.lang.String-com.aspose.email.ITokenProvider-int-}
```
public Pop3Client(String host, int port, String username, ITokenProvider tokenProvider, int securityOptions)
```


Инициализирует новый экземпляр класса [Pop3Client](../../com.aspose.email/pop3client)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String | Имя хоста |
| порт | int | Номер порта |
| username | java.lang.String | Имя пользователя |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | TokenProvider, позволяющий получать токен доступа. |
| securityOptions | int | Режим безопасности для почтового клиента |

### beginCommitDeletes() {#beginCommitDeletes--}
```
public final System.IAsyncResult beginCommitDeletes()
```


Начинает фиксировать удаления.

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginCommitDeletes(IConnection connection) {#beginCommitDeletes-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginCommitDeletes(IConnection connection)
```


Начинает фиксировать удаления.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginCommitDeletes(IConnection connection, System.AsyncCallback callback) {#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginCommitDeletes(IConnection connection, System.AsyncCallback callback)
```


Начинает фиксировать удаления.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginCommitDeletes(IConnection connection, System.AsyncCallback callback, Object state) {#beginCommitDeletes-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginCommitDeletes(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает фиксировать удаления.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginCommitDeletes(System.AsyncCallback callback) {#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginCommitDeletes(System.AsyncCallback callback)
```


Начинает фиксировать удаления.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginCommitDeletes(System.AsyncCallback callback, Object state) {#beginCommitDeletes-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginCommitDeletes(System.AsyncCallback callback, Object state)
```


Начинает фиксировать удаления.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(IConnection connection, int sequenceNumber) {#beginDeleteMessage-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, int sequenceNumber)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | sequenceNumber | int | Последовательный номер сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
|  | callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginDeleteMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
|  | state | java.lang.Object | Состояние. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(IConnection connection, String uniqueId) {#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, String uniqueId)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | uniqueId | java.lang.String | Уникальный идентификатор сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
|  | callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginDeleteMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
|  | state | java.lang.Object | Состояние. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(int sequenceNumber) {#beginDeleteMessage-int-}
```
public final System.IAsyncResult beginDeleteMessage(int sequenceNumber)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | sequenceNumber | int | Последовательный номер сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback) {#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
|  | callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginDeleteMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
|  | state | java.lang.Object | Состояние. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(String uniqueId) {#beginDeleteMessage-java.lang.String-}
```
public final System.IAsyncResult beginDeleteMessage(String uniqueId)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | uniqueId | java.lang.String | Уникальный идентификатор сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(String uniqueId, System.AsyncCallback callback) {#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessage(String uniqueId, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
|  | callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessage(String uniqueId, System.AsyncCallback callback, Object state) {#beginDeleteMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessage(String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию DeleteMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
|  | state | java.lang.Object | Состояние. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessages() {#beginDeleteMessages--}
```
public final System.IAsyncResult beginDeleteMessages()
```


Начинает асинхронно удалять все сообщения

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.
### beginDeleteMessages(IConnection connection) {#beginDeleteMessages-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginDeleteMessages(IConnection connection)
```


Начинает асинхронно удалять все сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessages(IConnection connection, System.AsyncCallback callback) {#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessages(IConnection connection, System.AsyncCallback callback)
```


Начинает асинхронно удалять все сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessages(IConnection connection, System.AsyncCallback callback, Object state) {#beginDeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает асинхронно удалять все сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
|  | state | java.lang.Object | Состояние. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessages(System.AsyncCallback callback) {#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginDeleteMessages(System.AsyncCallback callback)
```


Начинает асинхронно удалять все сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginDeleteMessages(System.AsyncCallback callback, Object state) {#beginDeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginDeleteMessages(System.AsyncCallback callback, Object state)
```


Начинает асинхронно удалять все сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
|  | state | java.lang.Object | Состояние. |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(IConnection connection, int sequenceNumber) {#beginFetchMessage-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, int sequenceNumber)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginFetchMessage-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(IConnection connection, String uniqueId) {#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, String uniqueId)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginFetchMessage-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(int sequenceNumber) {#beginFetchMessage-int-}
```
public final System.IAsyncResult beginFetchMessage(int sequenceNumber)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(int sequenceNumber, System.AsyncCallback callback) {#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(int sequenceNumber, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginFetchMessage-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(String uniqueId) {#beginFetchMessage-java.lang.String-}
```
public final System.IAsyncResult beginFetchMessage(String uniqueId)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(String uniqueId, System.AsyncCallback callback) {#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessage(String uniqueId, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessage(String uniqueId, System.AsyncCallback callback, Object state) {#beginFetchMessage-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessage(String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers) {#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback) {#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state) {#beginFetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers) {#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback) {#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state) {#beginFetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesBySequences(Iterable<Integer> sequenceNumbers, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> |  |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesByUids(IConnection connection, Iterable<String> uids) {#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--}
```
public final System.IAsyncResult beginFetchMessagesByUids(IConnection connection, Iterable<String> uids)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback) {#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback, Object state) {#beginFetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesByUids(IConnection connection, Iterable<String> uids, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesByUids(Iterable<String> uids) {#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--}
```
public final System.IAsyncResult beginFetchMessagesByUids(Iterable<String> uids)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback) {#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback, Object state) {#beginFetchMessagesByUids-java.lang.Iterable-java.lang.String--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginFetchMessagesByUids(Iterable<String> uids, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию FetchMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxInfo() {#beginGetMailboxInfo--}
```
public final System.IAsyncResult beginGetMailboxInfo()
```


Начинает получать информацию о статусе почтового ящика

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxInfo(IConnection connection) {#beginGetMailboxInfo-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection)
```


Начинает получать информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxInfo(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state) {#beginGetMailboxInfo-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)
```


Начинает получать информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback) {#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback)
```


Начинает получать информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback, Object state) {#beginGetMailboxInfo-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxInfo(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает получать информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxInfo(System.AsyncCallback callback) {#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxInfo(System.AsyncCallback callback)
```


Начинает получать информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxInfo(System.AsyncCallback callback, Object state) {#beginGetMailboxInfo-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxInfo(System.AsyncCallback callback, Object state)
```


Начинает получать информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxSize() {#beginGetMailboxSize--}
```
public final System.IAsyncResult beginGetMailboxSize()
```


Начинает асинхронно выполнять операцию GetMailboxSize

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxSize(IConnection connection) {#beginGetMailboxSize-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginGetMailboxSize(IConnection connection)
```


Начинает асинхронно выполнять операцию GetMailboxSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxSize(IConnection connection, System.AsyncCallback callback) {#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxSize(IConnection connection, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMailboxSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxSize(IConnection connection, System.AsyncCallback callback, Object state) {#beginGetMailboxSize-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxSize(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMailboxSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxSize(System.AsyncCallback callback) {#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMailboxSize(System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMailboxSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMailboxSize(System.AsyncCallback callback, Object state) {#beginGetMailboxSize-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMailboxSize(System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMailboxSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount() {#beginGetMessageCount--}
```
public final System.IAsyncResult beginGetMessageCount()
```


Начинает асинхронно выполнять операцию GetMessageCount

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(boolean closeTransaction) {#beginGetMessageCount-boolean-}
```
public final System.IAsyncResult beginGetMessageCount(boolean closeTransaction)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback) {#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback, Object state) {#beginGetMessageCount-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(boolean closeTransaction, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(IConnection connection) {#beginGetMessageCount-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(IConnection connection, boolean closeTransaction) {#beginGetMessageCount-com.aspose.email.IConnection-boolean-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, boolean closeTransaction)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback) {#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state) {#beginGetMessageCount-com.aspose.email.IConnection-boolean-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, boolean closeTransaction, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(IConnection connection, System.AsyncCallback callback) {#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(IConnection connection, System.AsyncCallback callback, Object state) {#beginGetMessageCount-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(System.AsyncCallback callback) {#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageCount(System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageCount(System.AsyncCallback callback, Object state) {#beginGetMessageCount-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageCount(System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageCount

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(IConnection connection, int sequenceNumber) {#beginGetMessageHeaders-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, int sequenceNumber)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(IConnection connection, String uniqueId) {#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, String uniqueId)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(int sequenceNumber) {#beginGetMessageHeaders-int-}
```
public final System.IAsyncResult beginGetMessageHeaders(int sequenceNumber)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(String uniqueId) {#beginGetMessageHeaders-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageHeaders(String uniqueId)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback) {#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageHeaders-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageHeaders(String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает получать заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, int sequenceNumber) {#beginGetMessageInfo-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields) {#beginGetMessageInfo-com.aspose.email.IConnection-int-int-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, int sequenceNumber, int fields, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, String uniqueId) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, String uniqueId, int fields) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, int fields)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-com.aspose.email.IConnection-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(IConnection connection, String uniqueId, int fields, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(int sequenceNumber) {#beginGetMessageInfo-int-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(int sequenceNumber, int fields) {#beginGetMessageInfo-int-int-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, int fields)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-int-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(int sequenceNumber, int fields, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(String uniqueId) {#beginGetMessageInfo-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(String uniqueId, System.AsyncCallback callback) {#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(String uniqueId, int fields) {#beginGetMessageInfo-java.lang.String-int-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, int fields)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback) {#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback, Object state) {#beginGetMessageInfo-java.lang.String-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageInfo(String uniqueId, int fields, System.AsyncCallback callback, Object state)
```


Начинает получать информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(IConnection connection, int sequenceNumber) {#beginGetMessageSize-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, int sequenceNumber)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageSize-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(IConnection connection, String uniqueId) {#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, String uniqueId)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback) {#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageSize-com.aspose.email.IConnection-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(IConnection connection, String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(int sequenceNumber) {#beginGetMessageSize-int-}
```
public final System.IAsyncResult beginGetMessageSize(int sequenceNumber)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageSize-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(String uniqueId) {#beginGetMessageSize-java.lang.String-}
```
public final System.IAsyncResult beginGetMessageSize(String uniqueId)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(String uniqueId, System.AsyncCallback callback) {#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageSize(String uniqueId, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageSize(String uniqueId, System.AsyncCallback callback, Object state) {#beginGetMessageSize-java.lang.String-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageSize(String uniqueId, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию GetMessageSize

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageUniqueId(IConnection connection, int sequenceNumber) {#beginGetMessageUniqueId-com.aspose.email.IConnection-int-}
```
public final System.IAsyncResult beginGetMessageUniqueId(IConnection connection, int sequenceNumber)
```


Начинает получать уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback)
```


Начинает получать уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageUniqueId-com.aspose.email.IConnection-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageUniqueId(IConnection connection, int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает получать уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageUniqueId(int sequenceNumber) {#beginGetMessageUniqueId-int-}
```
public final System.IAsyncResult beginGetMessageUniqueId(int sequenceNumber)
```


Начинает получать уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback) {#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback)
```


Начинает получать уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback, Object state) {#beginGetMessageUniqueId-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginGetMessageUniqueId(int sequenceNumber, System.AsyncCallback callback, Object state)
```


Начинает получать уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages() {#beginListMessages--}
```
public final System.IAsyncResult beginListMessages()
```


Начинает асинхронно выполнять операцию ListMessages

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(IConnection connection) {#beginListMessages-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginListMessages(IConnection connection)
```


Начинает асинхронно выполнять операцию ListMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(IConnection connection, MailQuery query) {#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, MailQuery query)
```


Начинает асинхронно выполнять операцию ListMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) которая представляет запрос поиска. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback) {#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию ListMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, MailQuery query, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию ListMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(IConnection connection, System.AsyncCallback callback) {#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию ListMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(IConnection connection, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию ListMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию ListMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| fields | int | Поля, которые мы хотим получить |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(MailQuery query) {#beginListMessages-com.aspose.email.MailQuery-}
```
public final System.IAsyncResult beginListMessages(MailQuery query)
```


Начинает асинхронно выполнять операцию ListMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) которая представляет запрос поиска. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(MailQuery query, System.AsyncCallback callback) {#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(MailQuery query, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию ListMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(MailQuery query, System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.email.MailQuery-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(MailQuery query, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию ListMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(System.AsyncCallback callback) {#beginListMessages-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginListMessages(System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию ListMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginListMessages(System.AsyncCallback callback, Object state) {#beginListMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginListMessages(System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию ListMessages

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList) {#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final System.IAsyncResult beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях для загрузки |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback) {#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях для загрузки |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях для загрузки |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList) {#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final System.IAsyncResult beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях для загрузки |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback) {#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях для загрузки |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList, System.AsyncCallback callback, Object state)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях для загрузки |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList) {#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback) {#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList) {#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback) {#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state) {#beginLoadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginLoadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList, System.AsyncCallback callback, Object state)
```


Начинает асинхронно загружать список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop() {#beginNoop--}
```
public final System.IAsyncResult beginNoop()
```


Начинает команду 'No operation'.

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(IConnection connection) {#beginNoop-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginNoop(IConnection connection)
```


Начинает команду 'No operation'.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(IConnection connection, System.AsyncCallback callback) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback)
```


Начинает команду 'No operation'.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(IConnection connection, System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает команду 'No operation'.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(System.AsyncCallback callback) {#beginNoop-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback)
```


Начинает команду 'No operation'.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginNoop(System.AsyncCallback callback, Object state) {#beginNoop-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginNoop(System.AsyncCallback callback, Object state)
```


Начинает команду 'No operation'.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream) {#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream) {#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(IConnection connection, String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(int sequenceNumber, OutputStream outputStream) {#beginSaveMessage-int-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(int sequenceNumber, OutputStream outputStream)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(int sequenceNumber, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(String uniqueId, OutputStream outputStream) {#beginSaveMessage-java.lang.String-java.io.OutputStream-}
```
public final System.IAsyncResult beginSaveMessage(String uniqueId, OutputStream outputStream)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback) {#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state) {#beginSaveMessage-java.lang.String-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginSaveMessage(String uniqueId, OutputStream outputStream, System.AsyncCallback callback, Object state)
```


Начинает асинхронно выполнять операцию SaveMessage

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginUndeleteMessages() {#beginUndeleteMessages--}
```
public final System.IAsyncResult beginUndeleteMessages()
```


Начинает восстанавливать сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они будут размечены.

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginUndeleteMessages(IConnection connection) {#beginUndeleteMessages-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginUndeleteMessages(IConnection connection)
```


Начинает восстанавливать сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они будут размечены.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginUndeleteMessages(IConnection connection, System.AsyncCallback callback) {#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginUndeleteMessages(IConnection connection, System.AsyncCallback callback)
```


Начинает восстанавливать сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они будут размечены.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginUndeleteMessages(IConnection connection, System.AsyncCallback callback, Object state) {#beginUndeleteMessages-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginUndeleteMessages(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает восстанавливать сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они будут размечены.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginUndeleteMessages(System.AsyncCallback callback) {#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginUndeleteMessages(System.AsyncCallback callback)
```


Начинает восстанавливать сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они будут размечены.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginUndeleteMessages(System.AsyncCallback callback, Object state) {#beginUndeleteMessages-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginUndeleteMessages(System.AsyncCallback callback, Object state)
```


Начинает восстанавливать сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они будут размечены.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials() {#beginValidateCredentials--}
```
public final System.IAsyncResult beginValidateCredentials()
```


Начинает выполнять проверку учетных данных

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(IConnection connection) {#beginValidateCredentials-com.aspose.email.IConnection-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.email.IConnection-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(IConnection connection, System.AsyncCallback callback, Object state)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(System.AsyncCallback callback) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### beginValidateCredentials(System.AsyncCallback callback, Object state) {#beginValidateCredentials-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginValidateCredentials(System.AsyncCallback callback, Object state)
```


Начинает выполнять проверку учетных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| callback | com.aspose.ms.System.AsyncCallback | Ссылается на метод, который будет вызван, когда соответствующая асинхронная операция завершится. |
| state | java.lang.Object | Состояние. |

**Returns:**
com.aspose.ms.System.IAsyncResult — IAsyncResult, представляющий статус асинхронной операции.
### bindIPEndPoint(BindIPEndPointHandler handler) {#bindIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void bindIPEndPoint(BindIPEndPointHandler handler)
```


Связывает сокет с локальной конечной точкой.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### cancelAsyncOperation(System.IAsyncResult asyncResult) {#cancelAsyncOperation-com.aspose.ms.System.IAsyncResult-}
```
public final void cancelAsyncOperation(System.IAsyncResult asyncResult)
```


Отменяет асинхронную операцию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Определяет асинхронную операцию для отмены. |

### close() {#close--}
```
public void close()
```




### commitDeletes() {#commitDeletes--}
```
public final void commitDeletes()
```


Подтверждает удаление

### commitDeletes(IConnection connection) {#commitDeletes-com.aspose.email.IConnection-}
```
public final void commitDeletes(IConnection connection)
```


Подтверждает удаление

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

### commitDeletes(int sleep) {#commitDeletes-int-}
```
public final void commitDeletes(int sleep)
```


Подтверждает удаление

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sleep | int | Тайм‑аут в миллисекундах |

### connectIPEndPoint(BindIPEndPointHandler handler) {#connectIPEndPoint-com.aspose.email.BindIPEndPointHandler-}
```
public void connectIPEndPoint(BindIPEndPointHandler handler)
```


Связывает сокет с удалённой конечной точкой.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| handler | [BindIPEndPointHandler](../../com.aspose.email/bindipendpointhandler) |  |

### createConnection() {#createConnection--}
```
public IConnection createConnection()
```


Создаёт новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). Вызов этого метода аналогичен вызову CreateConnection(createAsDefaultConnection = false). Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### createConnection(boolean createAsDefaultConnection) {#createConnection-boolean-}
```
public IConnection createConnection(boolean createAsDefaultConnection)
```


Создаёт новое (по умолчанию или независимое) соединение для операций. Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| createAsDefaultConnection | boolean | Указывает, должно ли соединение быть создано как соединение по умолчанию для текущего потока. |

**Returns:**
[IConnection](../../com.aspose.email/iconnection) - Returns connection object
### deleteMessage(IConnection connection, int sequenceNumber) {#deleteMessage-com.aspose.email.IConnection-int-}
```
public final void deleteMessage(IConnection connection, int sequenceNumber)
```


Удаляет сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | sequenceNumber | int | Последовательный номер сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

### deleteMessage(IConnection connection, String uniqueId) {#deleteMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final void deleteMessage(IConnection connection, String uniqueId)
```


Удаляет сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | uniqueId | java.lang.String | Уникальный идентификатор сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

### deleteMessage(int sequenceNumber) {#deleteMessage-int-}
```
public final void deleteMessage(int sequenceNumber)
```


Удаляет сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | sequenceNumber | int | Последовательный номер сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

### deleteMessage(String uniqueId) {#deleteMessage-java.lang.String-}
```
public final void deleteMessage(String uniqueId)
```


Удаляет сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | uniqueId | java.lang.String | Уникальный идентификатор сообщения |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

### deleteMessages() {#deleteMessages--}
```
public final void deleteMessages()
```


Удаляет все сообщения

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE.

### deleteMessages(IConnection connection) {#deleteMessages-com.aspose.email.IConnection-}
```
public final void deleteMessages(IConnection connection)
```


Удаляет все сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

--------------------

Сервер POP3 помечает сообщение как удалённое. Сервер POP3 фактически не удаляет сообщение, пока сеанс POP3 не перейдёт в состояние UPDATE. |

### dispose() {#dispose--}
```
public void dispose()
```


Завершает все операции с сервером.

### endCommitDeletes(System.IAsyncResult asyncResult) {#endCommitDeletes-com.aspose.ms.System.IAsyncResult-}
```
public final void endCommitDeletes(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endDeleteMessage(System.IAsyncResult asyncResult) {#endDeleteMessage-com.aspose.ms.System.IAsyncResult-}
```
public final void endDeleteMessage(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endDeleteMessages(System.IAsyncResult asyncResult) {#endDeleteMessages-com.aspose.ms.System.IAsyncResult-}
```
public final void endDeleteMessages(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endFetchMessage(System.IAsyncResult asyncResult) {#endFetchMessage-com.aspose.ms.System.IAsyncResult-}
```
public final MailMessage endFetchMessage(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### endFetchMessages(System.IAsyncResult asyncResult) {#endFetchMessages-com.aspose.ms.System.IAsyncResult-}
```
public final Iterable<MailMessage> endFetchMessages(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - Список объектов [MailMessage](../../com.aspose.email/mailmessage)
### endGetMailboxInfo(System.IAsyncResult asyncResult) {#endGetMailboxInfo-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MailboxInfo endGetMailboxInfo(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### endGetMailboxSize(System.IAsyncResult asyncResult) {#endGetMailboxSize-com.aspose.ms.System.IAsyncResult-}
```
public final long endGetMailboxSize(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
long - размер почтового ящика в байтах
### endGetMessageCount(System.IAsyncResult asyncResult) {#endGetMessageCount-com.aspose.ms.System.IAsyncResult-}
```
public final int endGetMessageCount(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
int - количество сообщений
### endGetMessageHeaders(System.IAsyncResult asyncResult) {#endGetMessageHeaders-com.aspose.ms.System.IAsyncResult-}
```
public final HeaderCollection endGetMessageHeaders(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection)
### endGetMessageInfo(System.IAsyncResult asyncResult) {#endGetMessageInfo-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MessageInfo endGetMessageInfo(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo)
### endGetMessageSize(System.IAsyncResult asyncResult) {#endGetMessageSize-com.aspose.ms.System.IAsyncResult-}
```
public final long endGetMessageSize(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
long - размер сообщения в байтах
### endGetMessageUniqueId(System.IAsyncResult asyncResult) {#endGetMessageUniqueId-com.aspose.ms.System.IAsyncResult-}
```
public final String endGetMessageUniqueId(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult |  |

**Returns:**
java.lang.String - Строка, представляющая uid сообщения
### endListMessages(System.IAsyncResult asyncResult) {#endListMessages-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MessageInfoCollection endListMessages(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Returns collection of Pop3MessageInfo
### endLoadMessageInfoList(System.IAsyncResult asyncResult) {#endLoadMessageInfoList-com.aspose.ms.System.IAsyncResult-}
```
public final Pop3MessageInfoCollection endLoadMessageInfoList(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### endNoop(System.IAsyncResult asyncResult) {#endNoop-com.aspose.ms.System.IAsyncResult-}
```
public final void endNoop(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endSaveMessage(System.IAsyncResult asyncResult) {#endSaveMessage-com.aspose.ms.System.IAsyncResult-}
```
public final void endSaveMessage(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endUndeleteMessages(System.IAsyncResult asyncResult) {#endUndeleteMessages-com.aspose.ms.System.IAsyncResult-}
```
public final void endUndeleteMessages(System.IAsyncResult asyncResult)
```


Ожидает завершения асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

### endValidateCredentials(System.IAsyncResult asyncResult) {#endValidateCredentials-com.aspose.ms.System.IAsyncResult-}
```
public final boolean endValidateCredentials(System.IAsyncResult asyncResult)
```


Ожидает завершения ожидающей асинхронной операции.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| asyncResult | com.aspose.ms.System.IAsyncResult | Ссылка на ожидающий асинхронный запрос, который нужно дождаться. |

**Returns:**
boolean - True, если аутентификация прошла успешно, иначе false.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### fetchMessage(IConnection connection, int sequenceNumber) {#fetchMessage-com.aspose.email.IConnection-int-}
```
public final MailMessage fetchMessage(IConnection connection, int sequenceNumber)
```


Получает сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessage(IConnection connection, String uniqueId) {#fetchMessage-com.aspose.email.IConnection-java.lang.String-}
```
public final MailMessage fetchMessage(IConnection connection, String uniqueId)
```


Получает сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessage(int sequenceNumber) {#fetchMessage-int-}
```
public final MailMessage fetchMessage(int sequenceNumber)
```


Получает сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessage(String uniqueId) {#fetchMessage-java.lang.String-}
```
public final MailMessage fetchMessage(String uniqueId)
```


Получает сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message
### fetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers) {#fetchMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final Iterable<MailMessage> fetchMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumbers)
```


Получает сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> | Последовательные номера сообщений |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - Список объектов [MailMessage](../../com.aspose.email/mailmessage)
### fetchMessagesBySequences(Iterable<Integer> sequenceNumbers) {#fetchMessagesBySequences-java.lang.Iterable-java.lang.Integer--}
```
public final Iterable<MailMessage> fetchMessagesBySequences(Iterable<Integer> sequenceNumbers)
```


Получает сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumbers | java.lang.Iterable<java.lang.Integer> | Последовательные номера сообщений |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - Список объектов [MailMessage](../../com.aspose.email/mailmessage)
### fetchMessagesByUids(IConnection connection, Iterable<String> uids) {#fetchMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--}
```
public final Iterable<MailMessage> fetchMessagesByUids(IConnection connection, Iterable<String> uids)
```


Получает сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - Список объектов [MailMessage](../../com.aspose.email/mailmessage)
### fetchMessagesByUids(Iterable<String> uids) {#fetchMessagesByUids-java.lang.Iterable-java.lang.String--}
```
public final Iterable<MailMessage> fetchMessagesByUids(Iterable<String> uids)
```


Получает сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uids | java.lang.Iterable<java.lang.String> | Последовательные номера сообщений |

**Returns:**
java.lang.Iterable<com.aspose.email.MailMessage> - Список объектов [MailMessage](../../com.aspose.email/mailmessage)
### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


Получает или задает токен доступа.

Значение: Строка, представляющая токен доступа.

**Returns:**
java.lang.String
### getAllowedAuthentication() {#getAllowedAuthentication--}
```
public final long getAllowedAuthentication()
```


Получает или задает перечисление разрешённых пользователем типов аутентификации

**Returns:**
long
### getCapabilities() {#getCapabilities--}
```
public String[] getCapabilities()
```


Получает возможности.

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


Содержит коллекцию клиентских сертификатов

**Returns:**
com.aspose.ms.System.Security.Cryptography.X509Certificates.X509CertificateCollection
### getConnectionAsgmtMode() {#getConnectionAsgmtMode--}
```
public int getConnectionAsgmtMode()
```


Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. - Соединение по умолчанию — это соединение, являющееся соединением по умолчанию для некоторого потока. Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение. На один поток может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection(createAsDefaultConnection = true). Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение. - Независимые соединения — это соединения, не связанные с потоками. Они могут быть созданы вручную и должны использоваться явно в качестве параметра метода. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection() или EmailClient.CreateConnection(createAsDefaultConnection = false). Существуют следующие типы распределения соединений: - ConnectionAsgmtType.UseMainOrDefault Этот режим используется по умолчанию в почтовых клиентах. Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было передано явно в качестве параметра метода. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection. Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, который выполняется в потоке. - ConnectionAsgmtType.UseMain Почтовый клиент использует основное соединение для всех операций из нескольких потоков. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь не может создавать соединения по умолчанию. Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. - ConnectionAsgmtType.UseDefault Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение в этом режиме не используется. Если соединение по умолчанию не было создано для некоторого потока (при первом вызове метода почтового клиента), почтовый клиент создаёт соединение по умолчанию неявно для потока перед выполнением первой операции. Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, так как они создаются автоматически. Когда соединение по умолчанию для потока создаётся, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, который выполняется в потоке.

**Returns:**
int
### getConnectionCheckupPeriod() {#getConnectionCheckupPeriod--}
```
public int getConnectionCheckupPeriod()
```


Период проверки соединения в миллисекундах. Значение по умолчанию — 5 мин.

**Returns:**
int
### getConnectionState() {#getConnectionState--}
```
public final int getConnectionState()
```


Получает текущее состояние соединения.

**Returns:**
int
### getConnectionsQuantity() {#getConnectionsQuantity--}
```
public int getConnectionsQuantity()
```


Получает или задает количество соединений в режиме множественного соединения

**Returns:**
int
### getCurrentConnection() {#getCurrentConnection--}
```
public IConnection getCurrentConnection()
```


Получает текущее соединение в соответствии с параметром ConnectionAsgmtMode

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getDefaultPort() {#getDefaultPort--}
```
public int getDefaultPort()
```


Получает порт по умолчанию для клиента

**Returns:**
int
### getEnableLogger() {#getEnableLogger--}
```
public final boolean getEnableLogger()
```


Получает или задает значение, позволяющее включать/выключать журналирование

**Returns:**
boolean
### getGreetingTimeout() {#getGreetingTimeout--}
```
public final int getGreetingTimeout()
```


Получает или задает тайм‑аут приветствия, используемый при установке соединения. Обратите внимание, тайм‑аут приветствия не может быть бесконечным. Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователи должны использовать свойство EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)). Значения этого свойства должны иметь длительные интервалы, чтобы не препятствовать длительным операциям. Однако в некоторых случаях, если EmailClient будет использовать только свойство Timeout, установка соединения может занять много времени. Например, почтовый клиент может использовать автоматический режим установления соединения. В этом режиме клиент последовательно перебирает все возможные параметры соединения, пока соединение не будет установлено. Серверы SMTP, IMAP и POP3 при корректном установлении соединения отправляют клиенту строку приветствия. Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. Если режим соединения не совпадает (например, сервер ожидает неявное SSL‑соединение, а клиент пытается установить незащищённое или явное SSL‑соединение), сервер не отправит строку приветствия. В этом случае пользователь будет ждать долго, пока тайм‑аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм‑аут для строки приветствия и сократить время автоматического установления соединения.

Значение: тайм‑аут приветствия в миллисекундах

**Returns:**
int
### getHost() {#getHost--}
```
public String getHost()
```


Получает или задает имя хоста.

Значение: имя хоста.

**Returns:**
java.lang.String
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getMailboxInfo() {#getMailboxInfo--}
```
public final Pop3MailboxInfo getMailboxInfo()
```


Получает информацию о статусе почтового ящика

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxInfo(boolean closeTransaction) {#getMailboxInfo-boolean-}
```
public final Pop3MailboxInfo getMailboxInfo(boolean closeTransaction)
```


Получает информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxInfo(IConnection connection) {#getMailboxInfo-com.aspose.email.IConnection-}
```
public final Pop3MailboxInfo getMailboxInfo(IConnection connection)
```


Получает информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxInfo(IConnection connection, boolean closeTransaction) {#getMailboxInfo-com.aspose.email.IConnection-boolean-}
```
public final Pop3MailboxInfo getMailboxInfo(IConnection connection, boolean closeTransaction)
```


Получает информацию о статусе почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

**Returns:**
[Pop3MailboxInfo](../../com.aspose.email/pop3mailboxinfo) - Mailbox information
### getMailboxSize() {#getMailboxSize--}
```
public final long getMailboxSize()
```


Получает размер почтового ящика

**Returns:**
long - размер почтового ящика в байтах
### getMailboxSize(IConnection connection) {#getMailboxSize-com.aspose.email.IConnection-}
```
public final long getMailboxSize(IConnection connection)
```


Получает размер почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
long - размер почтового ящика в байтах
### getMessageCount() {#getMessageCount--}
```
public final int getMessageCount()
```


Получает количество сообщений

**Returns:**
int - количество сообщений
### getMessageCount(boolean closeTransaction) {#getMessageCount-boolean-}
```
public final int getMessageCount(boolean closeTransaction)
```


Получает количество сообщений

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

**Returns:**
int - количество сообщений
### getMessageCount(IConnection connection) {#getMessageCount-com.aspose.email.IConnection-}
```
public final int getMessageCount(IConnection connection)
```


Получает количество сообщений

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
int - количество сообщений
### getMessageCount(IConnection connection, boolean closeTransaction) {#getMessageCount-com.aspose.email.IConnection-boolean-}
```
public final int getMessageCount(IConnection connection, boolean closeTransaction)
```


Получает количество сообщений

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

**Returns:**
int - количество сообщений
### getMessageHeaders(IConnection connection, int sequenceNumber) {#getMessageHeaders-com.aspose.email.IConnection-int-}
```
public final HeaderCollection getMessageHeaders(IConnection connection, int sequenceNumber)
```


Получает заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageHeaders(IConnection connection, String uniqueId) {#getMessageHeaders-com.aspose.email.IConnection-java.lang.String-}
```
public final HeaderCollection getMessageHeaders(IConnection connection, String uniqueId)
```


Получает заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageHeaders(int sequenceNumber) {#getMessageHeaders-int-}
```
public final HeaderCollection getMessageHeaders(int sequenceNumber)
```


Получает заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageHeaders(String uniqueId) {#getMessageHeaders-java.lang.String-}
```
public final HeaderCollection getMessageHeaders(String uniqueId)
```


Получает заголовки сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection) - HeaderCollection that represents collection of the headers
### getMessageInfo(IConnection connection, int sequenceNumber) {#getMessageInfo-com.aspose.email.IConnection-int-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, int sequenceNumber)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(IConnection connection, int sequenceNumber, int fields) {#getMessageInfo-com.aspose.email.IConnection-int-int-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, int sequenceNumber, int fields)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(IConnection connection, String uniqueId) {#getMessageInfo-com.aspose.email.IConnection-java.lang.String-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, String uniqueId)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(IConnection connection, String uniqueId, int fields) {#getMessageInfo-com.aspose.email.IConnection-java.lang.String-int-}
```
public final Pop3MessageInfo getMessageInfo(IConnection connection, String uniqueId, int fields)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(int sequenceNumber) {#getMessageInfo-int-}
```
public final Pop3MessageInfo getMessageInfo(int sequenceNumber)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(int sequenceNumber, int fields) {#getMessageInfo-int-int-}
```
public final Pop3MessageInfo getMessageInfo(int sequenceNumber, int fields)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(String uniqueId) {#getMessageInfo-java.lang.String-}
```
public final Pop3MessageInfo getMessageInfo(String uniqueId)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageInfo(String uniqueId, int fields) {#getMessageInfo-java.lang.String-int-}
```
public final Pop3MessageInfo getMessageInfo(String uniqueId, int fields)
```


Получает информацию об этом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fields | int | Поля, которые мы хотим получить |

**Returns:**
[Pop3MessageInfo](../../com.aspose.email/pop3messageinfo) - Pop3MessageInfo
### getMessageSize(IConnection connection, int sequenceNumber) {#getMessageSize-com.aspose.email.IConnection-int-}
```
public final long getMessageSize(IConnection connection, int sequenceNumber)
```


Получает размер сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
long - размер сообщения в байтах
### getMessageSize(IConnection connection, String uniqueId) {#getMessageSize-com.aspose.email.IConnection-java.lang.String-}
```
public final long getMessageSize(IConnection connection, String uniqueId)
```


Получает размер сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
long - размер сообщения в байтах
### getMessageSize(int sequenceNumber) {#getMessageSize-int-}
```
public final long getMessageSize(int sequenceNumber)
```


Получает размер сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
long - размер сообщения в байтах
### getMessageSize(String uniqueId) {#getMessageSize-java.lang.String-}
```
public final long getMessageSize(String uniqueId)
```


Получает размер сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |

**Returns:**
long - размер сообщения в байтах
### getMessageUniqueId(IConnection connection, int sequenceNumber) {#getMessageUniqueId-com.aspose.email.IConnection-int-}
```
public final String getMessageUniqueId(IConnection connection, int sequenceNumber)
```


Получает уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
java.lang.String - Строка, представляющая uid сообщения
### getMessageUniqueId(int sequenceNumber) {#getMessageUniqueId-int-}
```
public final String getMessageUniqueId(int sequenceNumber)
```


Получает уникальный идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |

**Returns:**
java.lang.String - Строка, представляющая uid сообщения
### getPassword() {#getPassword--}
```
public String getPassword()
```


Получает или задает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент.

Значение: строка, представляющая пароль.

**Returns:**
java.lang.String
### getPort() {#getPort--}
```
public int getPort()
```


Получает или задает порт.

Значение: номер порта.

**Returns:**
int
### getProxy() {#getProxy--}
```
public Proxy getProxy()
```


Получает или задает прокси для клиента

**Returns:**
[Proxy](../../com.aspose.email/proxy)
### getSecurityOptions() {#getSecurityOptions--}
```
public int getSecurityOptions()
```


Режим безопасности для почтового клиента

**Returns:**
int
### getSupportedAuthentication() {#getSupportedAuthentication--}
```
public final long getSupportedAuthentication()
```


Получает перечисление поддерживаемых сервером типов аутентификации

**Returns:**
long
### getSupportedEncryption() {#getSupportedEncryption--}
```
public int getSupportedEncryption()
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .NET Framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ ФРЕЙМВОРКА, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) для получения более подробной информации. Используйте метод \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int), если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls | Tls11 | Tls12 | Tls13 (если ваша текущая версия .NET Framework поддерживает эти версии TLS).

**Returns:**
int
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


Получает или задает тайм‑аут для почтовых операций

Значение: тайм‑аут в миллисекундах

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public final ITokenProvider getTokenProvider()
```


Получает или задает TokenProvider, позволяющий получать токен доступа.

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### getUseAuthentication() {#getUseAuthentication--}
```
public boolean getUseAuthentication()
```


Указывает, используется ли аутентификация.

**Returns:**
boolean
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Returns:**
boolean
### getUseDefaultCredentials() {#getUseDefaultCredentials--}
```
public boolean getUseDefaultCredentials()
```


Получает или задает логическое значение, контролирующее, отправляются ли DefaultCredentials с запросами. Эта опция используется ТОЛЬКО с NTLM‑аутентификацией!

**Returns:**
boolean
### getUseMultiConnection() {#getUseMultiConnection--}
```
public int getUseMultiConnection()
```


Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности.

**Returns:**
int
### getUsePipelining() {#getUsePipelining--}
```
public PipeliningStatus getUsePipelining()
```


Получает или задает объект, указывающий, включен ли режим конвейеризации.

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus)
### getUsername() {#getUsername--}
```
public String getUsername()
```


Получает или задает имя пользователя.

Значение: строка имени пользователя.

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


Список сообщений. Получает информацию для каждого сообщения

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список
### listMessages(boolean closeTransaction) {#listMessages-boolean-}
```
public final Pop3MessageInfoCollection listMessages(boolean closeTransaction)
```


Список сообщений. Получает информацию для каждого сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection) {#listMessages-com.aspose.email.IConnection-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection)
```


Список сообщений. Получает информацию для каждого сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection, boolean closeTransaction) {#listMessages-com.aspose.email.IConnection-boolean-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, boolean closeTransaction)
```


Список сообщений. Получает информацию для каждого сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection, MailQuery query) {#listMessages-com.aspose.email.IConnection-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, MailQuery query)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Collection of Pop3MessageInfo objects.
### listMessages(IConnection connection, int fields) {#listMessages-com.aspose.email.IConnection-int-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, int fields)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | fields | int | Поля, которые мы хотим получить |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query) {#listMessages-com.aspose.email.IConnection-int-boolean-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(IConnection connection, int fields, boolean closeTransaction, MailQuery query)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| fields | int | Поля, которые мы хотим получить |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(MailQuery query) {#listMessages-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(MailQuery query)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Collection of Pop3MessageInfo objects.
### listMessages(int fields) {#listMessages-int-}
```
public final Pop3MessageInfoCollection listMessages(int fields)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | fields | int | Поля, которые мы хотим получить |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessages(int fields, boolean closeTransaction, MailQuery query) {#listMessages-int-boolean-com.aspose.email.MailQuery-}
```
public final Pop3MessageInfoCollection listMessages(int fields, boolean closeTransaction, MailQuery query)
```


Перечисляет сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fields | int | Поля, которые мы хотим получить |
| closeTransaction | boolean | Указывает, нужно ли закрыть текущую транзакцию перед получением списка. |
| query | [MailQuery](../../com.aspose.email/mailquery) | Объект [MailQuery](../../com.aspose.email/mailquery). |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumberLst) {#listMessagesBySequences-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection listMessagesBySequences(IConnection connection, Iterable<Integer> sequenceNumberLst)
```


Список сообщений. Получает информацию для каждого сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | sequenceNumberLst | java.lang.Iterable<java.lang.Integer> | список sequenceNumber для [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo), получаемый с сервера. |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesBySequences(Iterable<Integer> sequenceNumberLst) {#listMessagesBySequences-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection listMessagesBySequences(Iterable<Integer> sequenceNumberLst)
```


Список сообщений. Получает информацию для каждого сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | sequenceNumberLst | java.lang.Iterable<java.lang.Integer> | список sequenceNumber для [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo), получаемый с сервера. |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesByUids(IConnection connection, Iterable<String> uniqueIdLst) {#listMessagesByUids-com.aspose.email.IConnection-java.lang.Iterable-java.lang.String--}
```
public final Pop3MessageInfoCollection listMessagesByUids(IConnection connection, Iterable<String> uniqueIdLst)
```


Список сообщений. Получает информацию для каждого сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
|  | uniqueIdLst | java.lang.Iterable<java.lang.String> | список UniqueId для [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo), получаемый с сервера. |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### listMessagesByUids(Iterable<String> uniqueIdLst) {#listMessagesByUids-java.lang.Iterable-java.lang.String--}
```
public final Pop3MessageInfoCollection listMessagesByUids(Iterable<String> uniqueIdLst)
```


Список сообщений. Получает информацию для каждого сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | uniqueIdLst | java.lang.Iterable<java.lang.String> | список UniqueId для [Pop3MessageInfo](../../com.aspose.email/pop3messageinfo), получаемый с сервера. |

--------------------

Обратите внимание, что сообщения, помеченные как удалённые, не включаются в список |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList) {#loadMessageInfoList-com.aspose.email.IConnection-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final Pop3MessageInfoCollection loadMessageInfoList(IConnection connection, Iterable<Pop3MessageInfo> messageInfoList)
```


Загружает список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList) {#loadMessageInfoList-java.lang.Iterable-com.aspose.email.Pop3MessageInfo--}
```
public final Pop3MessageInfoCollection loadMessageInfoList(Iterable<Pop3MessageInfo> messageInfoList)
```


Загружает список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfoList | java.lang.Iterable<com.aspose.email.Pop3MessageInfo> | Список информации о сообщениях |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList) {#loadMessageInfoListBySequence-com.aspose.email.IConnection-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection loadMessageInfoListBySequence(IConnection connection, Iterable<Integer> sequenceNumberList)
```


Загружает список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### loadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList) {#loadMessageInfoListBySequence-java.lang.Iterable-java.lang.Integer--}
```
public final Pop3MessageInfoCollection loadMessageInfoListBySequence(Iterable<Integer> sequenceNumberList)
```


Загружает список Pop3MessageInfo

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumberList | java.lang.Iterable<java.lang.Integer> | Список последовательных номеров сообщений |

**Returns:**
[Pop3MessageInfoCollection](../../com.aspose.email/pop3messageinfocollection) - Pop3MessageInfoCollection
### noop() {#noop--}
```
public void noop()
```


Команда 'No operation'

### noop(IConnection connection) {#noop-com.aspose.email.IConnection-}
```
public void noop(IConnection connection)
```


Команда 'No operation'

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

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


Сбрасывает настройки журналирования к значениям по умолчанию.

### saveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream) {#saveMessage-com.aspose.email.IConnection-int-java.io.OutputStream-}
```
public final void saveMessage(IConnection connection, int sequenceNumber, OutputStream outputStream)
```


Получает и сохраняет сообщение как поток

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

### saveMessage(IConnection connection, int sequenceNumber, String fileName) {#saveMessage-com.aspose.email.IConnection-int-java.lang.String-}
```
public final void saveMessage(IConnection connection, int sequenceNumber, String fileName)
```


Получает и сохраняет сообщение в файл

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| sequenceNumber | int | Последовательный номер сообщения |
| fileName | java.lang.String | Имя файла сообщения |

### saveMessage(IConnection connection, String uniqueId, OutputStream outputStream) {#saveMessage-com.aspose.email.IConnection-java.lang.String-java.io.OutputStream-}
```
public final void saveMessage(IConnection connection, String uniqueId, OutputStream outputStream)
```


Получает и сохраняет сообщение как поток

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

### saveMessage(IConnection connection, String uniqueId, String fileName) {#saveMessage-com.aspose.email.IConnection-java.lang.String-java.lang.String-}
```
public final void saveMessage(IConnection connection, String uniqueId, String fileName)
```


Получает и сохраняет сообщение в файл

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fileName | java.lang.String | Имя файла сообщения |

### saveMessage(int sequenceNumber, OutputStream outputStream) {#saveMessage-int-java.io.OutputStream-}
```
public final void saveMessage(int sequenceNumber, OutputStream outputStream)
```


Получает и сохраняет сообщение как поток

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

### saveMessage(int sequenceNumber, String fileName) {#saveMessage-int-java.lang.String-}
```
public final void saveMessage(int sequenceNumber, String fileName)
```


Получает и сохраняет сообщение в файл

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sequenceNumber | int | Последовательный номер сообщения |
| fileName | java.lang.String | Имя файла сообщения |

### saveMessage(String uniqueId, OutputStream outputStream) {#saveMessage-java.lang.String-java.io.OutputStream-}
```
public final void saveMessage(String uniqueId, OutputStream outputStream)
```


Получает и сохраняет сообщение как поток

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| outputStream | java.io.OutputStream | Поток, в котором будет сохранено сообщение |

### saveMessage(String uniqueId, String fileName) {#saveMessage-java.lang.String-java.lang.String-}
```
public final void saveMessage(String uniqueId, String fileName)
```


Получает и сохраняет сообщение в файл

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId | java.lang.String | Уникальный идентификатор сообщения |
| fileName | java.lang.String | Имя файла сообщения |

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public void setAccessToken(String value)
```


Получает или задает токен доступа.

Значение: Строка, представляющая токен доступа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setAllowedAuthentication(long value) {#setAllowedAuthentication-long-}
```
public final void setAllowedAuthentication(long value)
```


Получает или задает перечисление разрешённых пользователем типов аутентификации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | long |  |

### setConnectionAsgmtMode(int value) {#setConnectionAsgmtMode-int-}
```
public void setConnectionAsgmtMode(int value)
```


Получает или задает значение, определяющее режим распределения соединений в многопоточной среде. Существуют следующие типы соединений: - Основное соединение — это соединение, создаваемое и освобождаемое вместе с почтовым клиентом. Оно не может быть создано или освобождено вручную. - Соединение по умолчанию — это соединение, являющееся соединением по умолчанию для некоторого потока. Если соединение по умолчанию существует и ConnectionAsgmtMode позволяет, все методы почтового клиента, выполняемые в этом потоке, будут неявно использовать это соединение. На один поток может существовать только одно соединение по умолчанию. Оно может быть создано вручную или автоматически. Это зависит от свойства EmailClient.ConnectionAsgmtMode. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection(createAsDefaultConnection = true). Если соединение по умолчанию не используется (зависит от режима распределения соединений), вместо него неявно используется основное соединение. - Независимые соединения — это соединения, не связанные с потоками. Они могут быть созданы вручную и должны использоваться явно в качестве параметра метода. Такие соединения могут быть созданы вручную с помощью метода EmailClient.CreateConnection() или EmailClient.CreateConnection(createAsDefaultConnection = false). Существуют следующие типы распределения соединений: - ConnectionAsgmtType.UseMainOrDefault Этот режим используется по умолчанию в почтовых клиентах. Почтовый клиент использует основное соединение для всех операций из нескольких потоков, если соединение по умолчанию не было создано или соединение не было передано явно в качестве параметра метода. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь может создавать соединения по умолчанию для потоков с помощью метода CreateConnection. Если соединение по умолчанию для потока создано, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Если соединение по умолчанию для потока не создано, основное соединение используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию (если он его использует) в конце кода, который выполняется в потоке. - ConnectionAsgmtType.UseMain Почтовый клиент использует основное соединение для всех операций из нескольких потоков. Основное соединение — это соединение, которое создаётся одновременно с почтовым клиентом. Пользователь не может создавать соединения по умолчанию. Пользователь может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. - ConnectionAsgmtType.UseDefault Почтовый клиент неявно использует только соединения по умолчанию для всех операций из нескольких потоков. Основное соединение в этом режиме не используется. Если соединение по умолчанию не было создано для некоторого потока (при первом вызове метода почтового клиента), почтовый клиент создаёт соединение по умолчанию неявно для потока перед выполнением первой операции. Пользователь не может создавать соединения по умолчанию для потоков с помощью метода CreateConnection, так как они создаются автоматически. Когда соединение по умолчанию для потока создаётся, оно неявно используется для всех методов почтового клиента, вызываемых в этом потоке. Пользователь также может создавать соединения, не связанные с потоками (не соединения по умолчанию), с помощью метода CreateConnection. Если пользователь хочет использовать другие соединения (не основное и не по умолчанию), он должен передать это соединение явно в качестве параметра метода, который он хочет вызвать. Пользователь может дополнительно создавать любое количество соединений. Соединение по умолчанию может быть только одно на поток. Обратите внимание, что соединения по умолчанию работают корректно, если пользователь использует объекты Thread для многозадачного программирования. Если пользователь использует ConnectionPool или объекты Task для многозадачного программирования, этот режим может привести к некорректному поведению программы. Чтобы избежать этой проблемы, пользователь должен вручную освобождать соединение по умолчанию в конце кода, который выполняется в потоке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setConnectionCheckupPeriod(int value) {#setConnectionCheckupPeriod-int-}
```
public void setConnectionCheckupPeriod(int value)
```


Период проверки соединения в миллисекундах. Значение по умолчанию — 5 мин.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setConnectionsQuantity(int value) {#setConnectionsQuantity-int-}
```
public void setConnectionsQuantity(int value)
```


Получает или задает количество соединений в режиме множественного соединения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setEnableLogger(boolean value) {#setEnableLogger-boolean-}
```
public final void setEnableLogger(boolean value)
```


Получает или задает значение, позволяющее включать/выключать журналирование

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setGreetingTimeout(int value) {#setGreetingTimeout-int-}
```
public final void setGreetingTimeout(int value)
```


Получает или задает тайм‑аут приветствия, используемый при установке соединения. Обратите внимание, тайм‑аут приветствия не может быть бесконечным. Почтовые клиенты могут выполнять достаточно длительные операции. Чтобы ограничить время операций, пользователи должны использовать свойство EmailClient.Timeout (\#getTimeout.getTimeout/\#setTimeout(int).setTimeout(int)). Значения этого свойства должны иметь длительные интервалы, чтобы не препятствовать длительным операциям. Однако в некоторых случаях, если EmailClient будет использовать только свойство Timeout, установка соединения может занять много времени. Например, почтовый клиент может использовать автоматический режим установления соединения. В этом режиме клиент последовательно перебирает все возможные параметры соединения, пока соединение не будет установлено. Серверы SMTP, IMAP и POP3 при корректном установлении соединения отправляют клиенту строку приветствия. Серверы могут использовать неявную или явную (START TLS) инициацию SSL/TLS соединения. Если режим соединения не совпадает (например, сервер ожидает неявное SSL‑соединение, а клиент пытается установить незащищённое или явное SSL‑соединение), сервер не отправит строку приветствия. В этом случае пользователь будет ждать долго, пока тайм‑аут не достигнет строки приветствия, и клиент перейдёт к следующему варианту соединения. Чтобы избежать этой проблемы, было введено свойство GreetingTimeout. Это свойство позволяет задать тайм‑аут для строки приветствия и сократить время автоматического установления соединения.

Значение: тайм‑аут приветствия в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setHost(String value) {#setHost-java.lang.String-}
```
public void setHost(String value)
```


Получает или задает имя хоста.

Значение: имя хоста.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала |

### setLogFileName(String value, boolean showDebugLog) {#setLogFileName-java.lang.String-boolean-}
```
public final void setLogFileName(String value, boolean showDebugLog)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала |
| showDebugLog | boolean | Указывает, следует ли показывать журнал отладки |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```


Получает или задает пароль. Ограничения пароля определяются реализацией сервера, к которому подключается клиент.

Значение: строка, представляющая пароль.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPort(int value) {#setPort-int-}
```
public void setPort(int value)
```


Получает или задает порт.

Значение: номер порта.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setProxy(Proxy value) {#setProxy-com.aspose.email.Proxy-}
```
public void setProxy(Proxy value)
```


Получает или задает прокси для клиента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Proxy](../../com.aspose.email/proxy) |  |

### setSecurityOptions(int value) {#setSecurityOptions-int-}
```
public void setSecurityOptions(int value)
```


Режим безопасности для почтового клиента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setShowCredentialsInLog(boolean value) {#setShowCredentialsInLog-boolean-}
```
public static void setShowCredentialsInLog(boolean value)
```


Задаёт значение, указывающее, должны ли учётные данные отображаться в журнале. По умолчанию — False.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | True, если учётные данные должны отображаться в журнале. |

### setSocketsLayerVersion2(boolean value) {#setSocketsLayerVersion2-boolean-}
```
public static void setSocketsLayerVersion2(boolean value)
```


Задаёт значение, указывающее, используется ли версия 2 протокола Sockets Layer. По умолчанию используется версия 2 Sockets Layer.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Ложно, если следует использовать Sockets Layer версии 1. |

### setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value) {#setSocketsLayerVersion2DisableSSLCertificateValidation-boolean-}
```
public static void setSocketsLayerVersion2DisableSSLCertificateValidation(boolean value)
```


Отключить проверку SSL‑сертификата для версии 2 протокола Sockets Layer

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value) {#setSocketsLayerVersion2SSLSocketFactory-javax.net.ssl.SSLSocketFactory-}
```
public static void setSocketsLayerVersion2SSLSocketFactory(SSLSocketFactory value)
```


Установить SSL Socket Factory для версии 2 протокола Sockets Layer

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | javax.net.ssl.SSLSocketFactory |  |

### setSupportedEncryption(int value) {#setSupportedEncryption-int-}
```
public void setSupportedEncryption(int value)
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .NET Framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ ФРЕЙМВОРКА, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [EncryptionProtocols](../../com.aspose.email/encryptionprotocols) для получения более подробной информации. Используйте метод \#setSupportedEncryptionUnsafe(int).setSupportedEncryptionUnsafe(int), если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls | Tls11 | Tls12 | Tls13 (если ваша текущая версия .NET Framework поддерживает эти версии TLS).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSupportedEncryptionUnsafe(int value) {#setSupportedEncryptionUnsafe-int-}
```
public final void setSupportedEncryptionUnsafe(int value)
```


Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. Этот метод небезопасен и устанавливает протоколы шифрования без каких-либо проверок совместимости. Используйте свойство SupportedEncryption (\#getSupportedEncryption.getSupportedEncryption/\#setSupportedEncryption(int).setSupportedEncryption(int)) для безопасного задания только тех протоколов, которые точно поддерживаются фреймворком. Обратите внимание, что если ваш текущий фреймворк не поддерживает этот уровень безопасности, при попытке установить соединение с сервером будет выброшено исключение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


Получает или задает тайм‑аут для почтовых операций

Значение: тайм‑аут в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public final void setTokenProvider(ITokenProvider value)
```


Получает или задает TokenProvider, позволяющий получать токен доступа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

### setUseAuthentication(boolean value) {#setUseAuthentication-boolean-}
```
public void setUseAuthentication(boolean value)
```


Указывает, используется ли аутентификация.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseDefaultCredentials(boolean value) {#setUseDefaultCredentials-boolean-}
```
public void setUseDefaultCredentials(boolean value)
```


Получает или задает логическое значение, контролирующее, отправляются ли DefaultCredentials с запросами. Эта опция используется ТОЛЬКО с NTLM‑аутентификацией!

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseMultiConnection(int value) {#setUseMultiConnection-int-}
```
public void setUseMultiConnection(int value)
```


Получает или задает значение, указывающее, должен ли клиент использовать несколько соединений для сильно нагруженных операций. Обратите внимание, использование этого режима не обязательно приводит к повышению производительности.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUsePipelining(PipeliningStatus value) {#setUsePipelining-com.aspose.email.PipeliningStatus-}
```
public void setUsePipelining(PipeliningStatus value)
```


Получает или задает объект, указывающий, включен ли режим конвейеризации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |  |

### setUsername(String value) {#setUsername-java.lang.String-}
```
public void setUsername(String value)
```


Получает или задает имя пользователя.

Значение: строка имени пользователя.

**Parameters:**
| Параметр | Тип | Описание |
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


Восстанавливает сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они снимаются с пометки.

### undeleteMessages(IConnection connection) {#undeleteMessages-com.aspose.email.IConnection-}
```
public final void undeleteMessages(IConnection connection)
```


Восстанавливает сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они снимаются с пометки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

### usePasswordQuotes(boolean value) {#usePasswordQuotes-boolean-}
```
public static void usePasswordQuotes(boolean value)
```


Устанавливает значение, указывающее, следует ли использовать кавычки в синтаксисе пароля при входе с особыми символами. По умолчанию — True.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | Ложно, если кавычки не должны использоваться в синтаксисе пароля при входе. |

### validateCredentials() {#validateCredentials--}
```
public boolean validateCredentials()
```


Выполняет проверку учётных данных

**Returns:**
boolean - True, если аутентификация прошла успешно, иначе false.
### validateCredentials(IConnection connection) {#validateCredentials-com.aspose.email.IConnection-}
```
public final boolean validateCredentials(IConnection connection)
```


Выполняет проверку учётных данных

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | [IConnection](../../com.aspose.email/iconnection) | Подключение к серверу |

**Returns:**
boolean - True, если аутентификация прошла успешно, иначе false.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

