---
title: "Aspose::Email::License 类"
linktitle: "许可证"
articleTitle: "许可证"
second_title: "Aspose.Email for C++"
description: "提供对组件授权的方法。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/license/
---

## License class

提供对组件授权的方法。

在此示例中，将尝试在包含该文件的文件夹中查找名为 MyLicense.lic 的许可证文件

<ms> 组件，在包含调用程序集的文件夹中，在入口程序集的文件夹中，然后在调用程序集的嵌入资源中。

```cpp
[C#]
@verbatim 
License license = new License();
license.SetLicense("MyLicense.lic");
 
 
[Visual Basic]
 
Dim license As license = New license
License.SetLicense("MyLicense.lic")
@endverbatim
```

</ms>

<java> 组件 jar 文件：

```cpp
License license = new License();
license.setLicense("MyLicense.lic");
```

</java>

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [License](./license/) | 初始化此类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_IsLicensed](./get_islicensed/) |  |
| [SetLicense (3 overloads)](./setlicense/) | 为组件授权。 |

