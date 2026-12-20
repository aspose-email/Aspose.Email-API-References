---
title: "ImapClient.ListMessagesByPageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Получает список сообщений"
type: docs
weight: 910
url: /ru/net/aspose.email.clients.imap/imapclient/listmessagesbypageasync/
---
## ListMessagesByPageAsync(int, int, PageSettings) {#listmessagesbypageasync_2}

Получает список сообщений

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(int itemsPerPage, int pageOffset, 
    PageSettings settings)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | Int32 | Количество элементов на странице. |
| pageOffset | Int32 | Смещение следующей страницы в представлении |
| настройки | PageSettings | Настройки. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(MailQuery, PageInfo, PageSettings) {#listmessagesbypageasync}

Получает список сообщений

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(MailQuery query, PageInfo pageInfo, 
    PageSettings settings)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) которая представляет запрос поиска. |
| pageInfo | PageInfo | Следующая страница для получения. |
| настройки | PageSettings | Настройки. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(int, int, PageSettings, CancellationToken) {#listmessagesbypageasync_3}

Получает список сообщений

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(int itemsPerPage, int pageOffset, 
    PageSettings settings, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemsPerPage | Int32 | Количество элементов на странице. |
| pageOffset | Int32 | Смещение следующей страницы в представлении |
| настройки | PageSettings | Настройки. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessagesByPageAsync(MailQuery, PageInfo, PageSettings, CancellationToken) {#listmessagesbypageasync_1}

Получает список сообщений

```csharp
public Task<ImapPageInfo> ListMessagesByPageAsync(MailQuery query, PageInfo pageInfo, 
    PageSettings settings, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query | MailQuery | [`MailQuery`](../../../aspose.email.tools.search/mailquery/) которая представляет запрос поиска. |
| pageInfo | PageInfo | Следующая страница для получения. |
| настройки | PageSettings | Настройки. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Объект Task с делегатом для этой операции

### См. также

* class [ImapPageInfo](../../imappageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* class [PageSettings](../../pagesettings/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


