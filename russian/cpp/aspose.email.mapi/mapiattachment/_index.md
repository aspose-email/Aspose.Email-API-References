---
title: "Класс Aspose::Email::Mapi::MapiAttachment"
linktitle: "MapiAttachment"
articleTitle: "MapiAttachment"
second_title: "Aspose.Email for C++"
description: "Представляет вложение сообщения."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapiattachment/
---

## MapiAttachment class

**Inherits:** Aspose::Email::Mapi::MapiPropertyContainer

Представляет вложение сообщения.

Этот класс инкапсулирует вложение, предоставляя методы для доступа к его свойствам и их изменения.

В этом примере кода загружается сообщение из файла и выполняется перебор каждого вложения. Если вложение встроено (inline), выводится его отображаемое имя. Если нет, проверяется, является ли вложение встроенным сообщением. Если да, вложение сохраняется в поток памяти. Если нет, оно сохраняется по указанному пути.

```csharp
// Загрузите сообщение MAPI из указанного файла
var msg = MapiMessage.Load("source.msg");
 
// Переберите каждое вложение в сообщении MAPI
foreach (var mapiAttachment in msg.Attachments)
{
 // Проверьте, является ли вложение inline
 if (mapiAttachment.IsInline)
    {
 // Если inline, выведите его отображаемое имя
        Console.WriteLine($"Inline: {mapiAttachment.DisplayName}");
    }
 else
    {
 // Если не inline
 // Проверьте, содержит ли вложение встроенное сообщение
 if (mapiAttachment.ObjectData != null && mapiAttachment.ObjectData.IsOutlookMessage)
        {
 // Если это встроенное сообщение
 // Сохраните вложение в поток памяти
 using (MemoryStream ms = new MemoryStream())
            {
                mapiAttachment.Save(ms);
                ms.Position = 0;
 // Загрузите встроенное сообщение из потока памяти
                var embeddedMessage = MapiMessage.Load(ms);
            }
        }
 else
        {
 // Если это не встроенное сообщение
 // Сохраните вложение по указанному пути
            mapiAttachment.Save(Path.Combine(path, mapiAttachment.LongFileName));
        }
    }
}
```

