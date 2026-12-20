---
title: "License.SetLicense"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод License. Лицензирует компонент"
type: docs
weight: 20
url: /ru/net/aspose.email/license/setlicense/
---
## SetLicense(string) {#setlicense_2}

Лицензирует компонент.

```csharp
public void SetLicense(string licenseName)
```

## Замечания

Пытается найти лицензию в следующих местах:

1. Явный путь.

2. Папка сборки компонента.

3. Папка вызывающей сборки клиента.

4. Папка входной сборки.

5. Встроенный ресурс в вызывающей сборке клиента.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Явный путь.

2. Встроенный ресурс в вызывающей сборке клиента.

2. Папка JAR‑файла компонента.

## Примеры

В этом примере будет предпринята попытка найти файл лицензии с именем MyLicense.lic в папке, содержащей компонент, в папке, содержащей вызывающую сборку, в папке входной сборки, а затем во встроенных ресурсах вызывающей сборки.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

файл jar компонента:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

Может быть полным или коротким именем файла или именем встроенного ресурса. Используйте пустую строку, чтобы переключиться в режим оценки.

### См. также

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)

---

## SetLicense(Stream) {#setlicense_1}

Лицензирует компонент.

```csharp
public void SetLicense(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, содержащий лицензию. |

## Замечания

Используйте этот метод для загрузки лицензии из потока.

## Примеры

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)

License license = new License();
license.setLicense(myStream);
```

### См. также

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)

---

## SetLicense(FileInfo) {#setlicense}

Лицензирует компонент.

```csharp
public void SetLicense(FileInfo licenseFile)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| licenseFile | FileInfo | Файл licenseFileInfo. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *licenseFile* равно null. |
| FileNotFoundException | Файл не найден. |
| UnauthorizedAccessException | Файл доступен только для чтения или является каталогом. |
| DirectoryNotFoundException | Указанный путь недействителен, например, находится на несвязанном диске. |
| IOException | Файл уже открыт. |

### См. также

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)


