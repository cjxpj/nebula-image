# img_delete

面板事件：删除指定图片，请求 `{id}`；加锁更新图库索引并删除磁盘文件，返回 `{status:"ok"}`，编号缺失或未找到时返回 `{status:"error", error}`。
