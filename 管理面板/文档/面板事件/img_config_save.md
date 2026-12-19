# img_config_save

面板事件：保存访问配置 `{prefix, domain}`；校验访问路径与外部域名，落盘后即时注册新的前缀路由并返回 `{status, prefix, domain}`，校验失败返回 `{status:"error", error}`。
