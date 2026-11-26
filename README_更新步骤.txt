更新说明（同分并列排名）

1. GitHub Pages 仓库 fino-lesepass-web 根目录：用本压缩包 index.html 覆盖同名文件。
2. Supabase Edge Functions → fino-app → Code：用本压缩包 index.ts 覆盖现有 index.ts，点击 Deploy updates。
3. 两处都更新后，刷新网站并检查并列第二名（6分）。

规则：相同分数并列名次，下一名采用竞赛排名（1、1、3）；同名次同等奖品。奖品仍由管理员手动确认。

本次不操作 Supabase 数据库，不调整或删除积分、已有月考成绩、奖品发放记录。
请在确认两端部署前勿进行新的奖品发放操作，以免前后端排名规则不同导致校验失败。
注意：目前 GitHub Pages 是公开测试网页，儿童数据安全审查未完成，不建议正式分享。
