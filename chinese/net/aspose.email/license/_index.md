---
title: "类 License"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.License 类。提供为组件授权的方法。"
type: docs
weight: 16500
url: /zh/net/aspose.email/license/
---
## License class

提供对组件进行授权的方法。

```csharp
public class License
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [License](license/)() | 初始化此类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense)(FileInfo) | 为组件授权。 |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense_1)(Stream) | 为组件授权。 |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense_2)(string) | 为组件授权。 |

## 示例

在本示例中，将尝试在包含组件的文件夹、调用程序集所在的文件夹、入口程序集所在的文件夹以及调用程序集的嵌入资源中查找名为 MyLicense.lic 的许可证文件。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

组件 jar 文件：

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


