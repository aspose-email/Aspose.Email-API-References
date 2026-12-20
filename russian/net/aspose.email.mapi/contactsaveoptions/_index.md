---
title: "Класс ContactSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.ContactSaveOptions. Базовый класс для параметров, управляющих способом сохранения контакта. Производные классы выбирают формат VCardSaveOptions для vCard, WebDavContactSaveOptions для WebDAV и MapiContactSaveOptions для MSG."
type: docs
weight: 16690
url: /ru/net/aspose.email.mapi/contactsaveoptions/
---
## ContactSaveOptions class

Базовый класс для параметров, управляющих способом сохранения контакта. Производные классы выбирают формат: [`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/) для vCard, [`WebDavContactSaveOptions`](../webdavcontactsaveoptions/) для WebDAV и [`MapiContactSaveOptions`](../mapicontactsaveoptions/) для MSG.

```csharp
public abstract class ContactSaveOptions
```

## Свойства

| Имя | Описание |
| --- | --- |
| [ProductId](../../aspose.email.mapi/contactsaveoptions/productid/) { get; set; } | Получает или задает идентификатор продукта, создавшего vCard, записываемый в его свойство `PRODID`. |
| [SaveFormat](../../aspose.email.mapi/contactsaveoptions/saveformat/) { get; } | Получает формат, в который сохраняет этот объект параметров. |
| [Version](../../aspose.email.mapi/contactsaveoptions/version/) { get; set; } | Получает или задает версию vCard для записи. Используется только при сохранении контакта в vCard. |

## Замечания

Передайте экземпляр в [`Save`](../mapicontact/save/). [`Version`](./version/) применяется только к выводу vCard; остальные форматы игнорируют его.

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


