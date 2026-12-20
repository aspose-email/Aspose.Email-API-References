---
title: "EmailClient.ConnectionAsgmtMode"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmailClient 属性。获取或设置在多线程环境中定义连接分配模式的值。以下是可用的连接类型： 主连接是随邮件客户端一起创建和释放的连接，不能手动创建或释放。 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，则该线程中执行的所有 EmailClient 方法将隐式使用此连接。 每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。这些连接可以使用 EmailClient.CreateConnectioncreateAsDefaultConnection true 方法手动创建。如果未使用默认连接，则根据连接分配模式，主连接将隐式代替使用。 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection 方法或 EmailClient.CreateConnectioncreateAsDefaultConnection false 方法手动创建。 以下是连接分配类型： ConnectionAsgmtType.UseMainOrDefault 此模式是 EmailClient 的默认模式。若未创建默认连接或未显式将连接作为方法参数传入，Email 客户端在多线程的所有操作中使用主连接。主连接是在创建 EmailClient 的同时创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有 EmailClient 方法都会隐式使用该默认连接。如果未创建默认连接，则使用主连接。用户也可以使用 CreateConnection 方法创建未绑定到线程的非默认连接。如果用户想使用除主连接和默认连接之外的其他连接，必须将该连接显式作为方法参数传入。用户可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，若用户使用 Thread 对象进行多任务编程，默认连接能够正常工作；若使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户在线程结束时必须手动释放默认连接。 ConnectionAsgmtType.UseMain Email 客户端在多线程的所有操作中使用主连接。主连接是在创建 EmailClient 时创建的。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的非默认连接。如果用户想使用除主连接之外的其他连接，必须将该连接显式作为方法参数传入。用户可以额外创建任意数量的连接。 ConnectionAsgmtType.UseDefault Email 客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某线程尚未创建默认连接，首次调用 EmailClient 方法时，Email 客户端会在执行第一次操作前为该线程隐式创建默认连接。用户不能使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。创建了线程的默认连接后，所有在该线程中调用的 EmailClient 方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的非默认连接。如果用户想使用除默认连接之外的其他连接，必须将该连接显式作为方法参数传入。用户可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，若用户使用 Thread 对象进行多任务编程，默认连接能够正常工作；若使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为异常。为避免此问题，用户在线程结束时必须手动释放默认连接。"
type: docs
weight: 30
url: /zh/net/aspose.email.clients/emailclient/connectionasgmtmode/
---
## EmailClient.ConnectionAsgmtMode property

获取或设置定义多线程环境中连接分配模式的值。以下是连接类型： - 主连接是随邮件客户端一起创建和释放的连接。它不能被手动创建或释放。 - 默认连接是某个线程的默认连接。如果默认连接存在且 ConnectionAsgmtMode 允许，所有在该线程中执行的邮件客户端方法将隐式使用此连接。每个线程只能存在一个默认连接。它可以手动或自动创建，取决于 EmailClient.ConnectionAsgmtMode 属性。这些连接可以使用 EmailClient.CreateConnection(createAsDefaultConnection = true) 方法手动创建。如果默认连接未被使用（取决于连接分配模式），则会隐式使用主连接。 - 独立连接是未绑定到线程的连接。它们可以手动创建，并且必须作为方法参数显式使用。这些连接可以使用 EmailClient.CreateConnection() 方法或 EmailClient.CreateConnection(createAsDefaultConnection = false) 方法手动创建。以下是连接分配类型： - ConnectionAsgmtType.UseMainOrDefault 此模式是电子邮件客户端的默认模式。若默认连接未创建或未显式作为方法参数传入，电子邮件客户端将在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户可以使用 CreateConnection 方法为线程创建默认连接。如果为线程创建了默认连接，则在该线程中调用的所有电子邮件客户端方法都会隐式使用它。如果未为线程创建默认连接，则在该线程中调用的所有电子邮件客户端方法都会使用主连接。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接（如果使用了它）。 - ConnectionAsgmtType.UseMain 电子邮件客户端在多线程的所有操作中使用主连接。主连接是在与电子邮件客户端同一时间创建的连接。用户不能创建默认连接。用户可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。 - ConnectionAsgmtType.UseDefault 电子邮件客户端在多线程的所有操作中仅隐式使用默认连接。此模式下不使用主连接。如果某线程尚未创建默认连接（首次调用电子邮件客户端方法），电子邮件客户端将在执行首次操作前为该线程隐式创建默认连接。用户不能使用 CreateConnection 方法为线程创建默认连接，因为它们会自动创建。当为线程创建默认连接后，所有在该线程中调用的电子邮件客户端方法都会隐式使用它。用户也可以使用 CreateConnection 方法创建未绑定到线程的连接（非默认连接）。如果用户想使用其他连接（非主连接且非默认连接），则必须将该连接显式作为方法参数传入。用户还可以额外创建任意数量的连接。每个线程只能有一个默认连接。请注意，如果用户使用 Thread 对象进行多任务编程，默认连接能够正常工作。如果用户使用 ConnectionPool 或 Task 对象进行多任务编程，此模式可能导致程序行为错误。为避免此问题，用户必须在线程结束时手动释放默认连接。

```csharp
public virtual ConnectionAsgmtType ConnectionAsgmtMode { get; set; }
```

### 另请参见

* enum [ConnectionAsgmtType](../../connectionasgmttype/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)


