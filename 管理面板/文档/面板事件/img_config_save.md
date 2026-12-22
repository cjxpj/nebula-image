# img_config_save

面板事件：保存配置，请求 `{prefix, site_public?, public_upload?}`，返回 `{status, prefix, site_public, public_upload}`。校验访问路径后落盘并即时按新前缀重新注册图片与站点路由；未开启 `site_public` 时 `public_upload` 会被强制关闭。
