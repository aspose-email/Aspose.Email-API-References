---
title: "PemReader.GetPrivateKey"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PemReader 方法。从 PEM 编码的流中读取 RSA 私钥"
type: docs
weight: 10
url: /zh/net/aspose.email.dkim/pemreader/getprivatekey/
---
## GetPrivateKey(Stream) {#getprivatekey}

从 PEM 编码的流中读取 RSA 私钥。

```csharp
public static RSACryptoServiceProvider GetPrivateKey(Stream pem)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pem | Stream | 包含 PEM 编码私钥的流，采用 PKCS#1 或 PKCS#8 格式。 |

### 返回值

使用该私钥初始化的 RSA 提供程序。

### 异常

| 异常 | 条件 |
| --- | --- |
| FormatException | 流中不包含受支持的 PEM 私钥。 |

### 另请参见

* class [PemReader](../)
* namespace [Aspose.Email.DKIM](../../pemreader/)
* assembly [Aspose.Email](../../../)

---

## GetPrivateKey(string) {#getprivatekey_1}

从 PEM 文件中读取 RSA 私钥。

```csharp
public static RSACryptoServiceProvider GetPrivateKey(string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| path | 字符串 | 包含私钥的 PEM 文件路径。 |

### 返回值

使用该私钥初始化的 RSA 提供程序。

### 异常

| 异常 | 条件 |
| --- | --- |
| FormatException | 文件中不包含受支持的 PEM 私钥。 |

### 另请参见

* class [PemReader](../)
* namespace [Aspose.Email.DKIM](../../pemreader/)
* assembly [Aspose.Email](../../../)


