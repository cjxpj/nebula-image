# img_config_save

面板事件：保存访问配置 `{prefix}`；校验访问路径，落盘后即时注册新的前缀路由并返回 `{status, prefix}`，校验失败返回 `{status:"error", error}`。
