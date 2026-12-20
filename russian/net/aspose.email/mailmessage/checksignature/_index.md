---
title: "MailMessage.CheckSignature"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Проверяет подпись сообщения в файле EML"
type: docs
weight: 580
url: /ru/net/aspose.email/mailmessage/checksignature/
---
## CheckSignature(string) {#checksignature_1}

Проверяет подпись сообщения в файле EML.

```csharp
public static bool CheckSignature(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу EML. |

### Возвращаемое значение

`true` если подпись действительна; иначе `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *fileName* равно `null` или `empty`. |
| FileNotFoundException | Файл не существует. |
| NotSupportedException | Тип подписи не поддерживается. |
| InvalidOperationException | Сообщение не подписано, или тип подписи не указан. |

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(Stream) {#checksignature}

Проверяет подпись сообщения, считанного из потока в формате EML.

```csharp
public static bool CheckSignature(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

`true` если подпись действительна; иначе `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | Тип подписи не поддерживается. |
| InvalidOperationException | Сообщение не подписано, или тип подписи не указан. |

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature()

Проверяет подпись сообщения.

```csharp
public virtual X509Certificate2[] CheckSignature()
```

### Возвращаемое значение

Сертификаты подписантов.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Сообщение не подписано, либо подпись недействительна. |

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


