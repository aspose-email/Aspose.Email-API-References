---
title: "MailMessage.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Сохраняет сообщение в файл в формате EML независимо от расширения файла."
type: docs
weight: 550
url: /ru/net/aspose.email/mailmessage/save/
---
## Save(string) {#save_2}

Сохраняет сообщение в файл в формате EML, независимо от расширения файла.

```csharp
public virtual void Save(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу для записи. |

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(string, SaveOptions) {#save_3}

Сохраняет сообщение в файл в формате, выбранном в параметрах.

```csharp
public virtual void Save(string fileName, SaveOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу для записи. |
| options | SaveOptions | Параметры; их класс выбирает формат, например [`MsgSaveOptions`](../../msgsaveoptions/) или [`MhtSaveOptions`](../../mhtsaveoptions/). |

## Примеры

В следующем примере показано, как сохранить сообщение электронной почты в формате HTML с встроенными изображениями.

[C#]

```csharp
var fileName = "EmailWithAttachEmbedded.eml";
var eml = MailMessage.Load(fileName);

var options = new HtmlSaveOptions()
{
    ResourceRenderingMode = ResourceRenderingMode.EmbedIntoHtml
};

eml.Save($"{fileName}.html", options);
```

[Visual Basic]

```csharp
Dim fileName = "EmailWithAttachEmbedded.eml"
Dim eml = MailMessage.Load(fileName)

Dim options = New HtmlSaveOptions() With {
    .ResourceRenderingMode = ResourceRenderingMode.EmbedIntoHtml
}

eml.Save($"{fileName}.html", options)
```

### См. также

* class [SaveOptions](../../saveoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, SaveOptions) {#save_1}

Сохраняет сообщение в поток в формате, выбранном в параметрах.

```csharp
public virtual void Save(Stream stream, SaveOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| options | SaveOptions | Параметры; их класс выбирает формат, например [`MsgSaveOptions`](../../msgsaveoptions/) или [`MhtSaveOptions`](../../mhtsaveoptions/). |

### См. также

* class [SaveOptions](../../saveoptions/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет сообщение в поток в формате EML.

```csharp
public virtual void Save(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


