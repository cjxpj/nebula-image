# img_upload_chunk

面板事件：写入单个上传分块，请求 `{id, name, index, total, data}`，其中 `data` 为 base64 文本；编号只允许字母数字下划线和连字符，单块校验图片后缀与大小后写到 `database/图床/上传/<id>/chunk_<index>`。
