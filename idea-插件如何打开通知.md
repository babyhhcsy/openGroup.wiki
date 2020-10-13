

` NotificationGroup notificationGroup = new NotificationGroup("测试通知", NotificationDisplayType.BALLOON,true);
    Notification notification = notificationGroup.createNotification("Custom Postfix Templates 2.0", "Version 2.0 brings you user and web template files. Please check your <a href=\"settings\">settings</a> to configure the plugin.", NotificationType.INFORMATION,
            (notification1, hyperlinkEvent) -> {
              notification1.expire();
            }
    );
    Notifications.Bus.notify(notification, context.getProject());
`