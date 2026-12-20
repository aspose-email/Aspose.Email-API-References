---
title: "MailMessage.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Загружает сообщение из файла. MSG распознаётся автоматически, любой другой файл читается как EML."
type: docs
weight: 20
url: /ru/net/aspose.email/mailmessage/load/
---
## Load(string) {#load_2}

Загружает сообщение из файла. Формат MSG определяется автоматически; любой другой файл читается как EML.

```csharp
public static MailMessage Load(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |

### Возвращаемое значение

Загруженное сообщение.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null` или пусто. |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | Формат данных не поддерживается. |

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает сообщение из потока. Формат MSG определяется автоматически; любые другие данные читаются как EML.

```csharp
public static MailMessage Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

Загруженное сообщение.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | Формат данных не поддерживается. |

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Load(string, LoadOptions) {#load_3}

Загружает сообщение из файла в формате, выбранном в параметрах.

```csharp
public static MailMessage Load(string fileName, LoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |
| options | LoadOptions | Опции; их класс выбирает формат, например [`EmlLoadOptions`](../../emlloadoptions/) или [`MsgLoadOptions`](../../msgloadoptions/). |

### Возвращаемое значение

Загруженное сообщение.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null`. |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | Формат данных не поддерживается. |

## Примеры

Следующий пример показывает, как загрузить сообщение с параметрами загрузки.

[C#]

```csharp
// Загрузка файлов Eml, html, mhtml, msg и dat
MailMessage.Load("Message.eml", new EmlLoadOptions());
MailMessage.Load("description.html", new HtmlLoadOptions());
MailMessage.Load("Message.mhtml", new MhtmlLoadOptions());
MailMessage.Load("Message.msg", new MsgLoadOptions());

// загрузка с пользовательскими параметрами
var emlLoadOptions = new EmlLoadOptions
{
    PreferredTextEncoding = Encoding.UTF8,
    PreserveTnefAttachments = true
};

MailMessage.Load("description.html", emlLoadOptions);

var htmlLoadOptions = new HtmlLoadOptions
{
    PreferredTextEncoding = Encoding.UTF8,
    ShouldAddPlainTextView = true,
    PathToResources = htmlImagesFolder
};

MailMessage.Load("description.html", htmlLoadOptions);
```

[Visual Basic]

```csharp
' Load Eml, html, mhtml, msg and dat file
Dim mailMessage As MailMessage = MailMessage.Load("Message.eml", New EmlLoadOptions())
MailMessage.Load("description.html", New HtmlLoadOptions())
MailMessage.Load("Message.mhtml", New MhtmlLoadOptions())
MailMessage.Load("Message.msg", New MsgLoadOptions())

' loading with custom options
Dim emlLoadOptions As EmlLoadOptions = New EmlLoadOptions With {
  .PrefferedTextEncoding = Encoding.UTF8,
	.PreserveTnefAttachments = True
}

MailMessage.Load("description.html", emlLoadOptions)

Dim htmlLoadOptions As HtmlLoadOptions = New HtmlLoadOptions With {
	.PrefferedTextEncoding = Encoding.UTF8,
		.ShouldAddPlainTextView = True,
			.PathToResources = htmlImagesFolder
}
				
MailMessage.Load("description.html", emlLoadOptions)
```

### См. также

* class [LoadOptions](../../loadoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, LoadOptions) {#load_1}

Загружает сообщение из потока в формате, выбранном в параметрах.

```csharp
public static MailMessage Load(Stream stream, LoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | LoadOptions | Опции; их класс выбирает формат, например [`EmlLoadOptions`](../../emlloadoptions/) или [`MsgLoadOptions`](../../msgloadoptions/). |

### Возвращаемое значение

Загруженное сообщение.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| [FormatNotSupportedException](../../formatnotsupportedexception/) | Формат данных не поддерживается. |

### См. также

* class [LoadOptions](../../loadoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


