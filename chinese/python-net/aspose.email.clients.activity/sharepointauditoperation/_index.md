---
title: "SharePointAuditOperation"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 450
url: /zh/python-net/aspose.email.clients.activity/sharepointauditoperation/
---

## SharePointAuditOperation enumeration

SharePoint 审计操作

## Members
| 成员名称 | 描述 |
| :- | :- |
| ACCESS_INVITATION_ACCEPTED | 此操作处于预览阶段。	<br/>            收到查看或编辑共享文件（或文件夹）邀请的收件人已通过点击邀请中的链接访问了共享文件。 |
| ACCESS_INVITATION_CREATED | 此操作处于预览阶段。	<br/>            用户向组织内外的其他人发送邀请，以查看或编辑 SharePoint 或 OneDrive for Business 站点上的共享文件或文件夹。 <br/>            事件条目的详细信息标识了被共享的文件名称、邀请发送给的用户，以及发送邀请者选择的共享权限类型。 |
| ACCESS_INVITATION_EXPIRED | 此操作处于预览阶段。	<br/>            发送给外部用户的邀请已过期。默认情况下，发送给组织外用户的邀请如果未被接受，将在 7 天后过期。 |
| ACCESS_INVITATION_REVOKED | 此操作处于预览阶段。	<br/>            SharePoint 或 OneDrive for Business 中站点或文档的站点管理员或所有者撤回发送给组织外用户的邀请。 <br/>            邀请只能在被接受之前撤回。 |
| ACCESS_INVITATION_UPDATED | 此操作处于预览阶段。	<br/>            创建并发送邀请给其他人以在 SharePoint 或 OneDrive for Business 站点上查看或编辑共享文件（或文件夹）的用户重新发送该邀请。 |
| ACCESS_REQUEST_APPROVED | SharePoint 或 OneDrive for Business 中站点或文档的站点管理员或所有者批准用户对该站点或文档的访问请求。 |
| ACCESS_REQUEST_CREATED | 用户请求访问其在 SharePoint 或 OneDrive for Business 中没有权限访问的站点或文档。 |
| ACCESS_REQUEST_REJECTED | 此操作处于预览阶段。	<br/>            SharePoint 中站点或文档的站点管理员或所有者拒绝用户对该站点或文档的访问请求。 |
| ACTIVATION_ENABLED | 此操作处于预览阶段。	<br/>            用户可以在浏览器中启用不包含表单代码、需要完全信任、在移动设备上启用渲染或使用由服务器管理员管理的数据连接的表单模板。 |
| ADMINISTRATOR_ADDED_TO_TERM_STORE | 此操作处于预览阶段。	<br/>            已添加术语存储管理员。 |
| ADMINISTRATOR_DELETED_FROM_TERM_STORE | 此操作处于预览阶段。	<br/>            已删除术语存储管理员。 |
| ALLOW_GROUP_CREATION_SET | 此操作处于预览阶段。	<br/>            站点管理员或所有者向 SharePoint 或 OneDrive for Business 站点添加一个权限级别，使被授予该权限的用户能够为该站点创建组。 |
| APP_CATALOG_CREATED | 此操作处于预览阶段。	<br/>            已创建应用目录，以便在您的 SharePoint 环境中提供自定义业务应用。 |
| AUDIT_POLICY_REMOVED | 此操作处于预览阶段。	<br/>            已为站点集合移除文档生命周期策略。 |
| AUDIT_POLICY_UPDATE | 此操作处于预览阶段。	<br/>            已为站点集合更新文档生命周期策略。 |
| AZURE_STREAMING_ENABLED_SET | 此操作处于预览阶段。	<br/>            视频门户所有者已允许从 Azure 进行视频流传输。 |
| COLLABORATION_TYPE_MODIFIED | 此操作处于预览阶段。	<br/>            已修改站点上允许的协作类型（例如，内联网、外联网或公共）。 |
| CONNECTED_SITE_SETTING_MODIFIED | 用户已创建、修改或删除项目与项目站点之间的链接，或用户在 Project Web App 中修改了该链接的同步设置。 |
| CREATE_SSO_APPLICATION | 此操作处于预览阶段。	<br/>            已在 Secure store service 中创建目标应用程序。 |
| CUSTOM_FIELD_OR_LOOKUP_TABLE_CREATED | 用户在 Project Web App 中创建了自定义字段或查找表/项。 |
| CUSTOM_FIELD_OR_LOOKUP_TABLE_DELETED | 用户在 Project Web App 中删除了自定义字段或查找表/项。 |
| CUSTOM_FIELD_OR_LOOKUP_TABLE_MODIFIED | 用户在 Project Web App 中修改了自定义字段或查找表/项。 |
| CUSTOMIZE_EXEMPT_USERS | 此操作处于预览阶段。	<br/>            全局管理员自定义了 SharePoint 管理中心中免除的用户代理列表。<br/>            您可以指定哪些用户代理免于接收整个网页进行索引。<br/>            这意味着，当您指定为免除的用户代理遇到 InfoPath 表单时，表单将以 XML 文件而非整个网页的形式返回。<br/>            这使得 InfoPath 表单的索引更快。 |
| DEFAULT_LANGUAGE_CHANGED_IN_TERM_STORE | 此操作处于预览阶段。	<br/>            已在术语存储中更改语言设置。 |
| DELEGATE_MODIFIED | 用户在 Project Web App 中创建或修改了安全委托。 |
| DELEGATE_REMOVED | 用户在 Project Web App 中删除了安全委托。 |
| DELETE_SSO_APPLICATION | 此操作处于预览阶段。	<br/>            已删除 SSO 应用程序。 |
| E_DISCOVERY_HOLD_APPLIED | 此操作处于预览阶段。	<br/>            已在内容源上设置就地保留。就地保留通过在 SharePoint 中使用 eDiscovery 站点集合（例如 eDiscovery 中心）进行管理。 |
| E_DISCOVERY_HOLD_REMOVED | 此操作处于预览阶段。	<br/>            已从内容源中移除就地保留。就地保留通过在 SharePoint 中使用 eDiscovery 站点集合（例如 eDiscovery 中心）进行管理。 |
| E_DISCOVERY_SEARCH_PERFORMED | 此操作处于预览阶段。	<br/>            使用 SharePoint 中的 eDiscovery 站点集合执行了 eDiscovery 搜索。 |
| ENGAGEMENT_ACCEPTED | 用户在 Project Web App 中接受资源参与。 |
| ENGAGEMENT_MODIFIED | 用户在 Project Web App 中修改资源参与。 |
| ENGAGEMENT_REJECTED | 用户在 Project Web App 中拒绝资源参与。 |
| ENTERPRISE_CALENDAR_MODIFIED | 用户在 Project Web App 中复制、修改或删除企业日历。 |
| ENTITY_DELETED | 用户在 Project Web App 中删除时间表。 |
| ENTITY_FORCE_CHECKED_IN | 用户在 Project Web App 中强制对日历、自定义字段或查找表进行签入。 |
| EXEMPT_USER_AGENT_SET | 此操作处于预览阶段。	<br/>            全局管理员在 SharePoint 管理中心将用户代理添加到免除用户代理列表中。 |
| FILE_ACCESSED | 用户或系统账户访问 SharePoint 或 OneDrive for Business 站点上的文件。系统账户也可以生成 FileAccessed 事件。 |
| FILE_CHECK_OUT_DISCARDED | 此操作处于预览阶段。	<br/>            用户放弃（或撤销）已签出的文件。 <br/>            这意味着他们在签出文件时所做的任何更改都会被放弃，而不会保存到文档库中的文档版本。 |
| FILE_CHECKED_IN | 此操作处于预览阶段。	<br/>            用户将从 SharePoint 或 OneDrive for Business 文档库签出的文档签入。 |
| FILE_CHECKED_OUT | 此操作处于预览阶段。	<br/>            用户签出位于 SharePoint 或 OneDrive for Business 文档库中的文档。用户可以签出并对与他们共享的文档进行更改。 |
| FILE_COPIED | 用户从 SharePoint 或 OneDrive for Business 站点复制文档。复制的文件可以保存到站点的另一个文件夹中。 |
| FILE_DELETED | 用户从 SharePoint 或 OneDrive for Business 站点删除文档。 |
| FILE_DELETED_FIRST_STAGE_RECYCLE_BIN | 用户从 SharePoint 或 OneDrive for Business 站点的回收站中删除文件。 |
| FILE_DELETED_SECOND_STAGE_RECYCLE_BIN | 用户从 SharePoint 或 OneDrive for Business 站点的二级回收站中删除文件。 |
| FILE_DOWNLOADED | 用户从 SharePoint 或 OneDrive for Business 站点下载文档。 |
| FILE_FETCHED | 此事件已被 FileAccessed 事件取代，并已弃用。 |
| FILE_MODIFIED | 用户或系统账户修改位于 SharePoint 或 OneDrive for Business 站点的文档的内容或属性。 |
| FILE_MOVED | 用户将文档从 SharePoint 或 OneDrive for Business 站点的当前位置移动到新位置。 |
| FILE_PREVIEWED | 用户在 SharePoint 或 OneDrive for Business 站点预览文档。 |
| FILE_RENAMED | 用户在 SharePoint 或 OneDrive for Business 站点重命名文档。 |
| FILE_RESTORED | 用户从 SharePoint 或 OneDrive for Business 站点的回收站恢复文档。 |
| FILE_SYNC_DOWNLOADED_FULL | 用户建立同步关系，并首次成功将文件从 SharePoint 或 OneDrive for Business 文档库下载到其计算机。 |
| FILE_SYNC_DOWNLOADED_PARTIAL | 用户成功下载了 SharePoint 或 OneDrive for Business 文档库中文件的所有更改。 <br/>            此事件表示文档库中对文件所做的任何更改已下载到用户的计算机。 <br/>            仅下载了更改，因为该文档库之前已由用户下载（如 FileSyncDownloadedFull 事件所示）。 |
| FILE_SYNC_UPLOADED_FULL | 此操作处于预览阶段。	<br/>            用户建立同步关系，并首次成功地将文件从其计算机上传到 SharePoint 或 OneDrive for Business 文档库。 |
| FILE_SYNC_UPLOADED_PARTIAL | 此操作处于预览阶段。	<br/>            用户成功上传对 SharePoint 或 OneDrive for Business 文档库中文件的更改。 <br/>            此事件表示，对文档库中文件的本地版本所做的任何更改已成功上传到文档库。 <br/>            仅上传更改，因为这些文件之前已由用户上传（如 FileSyncUploadedFull 事件所示）。 |
| FILE_UPLOADED | 用户将文档上传到 SharePoint 或 OneDrive for Business 站点上的文件夹。 |
| FILE_VIEWED | 此事件已被 FileAccessed 事件取代，并已弃用。 |
| FOLDER_COPIED | 用户将文件夹从 SharePoint 或 OneDrive for Business 站点复制到 SharePoint 或 OneDrive for Business 中的其他位置。 |
| FOLDER_CREATED | 用户在 SharePoint 或 OneDrive for Business 站点上创建文件夹。 |
| FOLDER_DELETED | 用户从 SharePoint 或 OneDrive for Business 站点删除文件夹。 |
| FOLDER_DELETED_FIRST_STAGE_RECYCLE_BIN | 用户从 SharePoint 或 OneDrive for Business 站点的回收站中删除文件夹。 |
| FOLDER_DELETED_SECOND_STAGE_RECYCLE_BIN | 用户从 SharePoint 或 OneDrive for Business 站点的二级回收站中删除文件夹。 |
| FOLDER_MODIFIED | 用户修改 SharePoint 或 OneDrive for Business 站点上的文件夹。此事件包括文件夹元数据的更改，例如标签和属性。 |
| FOLDER_MOVED | 用户将文件夹从 SharePoint 或 OneDrive for Business 站点移动。 |
| FOLDER_RENAMED | 用户重命名 SharePoint 或 OneDrive for Business 站点上的文件夹。 |
| FOLDER_RESTORED | 用户从 SharePoint 或 OneDrive for Business 站点的回收站恢复文件夹。 |
| GROUP_ADDED | 此操作处于预览阶段。	<br/>            站点管理员或所有者为 SharePoint 或 OneDrive for Business 站点创建组，或执行导致创建组的任务。 <br/>            例如，用户首次创建共享文件的链接时，系统组会被添加到用户的 OneDrive for Business 站点。 <br/>            此事件也可能是用户创建具有编辑权限的共享文件链接的结果。 |
| GROUP_REMOVED | 此操作处于预览阶段。	<br/>            用户从 SharePoint 或 OneDrive for Business 站点删除组。 |
| GROUP_UPDATED | 此操作处于预览阶段。	<br/>            站点管理员或所有者更改 SharePoint 或 OneDrive for Business 站点中组的设置。 <br/>            这可能包括更改组名、谁可以查看或编辑组成员资格，以及如何处理成员资格请求。 |
| LANGUAGE_ADDED_TO_TERM_STORE | 此操作处于预览阶段。	<br/>            已向术语存储添加语言。 |
| LANGUAGE_REMOVED_FROM_TERM_STORE | 此操作处于预览阶段。	<br/>            已从术语存储中移除语言。 |
| LEGACY_WORKFLOW_ENABLED_SET | 此操作处于预览阶段。	<br/>            站点管理员或所有者向站点添加 theSharePoint Workflow Task 内容类型。全局管理员也可以在 theSharePoint 管理中心为整个组织启用工作流。 |
| LOOK_AND_FEEL_MODIFIED | 用户修改快速启动、甘特图格式或组格式。或者用户在 Project Web App 中创建、修改或删除视图。 |
| MANAGED_SYNC_CLIENT_ALLOWED | 用户成功与 SharePoint 或 OneDrive for Business 站点建立同步关系。 <br/>            同步关系成功是因为用户的计算机属于已添加到域列表（称为安全收件人列表）中的域，该列表允许访问组织中的文档库。 <br/>            有关此功能的更多信息，请参阅使用 Windows PowerShell cmdlet 为安全收件人列表中的域启用 OneDrive 同步。 |
| MAX_QUOTA_MODIFIED | 此操作处于预览阶段。	<br/>            已修改站点的最大配额。 |
| MAX_RESOURCE_USAGE_MODIFIED | 此操作处于预览阶段。	<br/>            已修改站点的最大允许资源使用量。 |
| MY_SITE_PUBLIC_ENABLED_SET | 此操作处于预览阶段。	<br/>            已由 SharePoint 管理员设置允许用户拥有公共 MySites 的标志。 |
| NEWS_FEED_ENABLED_SET | 此操作处于预览阶段。	<br/>            站点管理员或所有者为 SharePoint 或 OneDrive for Business 站点启用 RSS 源。 <br/>            全局管理员可以在 SharePoint 管理中心为整个组织启用 RSS 源。 |
| ODB_NEXT_UX_SETTINGS | 此操作处于预览阶段。	<br/>            已启用 OneDrive for Business 的新 UI。 |
| OFFICE_ON_DEMAND_SET | 此操作处于预览阶段。	<br/>            站点管理员启用 Office on Demand，使用户能够访问最新版本的 Office 桌面应用程序。 <br/>            Office on Demand 在 SharePoint 管理中心启用，并且需要包含完整已安装 Office 应用程序的 Office 365 订阅。 |
| PAGE_VIEWED | 用户在 SharePoint 站点或 OneDrive for Business 站点上查看页面。 <br/>            这不包括在浏览器中查看来自 SharePoint 站点或 OneDrive for Business 站点的文档库文件。 |
| PEOPLE_RESULTS_SCOPE_SET | 此操作处于预览阶段。	<br/>            站点管理员为 SharePoint 站点创建或更改人员搜索的结果源。 |
| PERMISSION_SYNC_SETTING_MODIFIED | 用户在 Project Web App 中修改项目权限同步设置。 |
| PERMISSION_TEMPLATE_MODIFIED | 用户在 Project Web App 中创建、修改或删除权限模板。 |
| PORTFOLIO_DATA_ACCESSED | 用户在 Project Web App 中访问投资组合内容（驱动程序库、驱动程序优先级、投资组合分析）。 |
| PORTFOLIO_DATA_MODIFIED | 用户在 Project Web App 中创建、修改或删除投资组合数据（驱动程序库、驱动程序优先级、投资组合分析）。 |
| PREVIEW_MODE_ENABLED_SET | 此操作处于预览阶段。	<br/>            站点管理员为 SharePoint 站点启用文档预览。 |
| PROJECT_ACCESSED | 用户在 Project Web App 中访问项目内容。 |
| PROJECT_CHECKED_IN | 用户将从 Project Web App 中签出的项目签入。 |
| PROJECT_CHECKED_OUT | 用户从 Project Web App 中签出项目。用户可以签出并对有权限打开的项目进行更改。 |
| PROJECT_CREATED | 用户在 Project Web App 中创建项目。 |
| PROJECT_DELETED | 用户在 Project Web App 中删除项目。 |
| PROJECT_FORCE_CHECKED_IN | 用户在 Project Web App 中强制对项目进行签入。 |
| PROJECT_MODIFIED | 用户在 Project Web App 中修改项目。 |
| PROJECT_PUBLISHED | 用户在 Project Web App 中发布项目。 |
| PROJECT_WORKFLOW_RESTARTED | 用户在 Project Web App 中重新启动工作流。 |
| PWA_SETTINGS_ACCESSED | 用户通过 CSOM 访问 Project Web App 设置。 |
| PWA_SETTINGS_MODIFIED | 用户修改 Project Web App 配置。 |
| QUEUE_JOB_STATE_MODIFIED | 用户在 Project Web App 中取消或重新启动队列作业。 |
| QUOTA_WARNING_ENABLED_MODIFIED | 此操作处于预览阶段。	<br/>            已修改存储配额警告。 |
| RENDERING_ENABLED | 此操作处于预览阶段。	<br/>            浏览器启用的表单模板将由 InfoPath 表单服务呈现。 |
| REPORTING_ACCESSED | 用户访问了 Project Web App 中的报告端点。 |
| REPORTING_SETTING_MODIFIED | 用户在 Project Web App 中修改报告配置。 |
| RESOURCE_ACCESSED | 用户在 Project Web App 中访问企业资源内容。 |
| RESOURCE_CHECKED_IN | 用户在 Project Web App 中将检出的企业资源签入。 |
| RESOURCE_CHECKED_OUT | 用户在 Project Web App 中检出企业资源。 |
| RESOURCE_CREATED | 用户在 Project Web App 中创建企业资源。 |
| RESOURCE_DELETED | 用户在 Project Web App 中删除企业资源。 |
| RESOURCE_FORCE_CHECKED_IN | 用户在 Project Web App 中强制签入企业资源。 |
| RESOURCE_MODIFIED | 用户在 Project Web App 中修改企业资源。 |
| RESOURCE_PLAN_CHECKED_IN_OR_OUT | 用户在 Project Web App 中签入或签出资源计划。 |
| RESOURCE_PLAN_MODIFIED | 用户在 Project Web App 中修改资源计划。 |
| RESOURCE_PLAN_PUBLISHED | 用户在 Project Web App 中发布资源计划。 |
| RESOURCE_REDACTED | 用户在 Project Web App 中对企业资源进行编辑，删除所有个人信息。 |
| RESOURCE_WARNING_ENABLED_MODIFIED | 此操作处于预览阶段。	<br/>            已修改资源配额警告。 |
| SSO_GROUP_CREDENTIALS_SET | 此操作处于预览阶段。	<br/>            已在安全存储服务中设置组凭据。 |
| SSO_USER_CREDENTIALS_SET | 此操作处于预览阶段。	<br/>            在安全存储服务中设置了用户凭据。 |
| SEARCH_CENTER_URL_SET | 此操作处于预览阶段。	<br/>            已设置搜索中心 URL。 |
| SECONDARY_MY_SITE_OWNER_SET | 此操作处于预览阶段。	<br/>            有用户向其 MySite 添加了次要所有者。 |
| SECURITY_CATEGORY_MODIFIED | 用户在 Project Web App 中创建、修改或删除安全类别。 |
| SECURITY_GROUP_MODIFIED | 用户在 Project Web App 中创建、修改或删除安全组。 |
| SEND_TO_CONNECTION_ADDED | 此操作处于预览阶段。	<br/>            全局管理员在 SharePoint 管理中心的记录管理页面上创建新的 Send To 连接。 <br/>            Send To 连接指定文档库或记录中心的设置。 <br/>            创建 Send To 连接后，内容组织器可以将文档提交到指定位置。 |
| SEND_TO_CONNECTION_REMOVED | 此操作处于预览阶段。	<br/>            全局管理员在 SharePoint 管理中心的记录管理页面上删除 Send To 连接。 |
| SHARED_LINK_CREATED | 用户在 SharePoint 或 OneDrive for Business 中创建指向共享文件的链接。 <br/>            可以将此链接发送给其他人，以授予他们对文件的访问权限。 <br/>            用户可以创建两种类型的链接：一种允许用户查看和编辑共享文件的链接，另一种仅允许用户查看文件的链接。 |
| SHARED_LINK_DISABLED | 此操作处于预览阶段。	<br/>            用户永久禁用先前创建的共享文件链接。 |
| SHARING_INVITATION_ACCEPTED | 此操作处于预览阶段。	<br/>            用户接受共享文件或文件夹的邀请。当用户与其他用户共享文件时，会记录此事件。 |
| SHARING_REVOKED | 此操作处于预览阶段。	<br/>            用户取消先前与其他用户共享的文件或文件夹。当用户停止与其他用户共享文件时，会记录此事件。 |
| SHARING_SET | 用户在 SharePoint 或 OneDrive for Business 中将文件或文件夹共享给组织内部的另一位用户。 |
| SITE_ADMIN_CHANGE_REQUEST | 此操作为预览。	<br/>            用户请求被添加为 SharePoint 站点集合的站点集合管理员。 <br/>            站点集合管理员对站点集合及所有子站点拥有完全控制权限。 |
| SITE_COLLECTION_ADMIN_ADDED | 此操作为预览。	<br/>            站点集合管理员或所有者将某人添加为 SharePoint 或 OneDrive for Business 站点的站点集合管理员。 <br/>            站点集合管理员对站点集合及所有子站点拥有完全控制权限。 |
| SITE_COLLECTION_CREATED | 此操作为预览。	<br/>            全局管理员在您的 SharePoint 组织中创建新的站点集合。 |
| SITE_RENAMED | 此操作为预览。	<br/>            站点管理员或所有者重命名 SharePoint 或 OneDrive for Business 站点 |
| STATUS_REPORT_MODIFIED | 用户在 Project Web App 中创建、修改或删除状态报告。 |
| SYNC_GET_CHANGES | 此操作为预览。	<br/>            用户在 SharePoint 或 OneDrive for Business 的操作栏中点击同步，以将文档库中文件的任何更改同步到其计算机。 |
| TASK_STATUS_ACCESSED | 用户在 Project Web App 中访问一个或多个任务的状态。 |
| TASK_STATUS_APPROVED | 用户在 Project Web App 中批准一个或多个任务的状态更新。 |
| TASK_STATUS_REJECTED | 用户在 Project Web App 中拒绝一个或多个任务的状态更新。 |
| TASK_STATUS_SAVED | 用户在 Project Web App 中保存一个或多个任务的状态更新。 |
| TASK_STATUS_SUBMITTED | 用户在 Project Web App 中提交一个或多个任务的状态更新。 |
| TIMESHEET_ACCESSED | 用户在 Project Web App 中访问工时表。 |
| TIMESHEET_APPROVED | 用户在 Project Web App 中批准工时表。 |
| TIMESHEET_REJECTED | 用户在 Project Web App 中拒绝了工时表。 |
| TIMESHEET_SAVED | 用户在 Project Web App 中保存了工时表。 |
| TIMESHEET_SUBMITTED | 用户在 Project Web App 中提交了状态工时表。 |
| UNMANAGED_SYNC_CLIENT_BLOCKED | 用户尝试与 SharePoint 或 OneDrive for Business 站点建立同步关系 <br/>            来自未加入贵组织域或属于未添加到安全收件人列表（可访问贵组织文档库的域列表）中的域的计算机。 <br/>            不允许此同步关系，用户的计算机被阻止在文档库上同步、下载或上传文件。 <br/>            有关此功能的信息，请参阅 使用 Windows PowerShell cmdlet 为安全收件人列表中的域启用 OneDrive 同步。 |
| UPDATE_SSO_APPLICATION | 此操作处于预览阶段。	<br/>            在安全存储服务中已更新目标应用程序。 |
| USER_ADDED_TO_GROUP | 站点管理员或所有者在 SharePoint 或 OneDrive for Business 站点上将人员添加到组中。 <br/>            将人员添加到组会授予该用户分配给该组的权限。 |
| USER_REMOVED_FROM_GROUP | 站点管理员或所有者在 SharePoint 或 OneDrive for Business 站点上将人员从组中移除。 <br/>            人员被移除后，将不再获得分配给该组的权限。 |
| WORKFLOW_MODIFIED | 用户在 Project Web App 中创建、修改或删除企业项目类型或工作流的阶段或步骤。 |

### 另请参阅

* namespace [aspose.email.clients.activity](/email/python-net/aspose.email.clients.activity/)
* assembly [Aspose.Email](/email/python-net/)

