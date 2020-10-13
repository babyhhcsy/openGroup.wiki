**在idea的左下角中，显示出消息弹窗**
[][1]
	NotificationGroup notificationGroup = new NotificationGroup("测试通知", NotificationDisplayType.STICKY_BALLOON,true);
	    Notification notification = notificationGroup.createNotification("通知标题头", "我是通知内容<b>加粗内容</b>超链接打开选中内容 <a href=\"settings\">设置</a>", NotificationType.INFORMATION,
	          (notification1, hyperlinkEvent) -> {
	            notification1.expire();
	            ShowSettingsUtil.getInstance().showSettingsDialog(context.getProject(), SearchableConfigurable.class);
	          }
	    );
	    Notifications.Bus.notify(notification, context.getProject());

[1]:	https://raw.githubusercontent.com/wiki/babyhcsy/openGroup/WX20201013-143541.png "图片"