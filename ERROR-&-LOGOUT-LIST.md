## LOGOUT 清单：
- 你已在其他电脑登录，请重新登录。
- 你已在手机上退出企业微信
- WXWORK_CRASH	虚拟客户端已崩溃，重启中……
- WXWORK_STUCK	虚拟客户端无响应，重启中……
- ESYNC_DATA	企业微信环境异常，重启中……
- UNKNOWN	系统错误导致虚拟客户端退出，重启中……

## ERROR清单

| Error 事件大类         | 编号 | 描述                                                         | 操作                                                    |
| ---------------------- | ------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| ETIMEOUT               | 1001          | 获取联系人详情                                               | 不抛异常，不触发Erorr 事件                              |
| ETIMEOUT               | 1002          | 获取联系人更多信息                                           | 不抛异常，不触发Erorr 事件                              |
| ETIMEOUT               | 1003          | 获取群列表                                                   | 不抛异常，不触发Erorr 事件                              |
| ETIMEOUT               | 1004          | 获取群成员                                                   | 不抛异常，不触发Erorr 事件                              |
| ETIMEOUT               | 1005          | 获取内部联系人                                               | 不抛异常，不触发Erorr 事件                              |
| ETIMEOUT               | 1006          | 获取外部联系人                                               | 不抛异常，不触发Erorr 事件                              |
| ELOADFILE              | 2002          | 接收到富媒体消息后，加载对应文件超时                         | 抛异常，不触发Erorr 事件                                |
| ESENDMSG               | 3001          | 发消息参数异常，无法发送                                     | 抛异常，不触发Erorr 事件                                |
| EROOMCREATE            | 4001          | 创建群聊的群成员中包含非好友时报错                           | 抛异常，不触发Erorr 事件                                |
| EROOMADD               | 4002          | 所添加成员已经在群聊中                                       | 抛异常，不触发Erorr 事件                                |
| EROOMADD               | 4003          | 所添加成员异常，表现为拉人进群超时                           | 抛异常，不触发Erorr 事件                                |
| EROOMDEL               | 4004          | 所移除成员已经不在群聊中                                     | 抛异常，不触发Erorr 事件                                |
| EROOMDEL               | 4005          | 所移除成员异常，表现为移除进群超时                           | 抛异常，不触发Erorr 事件                                |
| EMODIFYALIAS           | 5001          | 修改备注失败                                                 | 抛异常，不触发Erorr 事件                                |
| EMODIFYPHONE           | 5002          | 修改手机号失败                                               | 抛异常，不触发Erorr 事件                                |
| EMODIFYCOMPANY         | 5003          | 修改企业名称失败                                             | 抛异常，不触发Erorr 事件                                |
| EMODIFYDESCRIPTION     | 5004          | 修改描述失败                                                 | 抛异常，不触发Erorr 事件                                |
| EFRIENDSEARCH          | 6001          | 搜索好友不存在                                               | 抛异常，不触发Erorr 事件                                |
| EFRIENDSEARCH          | 6002          | 搜索账号未绑定企业微信                                       | 抛异常，不触发Erorr 事件                                |
| EFRIENDADD             | 6003          | 添加好友报错                                                 | 抛异常，不触发Erorr 事件                                |
| EACCEPTFRIEND          | 6004          | 该联系人已是好友，通过好友请求报错                           | 抛异常，不触发Erorr 事件                                |
| WXWORK_CRASH--> LOGOUT | 7001          | 企业微信崩溃，docker中黑屏                                   | 触发 LOGOUT事件，并给出原因“虚拟客户端已崩溃，重启中……” |
| WXWORK_STUCK-> LOGOUT  | 7002          | 企业微信卡住，docker 中企业微信存在，但无法对操作进行响应    | 触发 LOGOUT事件，并给出原因“虚拟客户端无响应，重启中……” |
| ESYNC_DATA --> LOGOUT  | 7003          | TIMEOUT ERROR 10次，同步数据异常，docker中企业微信存在       | 触发LOGOUT事件，并给出原因"企业微信环境异常，重启中……"  |
| LAUNCH_TIMEOUT         | 7004          | 启动后10s内，企业微信进程在，企业微信界面不在，系统超时（如果进程还在就杀掉进程）重启 | 还没登陆，没法logout 触发 ERROR 事件                    |
| 一扫码就崩溃           | 7005          | 一扫码就崩溃：启动后，有扫码事件。用户扫码后，进程在，界面不在，界面handle在，通过超时检测。 超时时间10min 15s（企业微信二维码变化10分10s） | 还没登陆，没法logout 触发 ERROR 事件                    |
| LAUNCH_FAILED          | 7006          | 启动后120s内，进程在，界面handle在，界面不在，无法短时间检测，只能通过超时检测。标准为：启动120s内没有login或者scan。异常重启 | 还没登陆，没法logout 触发 ERROR 事件                    |