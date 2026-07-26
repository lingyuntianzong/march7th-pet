# 三月七 Codex v2 宠物

`spritesheet.webp` 为 1536×2288 的 8×11 图集，使用 Codex `spriteVersionNumber: 2` 合约。

标准行：idle、running-right、running-left、waving、jumping、failed、waiting、running、review；后两行是 16 个视线方向。原始素材与完整 QA 位于 `../march7th-pet-run/`。

## 安装

1. 下载或克隆本仓库。
2. 将完整的 `march7th-pet` 文件夹移动到 Windows 的 Codex 自定义宠物目录：

   ```text
   C:\Users\Administrator\.codex\pets\march7th
   ```

   目录内必须直接包含 `pet.json` 与 `spritesheet.webp`，不要多嵌套一层文件夹。
3. 重启或刷新 Codex；随后即可在宠物列表中发现并使用“三月七”。

新增表情需要重新生成对应完整动画行，并重新运行完整 v2 验证；不可把单张表情直接拼入图集。
