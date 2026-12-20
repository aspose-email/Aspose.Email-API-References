---
title: "MailMessage.ValidateMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Проверяет .eml‑сообщение на соответствие спецификации MIME"
type: docs
weight: 600
url: /ru/net/aspose.email/mailmessage/validatemessage/
---
## ValidateMessage(string) {#validatemessage_1}

Проверить .eml‑сообщение на соответствие спецификации MIME.

```csharp
public static EmlValidationErrorCollection ValidateMessage(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла (eml). |

### Возвращаемое значение

Коллекция [`EmlValidationErrorCollection`](../../emlvalidationerrorcollection/) содержащая найденные сообщения об ошибках проверки.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *fileName* равно `null` или `empty`. |
| FileNotFoundException | Указанный *fileName* не существует. |

### См. также

* class [EmlValidationErrorCollection](../../emlvalidationerrorcollection/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## ValidateMessage(Stream) {#validatemessage}

Проверить .eml‑сообщение на соответствие спецификации MIME.

```csharp
public static EmlValidationErrorCollection ValidateMessage(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, содержащий сообщение в формате eml. |

### Возвращаемое значение

Коллекция [`EmlValidationErrorCollection`](../../emlvalidationerrorcollection/) содержащая найденные сообщения об ошибках проверки.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |

### См. также

* class [EmlValidationErrorCollection](../../emlvalidationerrorcollection/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


