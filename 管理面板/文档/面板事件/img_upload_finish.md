# img_upload_finish

面板事件：合并上传分块，请求 `{id, name, total}`；校验分块完整、非空且不超过 64MB 后生成唯一文件名写入 `database/图床/文件/`，并把记录追加进图库索引，返回 `{status, item}` 或错误响应。
