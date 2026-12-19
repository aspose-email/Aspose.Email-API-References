---
title: "Aspose::Email::Clients::Graph::IGraphClient::UpdateOverride метод"
linktitle: "UpdateOverride"
articleTitle: "UpdateOverride"
second_title: "Aspose.Email for C++"
description: "Измените поле classifyAs переопределения, как указано."
type: docs
weight: 690
url: /ru/cpp/aspose.email.clients.graph/igraphclient/updateoverride/
---

## UpdateOverride {#updateoverride}

Изменить поле classifyAs переопределения согласно указанию. Этот метод нельзя использовать для изменения других полей экземпляра ClassificationOverride. Если переопределение существует для отправителя и отправитель меняет своё отображаемое имя, можно использовать CreateOrUpdateOverride, чтобы принудительно обновить поле name в существующем переопределении. Если переопределение существует для отправителя и отправитель меняет свой SMTP‑адрес, единственный способ «обновить» переопределение для этого отправителя — удалить существующее переопределение и создать новое с новым SMTP‑адресом. Разрешения: для вызова этого API требуется одно из следующих разрешений. Подробнее, включая выбор разрешений, см. Разрешения. Делегированные (учётная запись работы или учебы) Mail.ReadWrite Делегированные (личная учётная запись Microsoft) Mail.ReadWrite Приложение Mail.ReadWrite

**Returns:** virtual System::SharedPtr < ClassificationOverride > Aspose::Email::Clients::Graph::

```cpp
UpdateOverride(System::SharedPtr < ClassificationOverride > classificationOverride)
```

| Параметр | Описание |
| --- | --- |
| classificationOverride | Переопределение классификации для обновления |

