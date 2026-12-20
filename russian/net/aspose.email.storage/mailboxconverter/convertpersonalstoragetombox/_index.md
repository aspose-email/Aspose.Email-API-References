---
title: "MailboxConverter.ConvertPersonalStorageToMbox"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailboxConverter. Преобразует PersonalStorage в формат mbox, используя указанный путь."
type: docs
weight: 10
url: /ru/net/aspose.email.storage/mailboxconverter/convertpersonalstoragetombox/
---
## ConvertPersonalStorageToMbox(PersonalStorage, string, MessageAcceptanceCallback) {#convertpersonalstoragetombox_1}

Преобразует [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) в формат mbox, используя указанный путь.

```csharp
public static void ConvertPersonalStorageToMbox(PersonalStorage personalStorage, 
    string storagePath, MessageAcceptanceCallback acceptanceCallback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| personalStorage | PersonalStorage | Личное хранилище. |
| storagePath | String | Путь для сохранения структуры *personalStorage*. |
| acceptanceCallback | MessageAcceptanceCallback | Коллбек принятия может быть null. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *personalStorage* равно null. |
| ArgumentNullException | Если *storagePath* равно null. |

## Замечания

Полученная папка будет содержать точную копию *personalStorage*, например дерево каталогов будет воссоздано на диске.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MessageAcceptanceCallback](../../../aspose.email/messageacceptancecallback/)
* class [MailboxConverter](../)
* namespace [Aspose.Email.Storage](../../mailboxconverter/)
* assembly [Aspose.Email](../../../)

---

## ConvertPersonalStorageToMbox(PersonalStorage, MboxStorageWriter, MessageAcceptanceCallback) {#convertpersonalstoragetombox}

Преобразует [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) в формат mbox, используя указанный [`MboxStorageWriter`](../../../aspose.email.storage.mbox/mboxstoragewriter/).

```csharp
public static void ConvertPersonalStorageToMbox(PersonalStorage personalStorage, 
    MboxStorageWriter mboxStorageWriter, MessageAcceptanceCallback acceptanceCallback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| personalStorage | PersonalStorage | Личное хранилище. |
| mboxStorageWriter | MboxStorageWriter | Записыватель mbox-хранилища. |
| acceptanceCallback | MessageAcceptanceCallback | Коллбек принятия может быть null. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *personalStorage* равно null. |
| ArgumentNullException | Если *mboxStorageWriter* равно null. |

## Замечания

Полученное mbox-хранилище будет содержать только одну обычную папку входящих с всеми сообщениями; если необходимо сохранить оригинальную структуру хранилища, используйте вместо этого XXX_method.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxStorageWriter](../../../aspose.email.storage.mbox/mboxstoragewriter/)
* delegate [MessageAcceptanceCallback](../../../aspose.email/messageacceptancecallback/)
* class [MailboxConverter](../)
* namespace [Aspose.Email.Storage](../../mailboxconverter/)
* assembly [Aspose.Email](../../../)


