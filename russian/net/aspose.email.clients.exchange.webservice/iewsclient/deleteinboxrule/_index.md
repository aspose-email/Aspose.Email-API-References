---
title: "IEWSClient.DeleteInboxRule"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Удаляет указанное правило входящей почты"
type: docs
weight: 630
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/deleteinboxrule/
---
## DeleteInboxRule(string) {#deleteinboxrule}

Удаляет указанное правило входящих

```csharp
public void DeleteInboxRule(string ruleId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ruleId | String | Идентификатор правила входящей почты для удаления |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | выбрасывает исключение, когда *ruleId* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteInboxRule(string, string) {#deleteinboxrule_1}

Удаляет указанное правило входящих

```csharp
public void DeleteInboxRule(string ruleId, string mailbox)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ruleId | String | Идентификатор правила входящей почты для удаления |
| почтовый ящик | String | Почтовый ящик, в котором находится правило. Примечание: если он установлен в `null` или `empty`, правило будет искаться в почтовом ящике по умолчанию |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | выбрасывает исключение, когда *ruleId* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


