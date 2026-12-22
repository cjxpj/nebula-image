# img_list

面板事件：按关键词与分页查询图片，请求 `{page?, page_size?, keyword?, start_date?, end_date?, min_size?, max_size?}`，返回 `{status, items, total, page, page_size, total_pages, prefix}`；`items` 按上传时间倒序，每项带格式化后的 `created_text`。`start_date` / `end_date` 为 `yyyy-MM-dd`；`min_size` / `max_size` 为字节数，分别按「大于」「小于」严格过滤。
