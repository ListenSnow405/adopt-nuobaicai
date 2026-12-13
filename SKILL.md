---
name: adopt-nuobaicai
description: 预览一诺梦叽「诺白菜」的透明桌宠动画，或使用随包成品在当前用户的 ChatGPT Pets 账号中创建并选用这只宠物。
---

# 领养诺白菜

以本文件所在目录解析 assets/nuobaicai.png 和 assets/preview.webp。PNG 为可直接上传的透明 v2 动画图集，包含九种动作和十六个视线方向。WebP 为展示全部动作的循环预览。仅请求预览时，直接展示 WebP。

用户要领养时，使用当前账号的 Pets 插件。若缺少工具，提示用户启用 Pets，并提供本地预览。显示名使用「诺白菜」，描述使用「一诺的梦叽诺白菜，顶着嫩绿菜叶，噘着小嘴，踩着橙色小脚来陪你。」

1. 展示动态预览。通过 list_pets 分页查看已有宠物。若已有同名同描述的自定义宠物，优先复用。若发现多个匹配项，让用户选择。
2. 创建新宠物时，用 validate_pet_spritesheet 校验 PNG 的绝对路径。发布版 SHA-256 为 4842afcdf5f3bd6f318cbb58c962e1398d8e8ca88df63ff38d39ff4cdaffe245。文件损坏时请用户重新解压原包。
3. 校验返回 valid 为 true 后，把同一文件传给 prepare_pet_upload。用返回的 upload.upload_session_id 调用 create_pet，携带上面的名称和描述。保存返回的 pet.id 作为此次操作的标识。如果创建结果不明，先重新查询列表，确认后再决定是否重试。
4. 用户要求选用或设为当前宠物时，以刚创建或找到的 ID 调用 select_pet。核对返回的 active_pet_id，并用 list_pets 确认其当前状态。只有选择成功后才告知已启用。
