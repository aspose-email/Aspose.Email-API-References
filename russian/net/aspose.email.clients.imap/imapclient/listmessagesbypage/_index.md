---
title: "ImapClient.ListMessagesByPage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Получает список сообщений"
type: docs
weight: 900
url: /ru/net/aspose.email.clients.imap/imapclient/listmessagesbypage/
---
## ListMessagesByPage(int, PageSettings) {#listmessagesbypage_2}

Получает список сообщений

```csharp
public ImapPageInfo ListMessagesByPage(int itemsPerPage, PageSettings settings)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | Int32 | Количество элементов на странице. |
| настройки | PageSettings | Настройки. |

### Возвращаемое значение

IAsyncResult, представляющий статус асинхронной операции.

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(int, int, PageSettings) {#listmessagesbypage_3}

Получает список сообщений

```csharp
public ImapPageInfo ListMessagesByPage(int itemsPerPage, int pageOffset, PageSettings settings)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | Int32 | Количество элементов на странице. |
| pageOffset | Int32 | Смещение следующей страницы в представлении |
| настройки | PageSettings | Настройки. |

### Возвращаемое значение

IAsyncResult, представляющий статус асинхронной операции.

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(PageInfo, PageSettings) {#listmessagesbypage}

Получает список сообщений

```csharp
public ImapPageInfo ListMessagesByPage(PageInfo pageInfo, PageSettings settings)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pageInfo | PageInfo | Следующая страница для получения. |
| настройки | PageSettings | Настройки. |

### Возвращаемое значение

IAsyncResult, представляющий статус асинхронной операции.

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPage(MailQuery, PageInfo, PageSettings) {#listmessagesbypage_1}

Получает список сообщений

```csharp
public ImapPageInfo ListMessagesByPage(MailQuery query, PageInfo pageInfo, PageSettings settings)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) которая представляет запрос поиска. |
| pageInfo | PageInfo | Следующая страница для получения. |
| настройки | PageSettings | Настройки. |

### Возвращаемое значение

IAsyncResult, представляющий статус асинхронной операции.

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


