---
title: "类 AssociatedPerson"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.AssociatedPerson 类。表示与联系人关联的人员，例如配偶、伴侣或助理。"
type: docs
weight: 18290
url: /zh/net/aspose.email.personalinfo/associatedperson/
---
## AssociatedPerson class

表示与联系人关联的人员，例如配偶、伴侣或助理。

```csharp
public class AssociatedPerson : IComparable<AssociatedPerson>, IEquatable<AssociatedPerson>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AssociatedPerson](associatedperson/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Category](../../aspose.email.personalinfo/associatedperson/category/) { get; set; } | 获取或设置此条目的类别。 |
| [Name](../../aspose.email.personalinfo/associatedperson/name/) { get; set; } | 获取或设置关联人员的名称。 |
| [Prefered](../../aspose.email.personalinfo/associatedperson/prefered/) { get; set; } | 获取或设置一个值，以定义此条目是否为其类别中的首选项。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/associatedperson/compareto/)(AssociatedPerson) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。 |
| [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals)(AssociatedPerson) | 确定指定的 Object 是否等于当前的 Object。 |
| override [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals_2)(object) | 确定指定的 Object 是否等于当前的 Object。 |
| [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals_1)(AssociatedPerson, AssociatedPerson) | 确定指定的对象实例是否被视为相等。 |
| override [GetHashCode](../../aspose.email.personalinfo/associatedperson/gethashcode/#gethashcode)() | GetHashCode 为此对象返回哈希函数。 |
| virtual [GetHashCode](../../aspose.email.personalinfo/associatedperson/gethashcode/#gethashcode_1)(AssociatedPerson) | GetHashCode 为指定的对象返回哈希函数。 |
| override [ToString](../../aspose.email.personalinfo/associatedperson/tostring/)() | 返回表示当前对象的字符串。 |
| [operator ==](../../aspose.email.personalinfo/associatedperson/op_equality/) | 确定指定的对象是否相等。 |
| [operator !=](../../aspose.email.personalinfo/associatedperson/op_inequality/) | 确定指定的对象是否不相等。 |

## 备注

此类存储与联系人关联的人员信息。使用 [`Category`](./category/) 指定关系类型（例如 配偶、伴侣、助理），使用 [`Name`](./name/) 保存人员姓名。

使用 [`AssociatedPersons`](../contact/associatedpersons/) 访问联系人的关联人员集合。

## 示例

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// 添加配偶
var spouse = new AssociatedPerson();
spouse.Name = "Jane Doe";
spouse.Category = AssociatedPersonCategory.Spouse;
contact.AssociatedPersons.Add(spouse);

// 添加助理
var assistant = new AssociatedPerson();
assistant.Name = "Bob Smith";
assistant.Category = AssociatedPersonCategory.Assistant;
contact.AssociatedPersons.Add(assistant);
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


