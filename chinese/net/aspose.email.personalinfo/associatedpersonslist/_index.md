---
title: "类 AssociatedPersonsList"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.AssociatedPersonsList 类。用于联系人的 AssociatedPerson 对象集合。"
type: docs
weight: 18310
url: /zh/net/aspose.email.personalinfo/associatedpersonslist/
---
## AssociatedPersonsList class

用于联系人的 [`AssociatedPerson`](../associatedperson/) 对象集合。

```csharp
public class AssociatedPersonsList : IList<AssociatedPerson>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AssociatedPersonsList](associatedpersonslist/)() | 初始化 `AssociatedPersonsList` 类的一个新的空实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Assistant](../../aspose.email.personalinfo/associatedpersonslist/assistant/) { get; set; } | 获取或设置联系人的助理姓名。 |
| [Brother](../../aspose.email.personalinfo/associatedpersonslist/brother/) { get; set; } | 获取或设置联系人的兄弟姓名。 |
| [Child](../../aspose.email.personalinfo/associatedpersonslist/child/) { get; set; } | 获取或设置联系人的子女姓名。 |
| [Count](../../aspose.email.personalinfo/associatedpersonslist/count/) { get; } | 获取 ICollection 中包含的元素数量。 |
| [DomesticPartner](../../aspose.email.personalinfo/associatedpersonslist/domesticpartner/) { get; set; } | 获取或设置联系人的同居伴侣姓名。 |
| [Father](../../aspose.email.personalinfo/associatedpersonslist/father/) { get; set; } | 获取或设置联系人的父亲姓名。 |
| [Friend](../../aspose.email.personalinfo/associatedpersonslist/friend/) { get; set; } | 获取或设置联系人的朋友姓名。 |
| [IsReadOnly](../../aspose.email.personalinfo/associatedpersonslist/isreadonly/) { get; } | 获取一个值，指示列表是否为只读。 |
| [IsSynchronized](../../aspose.email.personalinfo/associatedpersonslist/issynchronized/) { get; } | 获取一个值，指示对 ICollection 的访问是否已同步（线程安全）。 |
| [Item](../../aspose.email.personalinfo/associatedpersonslist/item/) { get; set; } | 获取或设置指定索引处的元素。 |
| [Manager](../../aspose.email.personalinfo/associatedpersonslist/manager/) { get; set; } | 获取或设置联系人的经理姓名。 |
| [Mother](../../aspose.email.personalinfo/associatedpersonslist/mother/) { get; set; } | 获取或设置联系人的母亲姓名。 |
| [Parent](../../aspose.email.personalinfo/associatedpersonslist/parent/) { get; set; } | 获取或设置联系人的父母姓名。 |
| [Partner](../../aspose.email.personalinfo/associatedpersonslist/partner/) { get; set; } | 获取或设置联系人的业务合作伙伴姓名。 |
| [ReferredBy](../../aspose.email.personalinfo/associatedpersonslist/referredby/) { get; set; } | 获取或设置推荐联系人的人姓名。 |
| [Relative](../../aspose.email.personalinfo/associatedpersonslist/relative/) { get; set; } | 获取或设置联系人的亲属姓名。 |
| [Sister](../../aspose.email.personalinfo/associatedpersonslist/sister/) { get; set; } | 获取或设置联系人的姐妹姓名。 |
| [Spouse](../../aspose.email.personalinfo/associatedpersonslist/spouse/) { get; set; } | 获取或设置联系人配偶的姓名。 |
| [SyncRoot](../../aspose.email.personalinfo/associatedpersonslist/syncroot/) { get; } | 获取可用于同步访问 ICollection 的对象。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.personalinfo/associatedpersonslist/add/)(AssociatedPerson) | 在列表末尾添加一个关联人。 |
| [Clear](../../aspose.email.personalinfo/associatedpersonslist/clear/)() | 从列表中移除所有项。 |
| [Contains](../../aspose.email.personalinfo/associatedpersonslist/contains/)(AssociatedPerson) | 确定列表是否包含特定值。 |
| [CopyTo](../../aspose.email.personalinfo/associatedpersonslist/copyto/)(AssociatedPerson[], int) | 将元素复制到数组中，从特定的数组索引开始。 |
| [GetEnumerator](../../aspose.email.personalinfo/associatedpersonslist/getenumerator/)() | 返回遍历集合的枚举器。 |
| [IndexOf](../../aspose.email.personalinfo/associatedpersonslist/indexof/)(AssociatedPerson) | 确定列表中特定项的索引。 |
| [Insert](../../aspose.email.personalinfo/associatedpersonslist/insert/)(int, AssociatedPerson) | 在指定索引处向列表插入一项。 |
| [Remove](../../aspose.email.personalinfo/associatedpersonslist/remove/)(AssociatedPerson) | 从列表中移除首次出现的特定关联人。 |
| [RemoveAt](../../aspose.email.personalinfo/associatedpersonslist/removeat/)(int) | 移除指定索引处的列表项。 |

## 备注

此类提供了一个强类型的联系人相关人员列表，并为常见关系（配偶、子女、父母、兄弟姐妹、朋友、亲属、经理、助理、推荐人、合作伙伴和同居伴侣）提供便利属性。每种关系可以有一个首选人员，使用[`Prefered`](../associatedperson/prefered/) 标记为 `true`，即便利属性返回的人员。

使用[`AssociatedPersons`](../contact/associatedpersons/)来访问联系人的关联人。

## 示例

[C#]

```csharp
var contact = new Contact();

// 通过便利属性设置常见关系
contact.AssociatedPersons.Spouse = "Jane Doe";
contact.AssociatedPersons.Manager = "Richard Roe";

// 添加一个其关系未被任何预定义类别覆盖的人
contact.AssociatedPersons.Add(new AssociatedPerson
{
    Name = "Mary Major",
    Category = new AssociatedPersonCategory("Mentor"),
    Prefered = true
});
```

### 另请参见

* class [AssociatedPerson](../associatedperson/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


