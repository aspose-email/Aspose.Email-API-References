---
title: "Contact.op_Implicit"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Contact 方法。将 Contact 转换为 MapiContact 对象"
type: docs
weight: 420
url: /zh/net/aspose.email.personalinfo/contact/op_implicit/
---
## implicit operator {#op_implicit}

将一个 [`Contact`](../) 转换为 [`MapiContact`](../../../aspose.email.mapi/mapicontact/) 对象。

```csharp
public static implicit operator MapiContact(Contact contact)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 联系人 | Contact | 要转换的联系人。 |

### 返回值

一个 [`MapiContact`](../../../aspose.email.mapi/mapicontact/)，以 Outlook 形式保存相同的信息。

## 备注

此转换是隐式的，因此可以在需要 [`MapiContact`](../../../aspose.email.mapi/mapicontact/) 的任何地方传入 [`Contact`](../)。

### 另请参见

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## implicit operator {#op_implicit_1}

将一个 [`MapiContact`](../../../aspose.email.mapi/mapicontact/) 转换为 [`Contact`](../) 对象。

```csharp
public static implicit operator Contact(MapiContact contact)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 联系人 | MapiContact | 要转换的 Outlook 联系人。 |

### 返回值

一个保存相同信息的 [`Contact`](../)。

## 备注

此转换是隐式的，因此可以在需要 [`Contact`](../) 的任何地方传入 [`MapiContact`](../../../aspose.email.mapi/mapicontact/)。

### 另请参见

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)


