---
title: "Aspose::Email::Mapi::MapiMessage::FromMailMessage метод"
linktitle: "FromMailMessage"
articleTitle: "FromMailMessage"
second_title: "Aspose.Email for C++"
description: "Создаёт экземпляр MapiMessage из MailMessage."
type: docs
weight: 100
url: /ru/cpp/aspose.email.mapi/mapimessage/frommailmessage/
---

## FromMailMessage (1 of 4) {#frommailmessage_1}

Создаёт экземпляр MapiMessage из MailMessage.

**Returns:** Returns a MapiMessage instance which is loaded from the MailMessage .

```cpp
FromMailMessage(System::SharedPtr < MailMessage > message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | MailMessage. |

---

## FromMailMessage (2 of 4) {#frommailmessage_2}

Создаёт экземпляр MapiMessage из MailMessage.

**Returns:** MapiMessage that represents Outlook message.

```cpp
FromMailMessage(System::SharedPtr < MailMessage > message, System::SharedPtr < MapiConversionOptions > options)
```

| Параметр | Описание |
| --- | --- |
| сообщение | MailMessage. |
| options | MapiFromMailMessageOptions MapiConversionOptions |

---

## FromMailMessage (3 of 4) {#frommailmessage_3}

Создает экземпляр MapiMessage из потока данных формата EML.

**Returns:** Returns a MapiMessage instance which is loaded from the EML format data stream.

```cpp
FromMailMessage(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток данных, представляющий файл EML. |

---

## FromMailMessage (4 of 4) {#frommailmessage_4}

Создаёт экземпляр MapiMessage из MailMessage.

**Returns:** Returns a MapiMessage instance which is loaded from the MailMessage .

```cpp
FromMailMessage(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла MailMessage. |

