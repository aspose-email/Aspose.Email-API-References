---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::MoveMessage method"
linktitle: "MoveMessage"
articleTitle: "MoveMessage"
second_title: "Aspose.Email for C++"
description: "Перемещает сообщение."
type: docs
weight: 360
url: /ru/cpp/aspose.email.clients.exchange.dav/exchangeclient/movemessage/
---

## MoveMessage (1 of 4) {#movemessage_1}

Перемещает сообщение.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::SharedPtr < ExchangeMessageInfo > msgInfo, System::String destinationFolderUri)
```

| Параметр | Описание |
| --- | --- |
| msgInfo | Представляет информацию о электронном письме, полученную из хранилища Exchange. |
| destinationFolderUri | URI целевой папки. |

---

## MoveMessage (2 of 4) {#movemessage_2}

Перемещает сообщение.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::SharedPtr < ExchangeMessageInfo > msgInfo, System::String destinationFolderUri, bool overwrite)
```

| Параметр | Описание |
| --- | --- |
| msgInfo | Представляет информацию о электронном письме, полученную из хранилища Exchange. |
| destinationFolderUri | URI целевой папки. |
| overwrite | Указывает, должен ли сервер перезаписать существующее сообщение при обработке операции MOVE. |

---

## MoveMessage (3 of 4) {#movemessage_3}

Перемещает сообщение.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::String destinationFolderUri, bool overwrite, System::String messageUri)
```

| Параметр | Описание |
| --- | --- |
| destinationFolderUri | URI целевой папки. |
| overwrite | Указывает, должен ли сервер перезаписать существующее сообщение при обработке операции MOVE. |
| messageUri | Представляет URI электронного письма. |

---

## MoveMessage (4 of 4) {#movemessage_4}

Перемещает сообщение.

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
MoveMessage(System::String destinationFolderUri, System::String messageUri)
```

| Параметр | Описание |
| --- | --- |
| destinationFolderUri | URI целевой папки. |
| messageUri | Представляет URI электронного письма. |

