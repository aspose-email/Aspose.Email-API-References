---
title: "Класс MapiAttachmentCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiAttachmentCollection. Вложения элемента Outlook"
type: docs
weight: 16800
url: /ru/net/aspose.email.mapi/mapiattachmentcollection/
---
## MapiAttachmentCollection class

Вложения элемента Outlook.

```csharp
public class MapiAttachmentCollection : List<MapiAttachment>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiAttachmentCollection](mapiattachmentcollection/#constructor)() | Инициализирует новый экземпляр класса `MapiAttachmentCollection`. |
| [MapiAttachmentCollection](mapiattachmentcollection/#constructor_1)(MapiMessageItemBase) | Инициализирует новый экземпляр класса `MapiAttachmentCollection`, принадлежащий указанному элементу. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_5)(MapiAttachment) | Добавляет существующее вложение в конец коллекции. |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_2)(string, byte[]) | Добавляет файловое вложение с содержимым в памяти. |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add)(string, MapiMessage) | Прикрепляет сообщение как вложенное сообщение. |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_1)(string, ReferenceAttachmentOptions) | Добавляет ссылочное вложение в коллекцию, используя указанное имя и параметры конфигурации. |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_3)(string, Stream) | Добавляет новое вложение, содержимое которого читается из потока. |
| [Add](../../aspose.email.mapi/mapiattachmentcollection/add/#add_4)(string, Stream, bool) | Добавляет новое вложение, содержимое которого читается из потока. |
| [AddFile](../../aspose.email.mapi/mapiattachmentcollection/addfile/#addfile)(string) | Добавляет новое вложение, считывая его содержимое из файла. Имя файла используется как отображаемое имя вложения. |
| [AddFile](../../aspose.email.mapi/mapiattachmentcollection/addfile/#addfile_1)(string, string) | Добавляет новое вложение, считывая его содержимое из файла. |
| [Insert](../../aspose.email.mapi/mapiattachmentcollection/insert/#insert)(int, MapiAttachment) | Вставляет вложение в указанную позицию. |
| [Insert](../../aspose.email.mapi/mapiattachmentcollection/insert/#insert_2)(int, string, MapiMessage) | Вставляет сообщение как вложенное вложение в указанную позицию. |
| [Remove](../../aspose.email.mapi/mapiattachmentcollection/remove/#remove)(MapiAttachment) | Удаляет первое вхождение вложения из коллекции. |
| [RemoveAt](../../aspose.email.mapi/mapiattachmentcollection/removeat/#removeat)(int) | Удаляет вложение в указанной позиции. |
| [Replace](../../aspose.email.mapi/mapiattachmentcollection/replace/)(int, string, MapiMessage) | Заменяет вложение в указанной позиции на вложенное сообщение. |

## Замечания

Возвращается методом [`Attachments`](../mapimessageitembase/attachments/). Помимо операций со списком, он добавляет файлы из памяти, из потока или с диска, вложенные сообщения и ссылочные (облачные) вложения.

## Примеры

В этом примере прикрепляются файл с диска, файл из памяти и другое сообщение.

[C#]

```csharp
using (var msg = new MapiMessage("from@domain.com", "to@domain.com", "Report", "See the attachments."))
{
    // файл читается при сохранении сообщения
    msg.Attachments.AddFile("report.pdf");

    msg.Attachments.Add("notes.txt", Encoding.UTF8.GetBytes("Notes for the report"));

    var original = MapiMessage.Load("original.msg");
    msg.Attachments.Add("Original message", original);

    msg.Save("report.msg");
}
```

[Visual Basic]

```csharp
Using msg = New MapiMessage("from@domain.com", "to@domain.com", "Report", "See the attachments.")
    ' the file is read when the message is saved
    msg.Attachments.AddFile("report.pdf")

    msg.Attachments.Add("notes.txt", Encoding.UTF8.GetBytes("Notes for the report"))

    Dim original = MapiMessage.Load("original.msg")
    msg.Attachments.Add("Original message", original)

    msg.Save("report.msg")
End Using
```

### См. также

* class [MapiAttachment](../mapiattachment/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


