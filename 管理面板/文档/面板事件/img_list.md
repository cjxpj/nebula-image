# img_list

面板事件：按关键词与分页查询图片，请求 `{page?, page_size?, keyword?}`，返回 `{status, items, total, page, page_size, total_pages, prefix, domain}`；`items` 按上传时间倒序，每项带格式化后的 `created_text`。
