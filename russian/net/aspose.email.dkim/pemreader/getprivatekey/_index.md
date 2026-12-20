---
title: "PemReader.GetPrivateKey"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PemReader. Считывает закрытый RSA‑ключ из PEM‑закодированного потока"
type: docs
weight: 10
url: /ru/net/aspose.email.dkim/pemreader/getprivatekey/
---
## GetPrivateKey(Stream) {#getprivatekey}

Читает закрытый RSA‑ключ из PEM‑закодированного потока.

```csharp
public static RSACryptoServiceProvider GetPrivateKey(Stream pem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pem | Stream | Поток с PEM‑закодированным закрытым ключом в формате PKCS#1 или PKCS#8. |

### Возвращаемое значение

Провайдер RSA, инициализированный закрытым ключом.

### Исключения

| исключение | условие |
| --- | --- |
| FormatException | Поток не содержит поддерживаемый PEM‑закрытый ключ. |

### См. также

* class [PemReader](../)
* namespace [Aspose.Email.DKIM](../../pemreader/)
* assembly [Aspose.Email](../../../)

---

## GetPrivateKey(string) {#getprivatekey_1}

Читает закрытый RSA‑ключ из PEM‑файла.

```csharp
public static RSACryptoServiceProvider GetPrivateKey(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к файлу PEM с закрытым ключом. |

### Возвращаемое значение

Провайдер RSA, инициализированный закрытым ключом.

### Исключения

| исключение | условие |
| --- | --- |
| FormatException | Файл не содержит поддерживаемый PEM‑закрытый ключ. |

### См. также

* class [PemReader](../)
* namespace [Aspose.Email.DKIM](../../pemreader/)
* assembly [Aspose.Email](../../../)


