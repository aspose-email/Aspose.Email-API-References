---
title: "Класс MapiAttachment"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiAttachment. Представляет вложение элемента Outlook"
type: docs
weight: 16790
url: /ru/net/aspose.email.mapi/mapiattachment/
---
## MapiAttachment class

Представляет вложение элемента Outlook.

```csharp
public class MapiAttachment : MapiPropertyContainer
```

## Свойства

| Имя | Описание |
| --- | --- |
| [BinaryData](../../aspose.email.mapi/mapiattachment/binarydata/) { get; set; } | Получает или задает содержимое файлового вложения. |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Content](../../aspose.email.mapi/mapiattachment/content/) { get; } | Получает содержимое вложения. |
| [ContentLength](../../aspose.email.mapi/mapiattachment/contentlength/) { get; } | Получает длину содержимого вложения в байтах. |
| [DisplayName](../../aspose.email.mapi/mapiattachment/displayname/) { get; set; } | Получает или задает имя вложения, отображаемое пользователю. |
| [Extension](../../aspose.email.mapi/mapiattachment/extension/) { get; } | Получает расширение имени файла вложения, например `.docx`. |
| [FileName](../../aspose.email.mapi/mapiattachment/filename/) { get; } | Получает короткое (8.3) имя файла вложения без пути. Используйте [`LongFileName`](./longfilename/) для полного имени. |
| virtual [IsInline](../../aspose.email.mapi/mapiattachment/isinline/) { get; } | Получает значение, указывающее, отображается ли вложение внутри тела сообщения (например, встроенное изображение), а не как обычное вложение. |
| [IsReference](../../aspose.email.mapi/mapiattachment/isreference/) { get; } | Получает значение, указывающее, хранится ли вложение как ссылка, а не встраивается в письмо. |
| virtual [ItemId](../../aspose.email.mapi/mapiattachment/itemid/) { get; } | Получает идентификатор вложения на почтовом сервере для вложений, полученных с сервера; в остальных случаях `null`. |
| [LongFileName](../../aspose.email.mapi/mapiattachment/longfilename/) { get; } | Получает полное имя файла вложения без пути. |
| [MimeTag](../../aspose.email.mapi/mapiattachment/mimetag/) { get; } | Получает MIME-тип содержимого вложения, например `image/png`. |
| [NamedProperties](../../aspose.email.mapi/mapiattachment/namedproperties/) { get; } | Получает именованные свойства вложения. |
| [ObjectData](../../aspose.email.mapi/mapiattachment/objectdata/) { get; } | Получает встроенный объект вложения, например вложенное сообщение Outlook или OLE‑документ. |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapiattachment/propertystream/) { get; } | Получает поток свойств вложения. |
| [SubStorages](../../aspose.email.mapi/mapiattachment/substorages/) { get; } | Получает подхранилища вложения. |

## Методы

