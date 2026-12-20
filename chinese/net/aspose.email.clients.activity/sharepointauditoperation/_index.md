---
title: "枚举 SharePointAuditOperation"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Activity.SharePointAuditOperation 枚举。SharePoint 审计操作"
type: docs
weight: 1350
url: /zh/net/aspose.email.clients.activity/sharepointauditoperation/
---
## SharePointAuditOperation enumeration

SharePoint 审计操作

```csharp
public enum SharePointAuditOperation
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| AccessInvitationAccepted | `0` | 此操作为预览。邀请的收件人（查看或编辑共享文件（或文件夹））已通过点击邀请中的链接访问共享文件。 |
| AccessInvitationCreated | `1` | 此操作为预览。用户向另一人（组织内或组织外）发送邀请，以在 SharePoint 或 OneDrive for Business 站点上查看或编辑共享文件或文件夹。事件条目的详细信息标识了被共享的文件名称、邀请发送给的用户以及发送邀请者选择的共享权限类型。 |
| AccessInvitationExpired | `2` | 此操作为预览。发送给外部用户的邀请将会过期。默认情况下，发送给组织外用户的邀请如果未被接受，将在 7 天后过期。 |
| AccessInvitationRevoked | `3` | 此操作为预览。SharePoint 或 OneDrive for Business 中站点或文档的站点管理员或所有者撤回了发送给组织外用户的邀请。邀请只能在被接受之前撤回。 |
| AccessInvitationUpdated | `4` | 此操作为预览。创建并发送邀请给他人以在 SharePoint 或 OneDrive for Business 站点上查看或编辑共享文件（或文件夹）的用户重新发送了该邀请。 |
| AccessRequestApproved | `5` | SharePoint 或 OneDrive for Business 中站点或文档的站点管理员或所有者批准了用户对该站点或文档的访问请求。 |
| AccessRequestCreated | `6` | 用户请求访问他们没有权限的 SharePoint 或 OneDrive for Business 中的站点或文档。 |
| AccessRequestRejected | `7` | 此操作为预览。SharePoint 中站点或文档的站点管理员或所有者拒绝了用户的访问请求。 |
| ActivationEnabled | `8` | 此操作为预览。用户可以在浏览器中启用不包含表单代码、需要完全信任、在移动设备上渲染或使用服务器管理员管理的数据连接的表单模板。 |
| AdministratorAddedToTermStore | `9` | 此操作为预览。已添加术语存储管理员。 |
| AdministratorDeletedFromTermStore | `10` | 此操作为预览。已删除术语存储管理员。 |
| AllowGroupCreationSet | `11` | 此操作为预览。站点管理员或所有者向 SharePoint 或 OneDrive for Business 站点添加了一个权限级别，允许被分配该权限的用户为该站点创建组。 |
| AppCatalogCreated | `12` | 此操作为预览。已创建应用目录，以便在您的 SharePoint 环境中提供自定义业务应用。 |
| AuditPolicyRemoved | `13` | 此操作为预览。已为站点集合移除文档生命周期策略。 |
| AuditPolicyUpdate | `14` | 此操作为预览。已为站点集合更新文档生命周期策略。 |
| AzureStreamingEnabledSet | `15` | 此操作为预览。视频门户所有者已允许从 Azure 进行视频流传输。 |
| CollaborationTypeModified | `16` | 此操作为预览。已修改站点上允许的协作类型（例如，内联网、外联网或公共）。 |
| ConnectedSiteSettingModified | `17` | 用户已创建、修改或删除项目与项目站点之间的链接，或在 Project Web App 中修改了该链接的同步设置。 |
| CreateSSOApplication | `18` | 此操作为预览。已在安全存储服务中创建目标应用程序。 |
| CustomFieldOrLookupTableCreated | `19` | 用户在 Project Web App 中创建了自定义字段或查找表/项。 |
| CustomFieldOrLookupTableDeleted | `20` | 用户在 Project Web App 中删除了自定义字段或查找表/项。 |
| CustomFieldOrLookupTableModified | `21` | 用户在 Project Web App 中修改了自定义字段或查找表/项。 |
| CustomizeExemptUsers | `22` | 此操作处于预览阶段。全局管理员在 SharePoint 管理中心自定义了免除用户代理的列表。您可以指定哪些用户代理免于接收整个网页进行索引。这意味着，当您指定为免除的用户代理遇到 InfoPath 表单时，表单将以 XML 文件而非整个网页的形式返回。这使得 InfoPath 表单的索引更快。 |
| DefaultLanguageChangedInTermStore | `23` | 此操作处于预览阶段。术语存储中的语言设置已更改。 |
| DelegateModified | `24` | 用户在 Project Web App 中创建或修改了安全委托。 |
| DelegateRemoved | `25` | 用户在 Project Web App 中删除了安全委托。 |
| DeleteSSOApplication | `26` | 此操作处于预览阶段。已删除一个 SSO 应用程序。 |
| eDiscoveryHoldApplied | `27` | 此操作处于预览阶段。已在内容源上设置了就地保留。就地保留通过在 SharePoint 中使用 eDiscovery 站点集合（例如 eDiscovery Center）进行管理。 |
| eDiscoveryHoldRemoved | `28` | 此操作处于预览阶段。已从内容源中移除就地保留。就地保留通过在 SharePoint 中使用 eDiscovery 站点集合（例如 eDiscovery Center）进行管理。 |
| eDiscoverySearchPerformed | `29` | 此操作处于预览阶段。已使用 SharePoint 中的 eDiscovery 站点集合执行了 eDiscovery 搜索。 |
| EngagementAccepted | `30` | 用户在 Project Web App 中接受了资源参与。 |
| EngagementModified | `31` | 用户在 Project Web App 中修改了资源参与。 |
| EngagementRejected | `32` | 用户在 Project Web App 中拒绝了资源参与。 |
| EnterpriseCalendarModified | `33` | 用户在 Project Web App 中复制、修改或删除企业日历。 |
| EntityDeleted | `34` | 用户在 Project Web App 中删除了时间表。 |
| EntityForceCheckedIn | `35` | 用户在 Project Web App 中强制对日历、自定义字段或查找表进行签入。 |
| ExemptUserAgentSet | `36` | 此操作处于预览阶段。全局管理员在 SharePoint 管理中心将用户代理添加到免除用户代理列表中。 |
| FileAccessed | `37` | 用户或系统账户访问 SharePoint 或 OneDrive for Business 站点上的文件。系统账户也可以生成 FileAccessed 事件。 |
| FileCheckOutDiscarded | `38` | 此操作处于预览阶段。用户放弃（或撤销）已签出的文件。这意味着他们在文件签出期间所做的任何更改都会被丢弃，而不会保存到文档库中的文档版本。 |
| FileCheckedIn | `39` | 此操作处于预览阶段。用户将从 SharePoint 或 OneDrive for Business 文档库签出的文档签入。 |
| FileCheckedOut | `40` | 此操作处于预览阶段。用户签出位于 SharePoint 或 OneDrive for Business 文档库中的文档。用户可以签出并对与他们共享的文档进行更改。 |
| FileCopied | `41` | 用户从 SharePoint 或 OneDrive for Business 站点复制文档。复制的文件可以保存到站点的其他文件夹中。 |
| FileDeleted | `42` | 用户从 SharePoint 或 OneDrive for Business 站点删除文档。 |
| FileDeletedFirstStageRecycleBin | `43` | 用户从 SharePoint 或 OneDrive for Business 站点的回收站中删除文件。 |
| FileDeletedSecondStageRecycleBin | `44` | 用户从 SharePoint 或 OneDrive for Business 站点的二级回收站中删除文件。 |
| FileDownloaded | `45` | 用户从 SharePoint 或 OneDrive for Business 站点下载文档。 |
| FileFetched | `46` | 此事件已被 FileAccessed 事件取代，并已弃用。 |
| FileModified | `47` | 用户或系统帐户修改位于 SharePoint 或 OneDrive for Business 站点上的文档的内容或属性。 |
| FileMoved | `48` | 用户将文档从其在 SharePoint 或 OneDrive for Business 站点上的当前位置移动到新位置。 |
| FilePreviewed | `49` | 用户在 SharePoint 或 OneDrive for Business 站点上预览文档。 |
| FileRenamed | `50` | 用户在 SharePoint 或 OneDrive for Business 站点上重命名文档。 |
| FileRestored | `51` | 用户从 SharePoint 或 OneDrive for Business 站点的回收站恢复文档。 |
| FileSyncDownloadedFull | `52` | 用户建立同步关系，并首次成功从 SharePoint 或 OneDrive for Business 文档库下载文件到其计算机。 |
| FileSyncDownloadedPartial | `53` | 用户成功下载了来自 SharePoint 或 OneDrive for Business 文档库的文件更改。此事件表示文档库中对文件所做的任何更改已下载到用户的计算机。仅下载了更改，因为该文档库之前已由用户下载（如 FileSyncDownloadedFull 事件所示）。 |
| FileSyncUploadedFull | `54` | 此操作处于预览阶段。用户建立同步关系，并首次成功将文件从其计算机上传到 SharePoint 或 OneDrive for Business 文档库。 |
| FileSyncUploadedPartial | `55` | 此操作处于预览阶段。用户成功将对 SharePoint 或 OneDrive for Business 文档库中文件的更改上传。此事件表示对文档库中文件本地版本所做的任何更改已成功上传到文档库。仅上传了更改，因为这些文件之前已由用户上传（如 FileSyncUploadedFull 事件所示）。 |
| FileUploaded | `56` | 用户将文档上传到 SharePoint 或 OneDrive for Business 站点上的文件夹。 |
| FileViewed | `57` | 此事件已被 FileAccessed 事件取代，并已弃用。 |
| FolderCopied | `58` | 用户将文件夹从 SharePoint 或 OneDrive for Business 站点复制到 SharePoint 或 OneDrive for Business 中的其他位置。 |
| FolderCreated | `59` | 用户在 SharePoint 或 OneDrive for Business 站点上创建文件夹。 |
| FolderDeleted | `60` | 用户从 SharePoint 或 OneDrive for Business 站点删除文件夹。 |
| FolderDeletedFirstStageRecycleBin | `61` | 用户从 SharePoint 或 OneDrive for Business 站点的回收站删除文件夹。 |
| FolderDeletedSecondStageRecycleBin | `62` | 用户从 SharePoint 或 OneDrive for Business 站点的二级回收站删除文件夹。 |
| FolderModified | `63` | 用户修改 SharePoint 或 OneDrive for Business 站点上的文件夹。此事件包括文件夹元数据的更改，例如标签和属性。 |
| FolderMoved | `64` | 用户将文件夹从 SharePoint 或 OneDrive for Business 站点移动。 |
| FolderRenamed | `65` | 用户在 SharePoint 或 OneDrive for Business 站点上重命名文件夹。 |
| FolderRestored | `66` | 用户从 SharePoint 或 OneDrive for Business 站点的回收站恢复文件夹。 |
| GroupAdded | `67` | 此操作处于预览阶段。站点管理员或所有者为 SharePoint 或 OneDrive for Business 站点创建组，或执行导致创建组的任务。例如，用户首次创建共享文件的链接时，会向其 OneDrive for Business 站点添加系统组。此事件也可能是用户创建具有编辑权限的共享文件链接的结果。 |
| GroupRemoved | `68` | 此操作处于预览阶段。用户从 SharePoint 或 OneDrive for Business 站点删除组。 |
| GroupUpdated | `69` | 此操作处于预览阶段。站点管理员或所有者更改 SharePoint 或 OneDrive for Business 站点上组的设置。这可能包括更改组名、谁可以查看或编辑组成员资格，以及如何处理成员请求。 |
| LanguageAddedToTermStore | `70` | 此操作处于预览阶段。已向术语库添加语言。 |
| LanguageRemovedFromTermStore | `71` | 此操作处于预览阶段。已从术语库中移除语言。 |
| LegacyWorkflowEnabledSet | `72` | 此操作处于预览阶段。站点管理员或所有者将 theSharePoint Workflow Task 内容类型添加到站点。全局管理员也可以在 theSharePoint 管理中心为整个组织启用工作流。 |
| LookAndFeelModified | `73` | 用户修改快速启动、甘特图格式或组格式。或者用户创建、修改或删除 Project Web App 中的视图。 |
| ManagedSyncClientAllowed | `74` | 用户成功与 SharePoint 或 OneDrive for Business 站点建立同步关系。同步关系成功是因为用户的计算机是已添加到安全收件人列表（即可访问组织中文档库的域列表）中的域的成员。有关此功能的更多信息，请参阅使用 Windows PowerShell cmdlet 为安全收件人列表中的域启用 OneDrive 同步。 |
| MaxQuotaModified | `75` | 此操作处于预览阶段。站点的最大配额已被修改。 |
| MaxResourceUsageModified | `76` | 此操作处于预览阶段。站点的最大允许资源使用已被修改。 |
| MySitePublicEnabledSet | `77` | 此操作处于预览阶段。由 SharePoint 管理员设置了允许用户拥有公共 MySites 的标志。 |
| NewsFeedEnabledSet | `78` | 此操作处于预览阶段。站点管理员或所有者为 SharePoint 或 OneDrive for Business 站点启用 RSS 提要。全局管理员可以在 SharePoint 管理中心为整个组织启用 RSS 提要。 |
| ODBNextUXSettings | `79` | 此操作处于预览阶段。已启用 OneDrive for Business 的新 UI。 |
| OfficeOnDemandSet | `80` | 此操作处于预览阶段。站点管理员启用 Office on Demand，使用户能够访问最新版本的 Office 桌面应用程序。Office on Demand 在 SharePoint 管理中心启用，并且需要包含完整已安装 Office 应用程序的 Office 365 订阅。 |
| PageViewed | `81` | 用户在 SharePoint 站点或 OneDrive for Business 站点上查看页面。这不包括在浏览器中查看来自 SharePoint 站点或 One Drive for Business 站点的文档库文件。 |
| PeopleResultsScopeSet | `82` | 此操作处于预览阶段。站点管理员为 SharePoint 站点创建或更改人员搜索的结果源。 |
| PermissionSyncSettingModified | `83` | 用户在 Project Web App 中修改项目权限同步设置。 |
| PermissionTemplateModified | `84` | 用户在 Project Web App 中创建、修改或删除权限模板。 |
| PortfolioDataAccessed | `85` | 用户在 Project Web App 中访问组合内容（驱动程序库、驱动程序优先级、组合分析）。 |
| PortfolioDataModified | `86` | 用户在 Project Web App 中创建、修改或删除组合数据（驱动程序库、驱动程序优先级、组合分析）。 |
| PreviewModeEnabledSet | `87` | 此操作处于预览阶段。站点管理员为 SharePoint 站点启用文档预览。 |
| ProjectAccessed | `88` | 用户在 Project Web App 中访问项目内容。 |
| ProjectCheckedIn | `89` | 用户将从 Project Web App 签出的项目签入。 |
| ProjectCheckedOut | `90` | 用户从位于 Project Web App 的项目签出。用户可以签出并对有权限打开的项目进行更改。 |
| ProjectCreated | `91` | 用户在 Project Web App 中创建项目。 |
| ProjectDeleted | `92` | 用户在 Project Web App 中删除项目。 |
| ProjectForceCheckedIn | `93` | 用户在 Project Web App 中强制对项目进行签入。 |
| ProjectModified | `94` | 用户在 Project Web App 中修改项目。 |
| ProjectPublished | `95` | 用户在 Project Web App 中发布项目。 |
| ProjectWorkflowRestarted | `96` | 用户在 Project Web App 中重新启动工作流。 |
| PWASettingsAccessed | `97` | 用户通过 CSOM 访问 Project Web App 设置。 |
| PWASettingsModified | `98` | 用户修改 Project Web App 配置。 |
| QueueJobStateModified | `99` | 用户在 Project Web App 中取消或重新启动队列作业。 |
| QuotaWarningEnabledModified | `100` | 此操作处于预览阶段。已修改存储配额警告。 |
| RenderingEnabled | `101` | 此操作处于预览阶段。启用浏览器的表单模板将由 InfoPath 表单服务呈现。 |
| ReportingAccessed | `102` | 用户访问了 Project Web App 中的报告端点。 |
| ReportingSettingModified | `103` | 用户修改 Project Web App 中的报告配置。 |
| ResourceAccessed | `104` | 用户访问 Project Web App 中的企业资源内容。 |
| ResourceCheckedIn | `105` | 用户将从 Project Web App 检出的企业资源签入。 |
| ResourceCheckedOut | `106` | 用户检出位于 Project Web App 的企业资源。 |
| ResourceCreated | `107` | 用户在 Project Web App 中创建企业资源。 |
| ResourceDeleted | `108` | 用户在 Project Web App 中删除企业资源。 |
| ResourceForceCheckedIn | `109` | 用户在 Project Web App 中强制签入企业资源。 |
| ResourceModified | `110` | 用户在 Project Web App 中修改企业资源。 |
| ResourcePlanCheckedInOrOut | `111` | 用户在 Project Web App 中签入或签出资源计划。 |
| ResourcePlanModified | `112` | 用户在 Project Web App 中修改资源计划。 |
| ResourcePlanPublished | `113` | 用户在 Project Web App 中发布资源计划。 |
| ResourceRedacted | `114` | 用户在 Project Web App 中编辑企业资源，删除所有个人信息。 |
| ResourceWarningEnabledModified | `115` | 此操作处于预览阶段。已修改资源配额警告。 |
| SSOGroupCredentialsSet | `116` | 此操作处于预览阶段。已在安全存储服务中设置组凭据。 |
| SSOUserCredentialsSet | `117` | 此操作处于预览阶段。已在安全存储服务中设置用户凭据。 |
| SearchCenterUrlSet | `118` | 此操作处于预览阶段。已设置搜索中心 URL。 |
| SecondaryMySiteOwnerSet | `119` | 此操作处于预览阶段。用户已向其 MySite 添加了次要所有者。 |
| SecurityCategoryModified | `120` | 用户在 Project Web App 中创建、修改或删除安全类别。 |
| SecurityGroupModified | `121` | 用户在 Project Web App 中创建、修改或删除安全组。 |
| SendToConnectionAdded | `122` | 此操作处于预览阶段。全局管理员在 SharePoint 管理中心的记录管理页面上创建新的 Send To 连接。Send To 连接指定文档库或记录中心的设置。当您创建 Send To 连接时，内容组织器可以将文档提交到指定位置。 |
| SendToConnectionRemoved | `123` | 此操作处于预览阶段。全局管理员在 SharePoint 管理中心的记录管理页面上删除 Send To 连接。 |
| SharedLinkCreated | `124` | 用户在 SharePoint 或 OneDrive for Business 中创建指向共享文件的链接。此链接可发送给其他人，以授予他们对该文件的访问权限。用户可以创建两种类型的链接：一种允许用户查看并编辑共享文件的链接，另一种仅允许用户查看文件的链接。 |
| SharedLinkDisabled | `125` | 此操作处于预览阶段。用户永久禁用已创建的共享文件链接。 |
| SharingInvitationAccepted | `126` | 此操作处于预览阶段。用户接受共享文件或文件夹的邀请。当用户与其他用户共享文件时，会记录此事件。 |
| SharingRevoked | `127` | 此操作处于预览阶段。用户取消先前与其他用户共享的文件或文件夹。当用户停止与其他用户共享文件时，会记录此事件。 |
| SharingSet | `128` | 用户将位于 SharePoint 或 OneDrive for Business 中的文件或文件夹与组织内部的其他用户共享。 |
| SiteAdminChangeRequest | `129` | 此操作处于预览阶段。用户请求被添加为 SharePoint 站点集合的站点集合管理员。站点集合管理员对站点集合及其所有子站点拥有完全控制权限。 |
| SiteCollectionAdminAdded | `130` | 此操作处于预览阶段。站点集合管理员或所有者将某人添加为 SharePoint 或 OneDrive for Business 站点的站点集合管理员。站点集合管理员对站点集合及其所有子站点拥有完全控制权限。 |
| SiteCollectionCreated | `131` | 此操作处于预览阶段。全局管理员在您的 SharePoint 组织中创建新的站点集合。 |
| SiteRenamed | `132` | 此操作处于预览阶段。站点管理员或所有者重命名 SharePoint 或 OneDrive for Business 站点。 |
| StatusReportModified | `133` | 用户在 Project Web App 中创建、修改或删除状态报告。 |
| SyncGetChanges | `134` | 此操作处于预览阶段。用户在 SharePoint 或 OneDrive for Business 的操作栏中点击同步，将文档库中文件的任何更改同步到其计算机。 |
| TaskStatusAccessed | `135` | 用户访问 Project Web App 中一个或多个任务的状态。 |
| TaskStatusApproved | `136` | 用户批准 Project Web App 中一个或多个任务的状态更新。 |
| TaskStatusRejected | `137` | 用户拒绝 Project Web App 中一个或多个任务的状态更新。 |
| TaskStatusSaved | `138` | 用户保存 Project Web App 中一个或多个任务的状态更新。 |
| TaskStatusSubmitted | `139` | 用户提交 Project Web App 中一个或多个任务的状态更新。 |
| TimesheetAccessed | `140` | 用户访问 Project Web App 中的时间表。 |
| TimesheetApproved | `141` | 用户批准 Project Web App 中的时间表。 |
| TimesheetRejected | `142` | 用户拒绝 Project Web App 中的时间表。 |
| TimesheetSaved | `143` | 用户保存 Project Web App 中的时间表。 |
| TimesheetSubmitted | `144` | 用户提交 Project Web App 中的状态时间表。 |
| UnmanagedSyncClientBlocked | `145` | 用户尝试从一台不属于您组织域或属于未添加到安全收件人列表（即可访问您组织中文档库的域列表）中的域的计算机，与 SharePoint 或 OneDrive for Business 站点建立同步关系。该同步关系不被允许，用户的计算机被阻止在文档库上进行同步、下载或上传文件。有关此功能的详细信息，请参阅《使用 Windows PowerShell 命令let 为安全收件人列表中的域启用 OneDrive 同步》。 |
| UpdateSSOApplication | `146` | 此操作处于预览阶段。安全存储服务中的目标应用已更新。 |
| UserAddedToGroup | `147` | 此操作处于预览阶段。站点管理员或所有者在 SharePoint 或 OneDrive for Business 站点上将人员添加到组中。将人员添加到组会授予该用户分配给该组的权限。 |
| UserRemovedFromGroup | `148` | 此操作处于预览阶段。站点管理员或所有者在 SharePoint 或 OneDrive for Business 站点上将人员从组中移除。人员被移除后，将不再拥有分配给该组的权限。 |
| WorkflowModified | `149` | 用户在 Project Web App 中创建、修改或删除企业项目类型或工作流阶段或步骤。 |

### 另请参见

* namespace [Aspose.Email.Clients.Activity](../../aspose.email.clients.activity/)
* assembly [Aspose.Email](../../)