```vb
' Load the MAPI message from the specified file
Dim msg = MapiMessage.Load("source.msg")
 
' Iterate over each attachment in the MAPI message
For Each mapiAttachment In msg.Attachments
 ' Check if the attachment is inline
    If mapiAttachment.IsInline Then
        ' If inline, print its display name
        Console.WriteLine($"Inline: {mapiAttachment.DisplayName}")
    Else
 ' If not inline
        ' Check if the attachment contains an embedded message
        If mapiAttachment.ObjectData IsNot Nothing AndAlso mapiAttachment.ObjectData.IsOutlookMessage Then
 ' If it's an embedded message
 ' Save the attachment to a memory stream
            Using ms As New MemoryStream()
                mapiAttachment.Save(ms)
                ms.Position = 0
                ' Load the embedded message from the memory stream
                Dim embeddedMessage = MapiMessage.Load(ms)
 End Using
        Else
 ' If it's not an embedded message
 ' Save the attachment to the specified path
            mapiAttachment.Save(Path.Combine(path, mapiAttachment.LongFileName))
        End If
    End If
Next
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiAttachment (8 overloads)](./mapiattachment/) | Инициализирует новый экземпляр класса MapiAttachment. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](./clone/) |  |
| [CreateMapiNode](./createmapinode/) | Создаёт узел mapi. |
| [get_BinaryData](./get_binarydata/) | Получает двоичные данные вложения. |
| [get_Content](./get_content/) | Получает содержимое. |
| [get_ContentId](./get_contentid/) |  |
| [get_DisplayName](./get_displayname/) | Получает отображаемое имя OLE-объекта во вложении. |
| [get_Extension](./get_extension/) | Получает расширение имени файла, указывающее тип документа вложения. |
| [get_FileName](./get_filename/) | Получает базовое имя файла вложения и его расширение, без пути. |
| [get_Hidden](./get_hidden/) |  |
| [get_IsInline](./get_isinline/) | Получает значение, указывающее, является ли вложение inline или обычным. Если inline, возвращает true, иначе false. |
| [get_IsReference](./get_isreference/) | Получает значение, указывающее, хранится ли вложение как ссылка, а не встроено в электронное письмо. |
| [get_ItemId](./get_itemid/) | Идентификатор элемента, используется с сервером |
| [get_LongFileName](./get_longfilename/) | Получает полное имя файла вложения и его расширение, без пути. |
| [get_MimeTag](./get_mimetag/) | Получает информацию о форматировании вложения Multipurpose Internet Mail Extensions (MIME). |
| [get_NamedProperties](./get_namedproperties/) | Получает именованные свойства сообщения. |
| [get_ObjectData](./get_objectdata/) | Получает объект вложения, обычно доступный через интерфейс OLE IStorage. |
| [get_PropertyStream](./get_propertystream/) | Получает поток свойства. |
| [get_SubStorages](./get_substorages/) | Получает подхранилища. |
| [GetProperty](./getproperty/) | Получает свойство MAPI по дескриптору свойства. |
| [GetSize](./getsize/) | Получает размер вложения. Содержит сумму, в байтах, размеров всех свойств во вложении. Сумма, содержащаяся в свойстве PR_ATTACH_SIZE, включает размер свойства PR_ATTACH_DATA_BIN или PR_ATTACH_DATA_OBJ. |
| [LoadFromTnef (2 overloads)](./loadfromtnef/) | Загружает MapiAttachment из потока с содержимым tnef. |
| [RemoveProperty](./removeproperty/) | Обеспечивает корректное удаление свойства из всех коллекций. |
| [Save (2 overloads)](./save/) | Сохраняет содержимое вложения. |
| [SaveInternal](./saveinternal/) | Сохраняет содержимое вложения. |
| [SaveToTnef (2 overloads)](./savetotnef/) | Сохраняет вложение в содержимое tnef. |
| [SaveToTnefInternal](./savetotnefinternal/) |  |
| [set_BinaryData](./set_binarydata/) | Устанавливает двоичные данные вложения. |
| [set_DisplayName](./set_displayname/) | Получает отображаемое имя OLE-объекта во вложении. |
| [set_ItemId](./set_itemid/) | Идентификатор элемента, используется с сервером |
| [SetNamedPropertyMapping](./setnamedpropertymapping/) | Устанавливает сопоставление именованных свойств. |
| [SetOwner](./setowner/) | Устанавливает владельца. |
| [SetProperty (2 overloads)](./setproperty/) | Устанавливает свойство. |
| [ToMapiMessage](./tomapimessage/) |  |
| [ToMemoryStream](./tomemorystream/) |  |
| [TryGetNamedProperty](./trygetnamedproperty/) | Если MapiNamedPropertyMappingStorage доступен, инициализирует и возвращает MapiNamedProperty , иначе null. |
| [Aspose::Email::Clients::Graph::GraphClientV1](./asposeemailclientsgraphgraphclientv1/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::CreateAttachmentCommand](./asposeemailclientsgraphv1commandscreateattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::CreateTaskAttachmentCommand](./asposeemailclientsgraphv1commandscreatetaskattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::GetAttachmentCommand](./asposeemailclientsgraphv1commandsgetattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::GetTaskAttachmentCommand](./asposeemailclientsgraphv1commandsgettaskattachmentcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::ListAttachmentsCommand](./asposeemailclientsgraphv1commandslistattachmentscommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::ListTaskAttachmentsCommand](./asposeemailclientsgraphv1commandslisttaskattachmentscommand/) |  |
| [namedPropertyMappingStorage](./namedpropertymappingstorage/) | Хранилище сопоставления именованных свойств. |

