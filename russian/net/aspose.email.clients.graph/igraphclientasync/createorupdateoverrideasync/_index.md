---
title: "IGraphClientAsync.CreateOrUpdateOverrideAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClientAsync. Асинхронно создает или обновляет переопределение классификации для отправителя"
type: docs
weight: 110
url: /ru/net/aspose.email.clients.graph/igraphclientasync/createorupdateoverrideasync/
---
## CreateOrUpdateOverrideAsync(MailAddress, ClassificationType, CancellationToken) {#createorupdateoverrideasync_1}

Асинхронно создает или обновляет переопределение классификации для отправителя.

```csharp
public Task<ClassificationOverride> CreateOrUpdateOverrideAsync(MailAddress sender, 
    ClassificationType classifyAs, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | MailAddress | Адрес отправителя [`MailAddress`](../../../aspose.email/mailaddress/). |
| classifyAs | ClassificationType | Тип классификации. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданное или обновленное [`ClassificationOverride`](../../classificationoverride/).

### См. также

* class [ClassificationOverride](../../classificationoverride/)
* class [MailAddress](../../../aspose.email/mailaddress/)
* enum [ClassificationType](../../classificationtype/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateOrUpdateOverrideAsync(ClassificationOverride, CancellationToken) {#createorupdateoverrideasync}

Асинхронно создает или обновляет переопределение классификации.

```csharp
public Task<ClassificationOverride> CreateOrUpdateOverrideAsync(
    ClassificationOverride classificationOverride, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| classificationOverride | ClassificationOverride | [`ClassificationOverride`](../../classificationoverride/) для создания или обновления. |
| cancellationToken | CancellationToken | Токен отмены, наблюдаемый во время ожидания завершения задачи. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию. Результат задачи содержит созданное или обновленное [`ClassificationOverride`](../../classificationoverride/).

### См. также

* class [ClassificationOverride](../../classificationoverride/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


