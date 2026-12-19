---
title: "Aspose::Email::Clients::Google::IGmailClient::DeleteMessage метод"
linktitle: "DeleteMessage"
articleTitle: "DeleteMessage"
second_title: "Aspose.Email for C++"
description: "Немедленно и безвозвратно удаляет указанное сообщение."
type: docs
weight: 150
url: /ru/cpp/aspose.email.clients.google/igmailclient/deletemessage/
---

## DeleteMessage (1 of 2) {#deletemessage_1}

Немедленно и безвозвратно удаляет указанное сообщение. Эта операция не может быть отменена. Лучше переопределить метод DeleteMessage с параметром moveToTrash.

**Returns:** virtual void Aspose::Email::Clients::Google::

```cpp
DeleteMessage(System::String id)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор сообщения для удаления. |

---

## DeleteMessage (2 of 2) {#deletemessage_2}

Перемещает указанное сообщение в корзину, если moveToTrash истинно, или безвозвратно удаляет, если ложно.

**Returns:** virtual void Aspose::Email::Clients::Google::

```cpp
DeleteMessage(System::String id, bool moveToTrash)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор сообщения для перемещения в корзину или удаления. |
| moveToTrash | Перемещает указанное сообщение в корзину, если истинно, или безвозвратно удаляет, если ложно. |

