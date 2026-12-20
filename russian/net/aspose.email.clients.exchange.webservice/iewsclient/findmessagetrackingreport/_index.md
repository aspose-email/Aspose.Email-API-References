---
title: "IEWSClient.FindMessageTrackingReport"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Находит сообщения, соответствующие указанным критериям"
type: docs
weight: 850
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/findmessagetrackingreport/
---
## IEWSClient.FindMessageTrackingReport method

Находит сообщения, соответствующие указанным критериям.

```csharp
public MessageTrackingReportInfo[] FindMessageTrackingReport(
    FindMessageTrackingReportOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | FindMessageTrackingReportOptions | Параметры, определяющие критерий поиска |

### Возвращаемое значение

Массив [`MessageTrackingReportInfo`](../../messagetrackingreportinfo/), представляющий информацию о отчёте отслеживания сообщений

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | выбрасывает исключение, когда *options* равно `null` |

### См. также

* class [MessageTrackingReportInfo](../../messagetrackingreportinfo/)
* class [FindMessageTrackingReportOptions](../../findmessagetrackingreportoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


