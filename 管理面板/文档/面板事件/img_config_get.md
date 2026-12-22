# img_config_get

面板事件：读取当前访问与站点配置，返回 `{status, prefix, site_public, public_upload}`；站点开关均为布尔值，未公开站点时 `public_upload` 恒为 `false`。
