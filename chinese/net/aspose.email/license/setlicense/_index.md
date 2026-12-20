---
title: "License.SetLicense"
second_title: "Aspose.Email 的 .NET API 参考"
description: "License 方法。为组件授权"
type: docs
weight: 20
url: /zh/net/aspose.email/license/setlicense/
---
## SetLicense(string) {#setlicense_2}

为组件授权。

```csharp
public void SetLicense(string licenseName)
```

## 备注

尝试在以下位置查找许可证：

1. 明确路径。

2. 组件程序集的文件夹。

3. 客户端调用程序集的文件夹。

4. 入口程序集的文件夹。

5. 客户端调用程序集中的嵌入资源。

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. 明确路径。

2. 客户端调用程序集中的嵌入资源。

2. 组件 jar 文件的文件夹。

## 示例

在本示例中，将尝试在包含组件的文件夹、调用程序集所在的文件夹、入口程序集所在的文件夹以及调用程序集的嵌入资源中查找名为 MyLicense.lic 的许可证文件。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

组件 jar 文件：

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

可以是完整或短文件名，或嵌入资源的名称。使用空字符串切换到评估模式。

### 另请参见

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)

---

## SetLicense(Stream) {#setlicense_1}

为组件授权。

```csharp
public void SetLicense(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含许可证的流。 |

## 备注

使用此方法从流中加载许可证。

## 示例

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

### 另请参见

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)

---

## SetLicense(FileInfo) {#setlicense}

为组件授权。

```csharp
public void SetLicense(FileInfo licenseFile)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| licenseFile | FileInfo | licenseFileInfo 的文件。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *licenseFile* 为 null。 |
| FileNotFoundException | 未找到文件。 |
| UnauthorizedAccessException | 文件为只读或是目录。 |
| DirectoryNotFoundException | 指定的路径无效，例如位于未映射的驱动器上。 |
| IOException | 文件已打开。 |

### 另请参见

* class [License](../)
* namespace [Aspose.Email](../../license/)
* assembly [Aspose.Email](../../../)


