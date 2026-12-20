---
title: "类 HeaderCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mime.HeaderCollection 类。定义了标头字段的集合"
type: docs
weight: 18160
url: /zh/net/aspose.email.mime/headercollection/
---
## HeaderCollection class

定义标头字段的集合

```csharp
public class HeaderCollection : ICollection<string>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [HeaderCollection](headercollection/#constructor)() | 初始化 `HeaderCollection` 类的新实例。 |
| [HeaderCollection](headercollection/#constructor_1)(HeaderCollection) | 初始化 `HeaderCollection` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [AllKeys](../../aspose.email.mime/headercollection/allkeys/) { get; } | 获取包含集合中所有标头键的字符串数组 |
| virtual [Count](../../aspose.email.mime/headercollection/count/) { get; } | 获取标头的计数 |
| [IsReadOnly](../../aspose.email.mime/headercollection/isreadonly/) { get; } | 集合是否只读 |
| [Item](../../aspose.email.mime/headercollection/item/) { get; } | 通过索引从集合中获取值。 |
| [Item](../../aspose.email.mime/headercollection/item/) { get; set; } | 通过名称从集合中获取值。 |
| virtual [Keys](../../aspose.email.mime/headercollection/keys/) { get; } | 获取包含集合中所有标头键的 ReadOnlyCollection |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.mime/headercollection/add/#add)(HeaderCollection) | 向集合中添加标头。 |
| [Add](../../aspose.email.mime/headercollection/add/#add_1)(string) | 添加没有值的标头 |
| [Add](../../aspose.email.mime/headercollection/add/#add_2)(string, string) | 添加标头。 |
| virtual [Add_](../../aspose.email.mime/headercollection/add_/)(string, string) | 添加标头。 |
| virtual [Clear](../../aspose.email.mime/headercollection/clear/)() | 清除所有标头。 |
| [Contains](../../aspose.email.mime/headercollection/contains/)(string) | 获取一个值，指示指定的标头是否包含在集合中 |
| [CopyTo](../../aspose.email.mime/headercollection/copyto/)(string[], int) | 将当前集合的所有元素复制到指定的字符串数组中，从指定的目标索引开始。 |
| virtual [Get](../../aspose.email.mime/headercollection/get/#get)(int) | 获取指定索引处的值。 |
| [Get](../../aspose.email.mime/headercollection/get/#get_1)(string) | 通过给定的标头名称获取标头值。 |
| [GetDecodedValue](../../aspose.email.mime/headercollection/getdecodedvalue/)(string) | 获取标头值。 |
| [GetEnumerator](../../aspose.email.mime/headercollection/getenumerator/)() | 返回遍历集合的枚举器。 |
| virtual [GetKey](../../aspose.email.mime/headercollection/getkey/)(int) | 获取集合中指定索引处的键。 |
| [GetValues](../../aspose.email.mime/headercollection/getvalues/)(string) | 获取标头值。 |
| [HasKeys](../../aspose.email.mime/headercollection/haskeys/)() | 获取一个值，指示集合是否包含键。 |
| [Insert](../../aspose.email.mime/headercollection/insert/)(string, string) | 在集合中插入标头。如果集合中包含同名标头，则此标头将在其他同名标头之前插入。 |
| [Remove](../../aspose.email.mime/headercollection/remove/)(string) | 通过给定的标头名称从集合中移除标头。 |
| [Set](../../aspose.email.mime/headercollection/set/)(string, string) | 设置标头。 |

### 另请参见

* namespace [Aspose.Email.Mime](../../aspose.email.mime/)
* assembly [Aspose.Email](../../)


