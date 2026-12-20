---
title: "IGraphClient.UpdateOverride"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClient. Изменяет поле classifyAs у переопределения согласно указанному. Вы не можете использовать этот метод для изменения каких-либо других полей в экземпляре ClassificationOverride. Если переопределение существует для отправителя и отправитель меняет своё отображаемое имя, вы можете использовать CreateOrUpdateOverride, чтобы принудительно обновить поле name в существующем переопределении. Если переопределение существует для отправителя и отправитель меняет свой SMTP‑адрес, удаление существующего переопределения и создание нового с новым SMTP‑адресом — единственный способ обновить переопределение для этого отправителя. Разрешения. Для вызова этого API требуется одно из следующих разрешений. Чтобы узнать больше, включая то, как выбрать разрешения, см. раздел Permissions. Делегированные (рабочая или учебная учетная запись) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite"
type: docs
weight: 620
url: /ru/net/aspose.email.clients.graph/igraphclient/updateoverride/
---
## IGraphClient.UpdateOverride method

Изменить поле classifyAs переопределения согласно указаниям. Этот метод нельзя использовать для изменения каких‑либо других полей экземпляра ClassificationOverride. Если переопределение существует для отправителя и отправитель изменяет своё отображаемое имя, можно использовать CreateOrUpdateOverride, чтобы принудительно обновить поле name в существующем переопределении. Если переопределение существует для отправителя и отправитель изменяет свой SMTP‑адрес, единственный способ «обновить» переопределение для этого отправителя — удалить существующее переопределение и создать новое с новым SMTP‑адресом. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учетная запись работы или учебы) Mail.ReadWrite Делегированные (личная учетная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite

```csharp
public ClassificationOverride UpdateOverride(ClassificationOverride classificationOverride)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| classificationOverride | ClassificationOverride | Переопределение классификации для обновления |

### См. также

* class [ClassificationOverride](../../classificationoverride/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


