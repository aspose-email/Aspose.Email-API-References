---
title: "IGraphClient.CreateOrUpdateOverride"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClient. Создаёт переопределение для отправителя, идентифицированного SMTP‑адресом. Последующие сообщения от этого SMTP‑адреса будут постоянно классифицироваться согласно указанному в переопределении. Примечание: если переопределение с тем же SMTP‑адресом уже существует, поля classifyAs и name этого переопределения обновляются предоставленными значениями. Максимальное количество переопределений, поддерживаемых для почтового ящика, составляет 1000 уникальных SMTP‑адресов отправителей. Разрешения Делегированный рабочий или учебный аккаунт Mail.ReadWrite Делегированный личный аккаунт Microsoft Mail.ReadWrite Приложение Mail.ReadWrite"
type: docs
weight: 200
url: /ru/net/aspose.email.clients.graph/igraphclient/createorupdateoverride/
---
## CreateOrUpdateOverride(MailAddress, ClassificationType) {#createorupdateoverride_1}

Создайте переопределение для отправителя, идентифицированного SMTP‑адресом. Будущие сообщения с этого SMTP‑адреса будут постоянно классифицироваться согласно указанному переопределению. Примечание: - Если переопределение с тем же SMTP‑адресом уже существует, поля classifyAs и name этого переопределения обновляются предоставленными значениями. - Максимальное количество переопределений, поддерживаемых для почтового ящика, составляет 1000, основываясь на уникальных SMTP‑адресах отправителей. Разрешения: Делегированные (учетная запись работы или учебы) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite

```csharp
public ClassificationOverride CreateOrUpdateOverride(MailAddress sender, 
    ClassificationType classifyAs)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sender | MailAddress | Информация об адресе электронной почты отправителя, для которого создаётся переопределение. |
| classifyAs | ClassificationType | Значение, которое указывает, как входящие сообщения от конкретного отправителя всегда должны классифицироваться. |

### См. также

* class [ClassificationOverride](../../classificationoverride/)
* class [MailAddress](../../../aspose.email/mailaddress/)
* enum [ClassificationType](../../classificationtype/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## CreateOrUpdateOverride(ClassificationOverride) {#createorupdateoverride}

Создайте переопределение для отправителя, идентифицированного SMTP‑адресом. Будущие сообщения с этого SMTP‑адреса будут постоянно классифицироваться согласно указанному переопределению. Примечание: - Если переопределение с тем же SMTP‑адресом уже существует, поля classifyAs и name этого переопределения обновляются предоставленными значениями. - Максимальное количество переопределений, поддерживаемых для почтового ящика, составляет 1000, основываясь на уникальных SMTP‑адресах отправителей. Разрешения: Делегированные (учетная запись работы или учебы) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite

```csharp
public ClassificationOverride CreateOrUpdateOverride(ClassificationOverride classificationOverride)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| classificationOverride | ClassificationOverride |  |

### См. также

* class [ClassificationOverride](../../classificationoverride/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


