---
title: "MailStorageConverter.MboxToPst"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailStorageConverter. Преобразует хранилище Mbox в PST"
type: docs
weight: 20
url: /ru/net/aspose.email.storage/mailstorageconverter/mboxtopst/
---
## MboxToPst(string, string) {#mboxtopst_7}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxFileName | String | Имя файла Mbox. |
| pstFileName | String | Имя файла PST. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Если *mboxFileName* равно null или пустой. |
| ArgumentException | Если *pstFileName* равно null или пустой. |

## Замечания

Кроме того, может быть выброшен тот же набор исключений, что и при создании FileStream в режиме открытие/чтение, создание/запись.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, string, MailHandler) {#mboxtopst_9}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName, 
    MailHandler mailHandler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxFileName | String | Имя файла Mbox. |
| pstFileName | String | Имя файла PST. |
| mailHandler | MailHandler | Делегат [`MailHandler`](../../mailstorageconverter.mailhandler/) вызывается для каждого сообщения, считанного из Mbox. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Если *mboxFileName* равно null или пустой. |
| ArgumentException | Если *pstFileName* равно null или пустой. |

## Замечания

Кроме того, может быть выброшен тот же набор исключений, что и при создании FileStream в режиме открытие/чтение, создание/запись.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, string) {#mboxtopst_3}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, string pstFileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxrdDataStream | Stream | Поток, представляющий данные в формате Mbox. |
| pstFileName | String | Имя файла PST. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *mboxrdDataStream* равно null. |
| ArgumentException | Если *pstFileName* равно null или пустой. |

## Замечания

Кроме того, может быть выброшен тот же набор исключений, что и при создании FileStream в режиме открытие/чтение, создание/запись.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, string, MailHandler) {#mboxtopst_4}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, string pstFileName, 
    MailHandler mailHandler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxrdDataStream | Stream | Поток, представляющий данные в формате Mbox. |
| pstFileName | String | Имя файла PST. |
| mailHandler | MailHandler | Делегат [`MailHandler`](../../mailstorageconverter.mailhandler/) вызывается для каждого сообщения, считанного из Mbox. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *mboxrdDataStream* равно null. |
| ArgumentException | Если *pstFileName* равно null или пустой. |

## Замечания

Кроме того, может быть выброшен тот же набор исключений, что и при создании FileStream в режиме открытие/чтение, создание/запись.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, Stream) {#mboxtopst_5}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, Stream pstDataStream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxFileName | String | Имя файла Mbox. |
| pstDataStream | Stream | Поток, представляющий данные в формате Pst. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Если *mboxFileName* равно null или пустой. |
| ArgumentNullException | Если *pstDataStream* равно null. |

## Замечания

Кроме того, может быть выброшен тот же набор исключений, что и при создании FileStream в режиме открытие/чтение, создание/запись.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, Stream, MailHandler) {#mboxtopst_6}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, Stream pstDataStream, 
    MailHandler mailHandler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxFileName | String | Имя файла Mbox. |
| pstDataStream | Stream | Поток, представляющий данные в формате Pst. |
| mailHandler | MailHandler | Делегат [`MailHandler`](../../mailstorageconverter.mailhandler/) вызывается для каждого сообщения, считанного из Mbox. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Если *mboxFileName* равно null или пустой. |
| ArgumentNullException | Если *pstDataStream* равно null. |

## Замечания

Кроме того, может быть выброшен тот же набор исключений, что и при создании FileStream в режиме открытие/чтение, создание/запись.

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream) {#mboxtopst}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxrdDataStream | Stream | Поток, представляющий данные в формате Mbox. |
| pstDataStream | Stream | Поток, представляющий данные в формате Pst. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *mboxrdDataStream* равно null. |
| ArgumentNullException | Если *pstDataStream* равно null. |

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream, MailHandler) {#mboxtopst_2}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream, 
    MailHandler mailHandler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxrdDataStream | Stream | Поток, представляющий данные в формате Mbox. |
| pstDataStream | Stream | Поток, представляющий данные в формате Pst. |
| mailHandler | MailHandler | Делегат [`MailHandler`](../../mailstorageconverter.mailhandler/) вызывается для каждого сообщения, считанного из Mbox. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *mboxrdDataStream* равно null. |
| ArgumentNullException | Если *pstDataStream* равно null. |

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(MboxStorageReader, PersonalStorage, string, MailHandler) {#mboxtopst_11}

Преобразует хранилище Mbox в PST.

```csharp
public static void MboxToPst(MboxStorageReader mboxStorageReader, PersonalStorage pst, 
    string pstFolderName, MailHandler mailHandler)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | Объект [`MboxStorageReader`](../../../aspose.email.storage.mbox/mboxstoragereader/), представляющий читатель почтового хранилища на основе mbox. |
| pst | PersonalStorage | Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий хранилище pst. |
| pstFolderName | String | Имя папки в корне pst, в которую будут добавлены сообщения Mbox. Если эта папка не существует, она будет создана. Если папка существует и не пуста, новые сообщения будут добавлены к существующим. |
| mailHandler | MailHandler | Делегат [`MailHandler`](../../mailstorageconverter.mailhandler/) вызывается для каждого сообщения, считанного из Mbox. |

### Возвращаемое значение

Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий преобразованное хранилище.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *mboxStorageReader* равно null. |
| ArgumentNullException | Если *pst* равно null. |

### См. также

* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, string, MboxToPstConversionOptions) {#mboxtopst_8}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName, 
    MboxToPstConversionOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxFileName | String | Имя файла Mbox. |
| pstFileName | String | Имя файла PST. |
| options | MboxToPstConversionOptions | Объект [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/) – дополнительные параметры при конвертации из Mbox в PST. |

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream, MboxToPstConversionOptions) {#mboxtopst_1}

Преобразует хранилище Mbox в PST.

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream, 
    MboxToPstConversionOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxrdDataStream | Stream | Поток, представляющий данные в формате Mbox. |
| pstDataStream | Stream | Поток, представляющий данные в формате Pst. |
| options | MboxToPstConversionOptions | Объект [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/) – дополнительные параметры при конвертации из Mbox в PST. |

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(MboxStorageReader, PersonalStorage, string, MboxToPstConversionOptions) {#mboxtopst_10}

Преобразует хранилище Mbox в PST.

```csharp
public static void MboxToPst(MboxStorageReader mboxStorageReader, PersonalStorage pst, 
    string pstFolderName, MboxToPstConversionOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | Объект [`MboxStorageReader`](../../../aspose.email.storage.mbox/mboxstoragereader/), представляющий читатель почтового хранилища на основе mbox. |
| pst | PersonalStorage | Объект [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/), представляющий хранилище pst. |
| pstFolderName | String | Имя папки в корне pst, в которую будут добавлены сообщения Mbox. Если эта папка не существует, она будет создана. Если папка существует и не пуста, новые сообщения будут добавлены к существующим. |
| options | MboxToPstConversionOptions | Объект [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/) – дополнительные параметры при конвертации из Mbox в PST. |

### См. также

* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)


