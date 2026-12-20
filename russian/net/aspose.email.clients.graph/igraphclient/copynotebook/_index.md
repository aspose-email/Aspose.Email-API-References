---
title: "IGraphClient.CopyNotebook"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IGraphClient. Копирует блокнот в папку Notebooks в целевой библиотеке Documents. Папка создаётся, если её нет. Для операций копирования используется асинхронный шаблон вызова: сначала вызывается действие Copy, затем опрашивается конечная точка операции для получения результата. Разрешения. Для вызова этого API требуется одно из следующих разрешений. Delegatedwork или школьный аккаунт Notes.Create Notes.ReadWrite Notes.ReadWrite.All Delegatedpersonal Microsoft account Notes.Create Notes.ReadWrite Application Notes.ReadWrite.All"
type: docs
weight: 120
url: /ru/net/aspose.email.clients.graph/igraphclient/copynotebook/
---
## IGraphClient.CopyNotebook method

Копирует блокнот в папку Notebooks в целевой библиотеке Documents. Папка создаётся, если её не существует. Для операций копирования используется асинхронный шаблон вызова: сначала вызывается действие Copy, затем опрашивается конечная точка операции для получения результата. Разрешения: для вызова этого API требуется одно из следующих разрешений. Делегированные (учётная запись работы или учебы) Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All Делегированные (личная учётная запись Microsoft) Notes.Create, Notes.ReadWrite Приложение Notes.ReadWrite.All

```csharp
public string CopyNotebook(string itemId, string groupId, string renameAs)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId | String | Идентификатор элемента для копирования |
| groupId | String | Идентификатор группы, в которую копировать. Использовать только при копировании в группу Office 365. |
| renameAs | String | Имя копии. По умолчанию используется имя существующего элемента. |

### Возвращаемое значение

Если успешно, этот метод возвращает строку Operation-Location. Вы можете использовать это значение для получения статуса операции.

### См. также

* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