| Имя | Описание |
| --- | --- |
| static [LoadFromTnef](../../aspose.email.mapi/mapiattachment/loadfromtnef/#loadfromtnef)(Stream) | Загружает вложение из потока в формате TNEF. |
| static [LoadFromTnef](../../aspose.email.mapi/mapiattachment/loadfromtnef/#loadfromtnef_1)(string) | Загружает вложение из файла в формате TNEF. |
| override [GetProperty](../../aspose.email.mapi/mapiattachment/getproperty/)(PropertyDescriptor) | Получает свойство MAPI вложения по его дескриптору. |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | Получает значение свойства как Boolean. |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | Получает значение свойства как массив байтов. |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | Получает значение свойства как дату и время. |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | Получает значение свойства как 32‑битное целое число. |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | Получает значение свойства как 64‑битное целое число. |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | Получает значение свойства как 16‑битное целое число. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | Получает значение свойства как строку. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| [OpenRead](../../aspose.email.mapi/mapiattachment/openread/)() | Открывает содержимое вложения для чтения. |
| [RemoveProperty](../../aspose.email.mapi/mapiattachment/removeproperty/)(long) | Удаляет свойство из вложения, включая его сопоставление именованных свойств. |
| [Save](../../aspose.email.mapi/mapiattachment/save/#save)(Stream) | Сохраняет содержимое вложения в поток. Встроенное сообщение сохраняется в формате MSG. |
| [Save](../../aspose.email.mapi/mapiattachment/save/#save_1)(string) | Сохраняет содержимое вложения в файл. Встроенное сообщение сохраняется в формате MSG. |
| [SaveAsync](../../aspose.email.mapi/mapiattachment/saveasync/#saveasync)(Stream, CancellationToken) | Асинхронно сохраняет содержимое вложения. |
| [SaveAsync](../../aspose.email.mapi/mapiattachment/saveasync/#saveasync_1)(string, CancellationToken) | Асинхронно сохраняет содержимое вложения. |
| [SaveToTnef](../../aspose.email.mapi/mapiattachment/savetotnef/#savetotnef)(Stream) | Сохраняет вложение в поток в формате TNEF. |
| [SaveToTnef](../../aspose.email.mapi/mapiattachment/savetotnef/#savetotnef_1)(string) | Сохраняет вложение в файл в формате TNEF. |
| [SaveToTnefAsync](../../aspose.email.mapi/mapiattachment/savetotnefasync/#savetotnefasync)(Stream, CancellationToken) | Асинхронно сохраняет вложение в содержимое TNEF. |
| [SaveToTnefAsync](../../aspose.email.mapi/mapiattachment/savetotnefasync/#savetotnefasync_1)(string, CancellationToken) | Асинхронно сохраняет вложение в содержимое TNEF. |
| override [SetProperty](../../aspose.email.mapi/mapiattachment/setproperty/#setproperty)(MapiProperty) | Добавляет свойство к вложению или заменяет свойство с тем же тегом. |
| override [SetProperty](../../aspose.email.mapi/mapiattachment/setproperty/#setproperty_1)(PropertyDescriptor, object) | Устанавливает значение свойства MAPI вложения. |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | Получает значение свойства как массив байтов. |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | Получает значение свойства как дату и время, если свойство существует. |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | Получает значение свойства как 32‑битное целое число, если свойство существует. |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | Получает значение свойства как 64‑битное целое число, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | Получает значение свойства как строку. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | Получает значение свойства как строку, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей. |

## Замечания

Вложение представляет собой либо файл, содержимое которого находится в [`BinaryData`](./binarydata/), либо встроенный объект, например вложенное сообщение Outlook, которое находится в [`ObjectData`](./objectdata/). Как и само сообщение, вложение представляет набор свойств MAPI: используйте унаследованные методы свойств для данных, у которых нет отдельного члена.

Добавляйте вложения через [`MapiAttachmentCollection`](../mapiattachmentcollection/), возвращаемый [`Attachments`](../mapimessageitembase/attachments/).

## Примеры

В этом примере сохраняются вложения сообщения: встроенное сообщение загружается как [`MapiMessage`](../mapimessage/), а любое другое вложение сохраняется в файл.

[C#]

```csharp
var msg = MapiMessage.Load("source.msg");

foreach (MapiAttachment attachment in msg.Attachments)
{
    if (attachment.IsInline)
    {
        // изображение или объект, отображаемый в теле сообщения
        Console.WriteLine($"Inline: {attachment.DisplayName}");
    }
    else if (attachment.ObjectData != null && attachment.ObjectData.IsOutlookMessage)
    {
        // вложенное сообщение Outlook
        MapiMessage embedded = attachment.ObjectData.ToMapiMessage();
        Console.WriteLine($"Embedded message: {embedded.Subject}");
    }
    else
    {
        attachment.Save(Path.Combine("output", attachment.LongFileName));
    }
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("source.msg")

For Each attachment As MapiAttachment In msg.Attachments
    If attachment.IsInline Then
        ' an image or object shown in the message body
        Console.WriteLine($"Inline: {attachment.DisplayName}")
    ElseIf attachment.ObjectData IsNot Nothing AndAlso attachment.ObjectData.IsOutlookMessage Then
        ' an attached Outlook message
        Dim embedded As MapiMessage = attachment.ObjectData.ToMapiMessage()
        Console.WriteLine($"Embedded message: {embedded.Subject}")
    Else
        attachment.Save(Path.Combine("output", attachment.LongFileName))
    End If
Next
```

### См. также

* class [MapiPropertyContainer](../mapipropertycontainer/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


