# MIGRATION.md — llama.cpp 官方新版补丁迁移手册（key-sh fork 专用）

> 版本：v1.3（2026-12-31 按"新窗口能否精准执行"逐行复核修订，HANDOFF v8.6.13；v1.2 2026-12-30 勘误；v1.1 2026-11-05 增补 §9 首条消息模板；初版 v1.0 2026-10-21，基于 HANDOFF v8.6 时代，旧基座=上游 b10660 + qr0n fork）
> 用途：升级到 llama.cpp 官方最新版时，把本 fork 全部补丁/源码编辑迁移过去。
> 用法：新开窗口，把本手册全文 + 最新 HANDOFF.md 贴入，按 §1→§7 顺序执行；新窗口首条消息模板见 §9。
> 说明：本文档中的 ``` 围栏即普通 Markdown 代码围栏，直接照抄。

## 0. 总则（动手前必读）

1. 两大硬约束：**CUDA 12.x**（CUDA 13 已移除 Pascal，勿升）；目标架构 **sm_60（GP100）**。构建前检查上游是否已强制 CUDA 13。
2. 三原则：**先考古后动手**（任何断言必须基于当轮真实命令输出，勿凭记忆）；**每批一 commit**（bisect 事故保险）；**预注册先行**（每步先写预期带，落带外先怀疑口径再怀疑系统）。
3. 耦合分档（HANDOFF §11.8.1）：A 档=env/参数/fork 独有文件；B 档=碰核心，四边界（key-sh 锚注 + 独立 commit + HANDOFF 登记改动面 + verify-source.sh 可推导）全满足。
4. 所有迁移重放一律加锚注：`// key-sh: <来源commit> <一句话作用>`（文件头或改动行邻位）。
5. 迁移成功的定义 = §5 八门全过 + 基线锚四档全部复现或漂移可解释。**位级正确性优先于速度。**
6. 迁移拓扑（v1.3）：在 D:\p100-llama-cpp 内 git checkout -b migrate-v<新版本>（自 p100-gp100-fp32 当前 tip），用官方新克隆（临时目录，全历史、勿 --depth 浅克隆）的内容整体替换 llama.cpp\ 子树：robocopy <官方克隆目录> D:\p100-llama-cpp\llama.cpp /MIR /XD .git build（排除 .git 防嵌套仓库、认账⑰；/MIR 清掉 fork 独有文件是意图，批 1 从历史取回），首个 commit = 纯净新基座，消息 "mig-base: upstream vX"，此后按 §3 逐批追加。官方克隆只作拷贝源与对比参照，不在其中提交。原仓库内迁移时批 0 为空操作（根目录文件未被替换），跳过并在 HANDOFF 注明。动手前两件：① git -C D:\p100-llama-cpp bundle create D:\p100-export\p100-pre-mig.bundle --all；② 首次重建之前把 build\bin\Release\ 整目录复制到非易失区 D:\p100-bin-old\<旧tip>\——这是门 3/门 5 的 OLD 臂与回退保险。归档分支 archive/22-decode-slotpool、p16-fusion 不动。收官时 git checkout p100-gp100-fp32 后 git merge --ff-only migrate-v<新版本> 再 push。

## 1. 迁移前资产盘点（在旧基线上执行，产出权威清单）

### 1.1 自举命令（生成逐文件改动清单，勿凭本手册§2参考表断言；先 mkdir D:\p100-mig——迁移期全部产物落此目录，D:\temp 易失）
```
git -C D:\p100-llama-cpp --no-pager log --oneline
git -C D:\p100-llama-cpp --no-pager log --stat > D:\p100-mig\mig_commit_stat.txt
git -C D:\p100-llama-cpp ls-remote myfork
findstr /i "GGML_ LLAMA_ CMAKE_CUDA CMAKE_BUILD_TYPE CMAKE_GENERATOR CMAKE_HOME_DIRECTORY" D:\p100-llama-cpp\llama.cpp\build\CMakeCache.txt > D:\p100-mig\cmake_flags.txt
```
从 log --stat 输出整理出四类资产清单（写入 D:\p100-mig\mig_assets.md）：
- **A 类 · patches 文件**：patches\0001-0012（git am 重放候选）
- **B 类 · 分支内源码编辑**：3d19fc4 / 32b9763 / 6fb569d / 5216f92 / FA-GEMM fp32 默认 / wave1 三件（手工重放）
- **C 类 · fork 独有文件**：直接拷贝（如 mmvq-gp100.cu/.cuh 等，以 log --stat 为准）
- **D 类 · 文档/工具/数据**：README 专节、HANDOFF、golden.ps1、mtp_test.ps1、kld_corpus.txt、verify-source.sh、bench/sweep.cu（直接拷贝）

### 1.2 verify-source.sh 自检（迁移前的基线清洁证明）
```
bash tools/verify-source.sh   # 证明 llama.cpp\ == 上游 b10660 + patches\，迁移后用同法对新基座重新证明
```

### 1.3 旧基线锚定（迁移后对照组；全部数字须在迁移前最后一次确认）
- 基线锚四档（GRAPH_FORCE=1，warm；HANDOFF §10.8/§12.3）：创作 36.70（终锚，带 [36.0,37.2]；v1.0 的 36.75 为收官前口径）/ 贪心(MTP n3) 44.75（噪声带 44.30-44.83）/ 省电 41.94 / MoE 84.66
- golden 双口径位级锚（门 3 的主锚，HANDOFF §12.3/§12.8）：创作档（G:\ UD-Q8_K_XL，创作采样全参数）+256tok → 9d1f91a6；贪心档（I:\ MTP-Q8_0 + spec n3）+256tok → 81c353a5；均 prompt_n=35（本基座渲染）。生成口径=server 启动参数×脚本参数×提示词三元组（认账 151），迁移日先在 OLD 二进制上重放一次核实（现场重建法，HANDOFF §7.3；tools\golden.ps1，贪心=默认、创作=-Mode creative，256tok 走 -NPred、默认值以脚本为准，HANDOFF §9.4-4）。

- golden 四哈希（tools/reference/g_hash_old_r.txt）：G1 ee213b33 / G2′ 373ec40b / G3a 47aeb7a7 / G3b 8772366b——旧 rig 口径，跨代只作软参考（HANDOFF §12.3，认账 74/151），不作绝对门。
- KLD truth base 存在性检查（f32 KV / -fa off / ctx512 / chunks16 语料基座，data/kld_corpus.txt 已入库）

## 2. 上游版本评估（选定目标版本后、动手前）

### 2.1 冲突面预测
```
git -C D:\p100-llama-cpp fetch origin        # origin=上游 qr0n 源；官方新版另克隆到临时目录对比
git -C <官方新版目录> --no-pager diff --name-only b10660..<新版本tag> -- <A/B 类文件，以上游根相对路径逐个列出，如 ggml/src/ggml-cuda/mmvq.cuh>   # 结果三类归档到 D:\p100-mig\mig_conflict.md
```
三类结论：**文件被上游大改**=语义冲突高危（§3 批 3/4 处理）；**仅行号漂移**=git am -3 可自动；**文件已不存在**=上游重构，需语义迁移+重定位。

### 2.2 Pascal 兼容性审查（逐项 grep 新版源码；PowerShell 执行——HANDOFF §9.8.3/认账 117：UTF-8 检索不用 findstr；宏名先 dump 再 grep，认账 147）
```
$u='<官方新版目录>\ggml\src\ggml-cuda'
Get-ChildItem $u -Recurse -Include *.cu,*.cuh,*.cpp,*.h | Select-String -Pattern 'dp4a','__hfma2','half2','bf16','nv_bfloat16','mma','async_copy','cluster' -SimpleMatch | Group-Object Filename | Sort-Object Count -Descending | Select-Object Count,Name
Select-String -Path "$u\common.cuh" -Pattern 'define GGML_CUDA' -Encoding UTF8
```
判据：量化内核是否仍按"int8 便宜 fp16 贵"的反 GP100 假设构建（是→0007/0008/0002 仍有价值）；新增路径是否有 Volta+ 硬性依赖（不影响 sm_60 分支则放过）。

### 2.3 新特性甄别（只取对本 rig 有价值的）
- **#29466 durable fix 是否已合入** → 已合入则解锁 archive/22 重启评估（+1~3% 条件性）
- 新量化格式 / graph 管线改进 / FA 重写 → 逐个评估，默认不追新（本项目已收官转维护，只取必要）

## 3. 迁移执行（五批，从零风险到高风险，每批一 commit）

### 批 0 · D 类直接拷贝（零风险）
tools\、data\kld_corpus.txt、bench\、HANDOFF.md、MIGRATION.md 本身。commit: "mig-0: docs/tools/data carry-over"。

### 批 1 · C 类 fork 独有文件拷贝
从旧树拷贝（或 git checkout <旧tip> -- llama.cpp/<路径>）→ 全部过 key-sh 锚注（文件头注明来源 commit 与原作用）。API 波及检查统一放在批 3 之后：这些文件进入构建靠的是批 2/3 带来的 CMake/源码引用（以 log --stat 为准），批 1 之后的构建既不要求绿也不能证伪（认账 125）。commit: "mig-1: fork-only files"。

### 批 2 · A 类 patches git am 重放（0001→0002→0005→0007→0008→0009；0010 是否在 patches\ 且已应用，以 §1.1 log --stat / verify-source.sh 定夺——若在，按编号在 0009 后重放，批 4 的"0010+fp32 默认"以它为前提）
```
git -C D:\p100-llama-cpp am -3 --keep --directory=llama.cpp D:\p100-llama-cpp\patches\0001-xxx.patch # 逐个；--directory 必带（雷区 11）；应用后 git -C D:\p100-llama-cpp --no-pager show --stat HEAD 与原补丁对账
git -C D:\p100-llama-cpp am --show-current-patch-diff # 冲突时查看
git -C D:\p100-llama-cpp am --abort # 失败退出
```
动第一件前先看路径前缀：git -C D:\p100-llama-cpp apply --stat D:\p100-llama-cpp\patches\0001-xxx.patch —— a/ggml/src/... → 以上游根为基准，am 必带 --directory=llama.cpp；a/llama.cpp/ggml/... → 已含前缀，不带。
冲突规则：先 @@ 普查或 git apply --reject（认账 54：同文件首败即中止后续 hunk 检测，勿信"只有 1 hunk 失败"）；语义冲突（上下文行变义）不得机械强合，转批 4 手工流程。**0011/0012 不迁移**（参考未应用；0012 已在 main 分支由 PR #1 处理）。

### 批 3 · allreduce.cu 族（同文件五补丁，顺序敏感）
0003（Pascal 解禁）→ 0004（拷贝重叠）→ 0006（N 设备）→ 32b9763（P2P staging）→ 6fb569d（默认 0）。
若上游重写了 allreduce/comm 接口（搜 ggml_backend_comm_allreduce_tensor 与 graph 捕获边界），全部转手工语义迁移——本族是 B 档核心，锚注+HANDOFF 登记必须完整。**P19 教训照旧**：AR 不入图（cudaGraphLaunch floor ~25µs 与节点数无关的设计决策勿被上游"图内 AR"新代码诱惑推翻，除非上游已量化证明反向）。

### 批 4 · B 类分支内源码编辑手工重放
| 项 | 来源 commit/位置 | 要点 |
|---|---|---|
| GRAPH_FORCE 三行 | 3d19fc4（ggml-cuda.cu +3/−1） | 上游 graph 门若已改写需重新定位插入点；行为学验证=速度差 |
| #25593 carveout | 5216f92（common.cuh:311 单行 && cc != 600） | 上游若改 FAST_FP16_AVAILABLE 结构→重新定位；目的=保 0007 收益+修毒化，KLD 复证 |
| FA-GEMM fp32 默认 + ALGO4 移除 + PREC 逃生门 | fattn-gemm.cu（分支内编辑） | **上游若重写 FA→先跑 NaN 触发统计（3,866/7,695-tok prompt）**，确认新版自身无毒化再决定是否保留本编辑 |
| mmvq-gp100 GLU 守卫 | fork 独有文件 | 随批 1 拷贝，API 对齐 |
| wave1 三件套 | f5aadb6(#11) / 164a88e(#13,+178,−5) / d59c2f8(#21) | host 侧 sampler/sched，上游重构高发区→大概率语义移植；先 @@ 普查定深浅 |
每项独立 commit，锚注 `// key-sh: 来源commit`。commit: "mig-4: source-edit replays (one commit each)"。

## 4. 构建纪律

```
cmd /c "taskkill /f /im llama-server.exe & ping -n 6 127.0.0.1 >nul"   # 重建前必做（LNK1104 写锁）
cmake -S D:\p100-llama-cpp\llama.cpp -B D:\p100-llama-cpp\llama.cpp\build -G "<cmake_flags.txt 的 CMAKE_GENERATOR 值>" -A <CMAKE_GENERATOR_PLATFORM 值；缓存无此项则省略整个 -A> -D<GGML_*/LLAMA_*/CMAKE_CUDA* 旗标逐个回填>   # 新基座首次构建必做；先删旧 build\（须在 §0-6 封存之后；旧缓存指向旧树结构；旗标 dump 已在 §1.1 做）
cmake --build D:\p100-llama-cpp\llama.cpp\build --config Release --parallel 36
```
- CUDA 12.x + sm_60；LLAMA_UI_GZIP 警告无害；箭头行≠写入（认账 125：增量检查可被污染 mtime 短路，可疑时先删再链）。
- 启动旗标迁移检查：上游已删 --no-mmap（PR #28334 线）→ 换 --load-mode none 并实测装载时长（29G 应 ≈19-20s；显著变慢=值名不符，以 --help 为准）。

## 5. 验证八门（全过才算迁移成功）

| 门 | 内容 | 预注册判据 |
|---|---|---|
| 0 构建绿 | Release 全量编译 | exit=0 |
| 1 身份链 | DLL 尺寸+mtime 新链；--version 不可判身份（认账 91/128） | 链条完整、四 DLL 齐 |
| 2 内核级 | test-backend-ops test -b CUDA0 -o MUL_MAT,MUL_MAT_ID | 参考 1855 通过 0 失败 |
| 3 golden 位级 | 主锚=双口径 9d1f91a6（创作）/81c353a5（贪心），256tok，§1.3 生成口径；OLD 臂（§0-6 封存件）与 NEW 臂同 session 现场成对生成（HANDOFF §7.3）；辅=G1/G2′/G3a/G3b 四哈希 | prompt_n=35 且 md5 位等=过。prompt_n≠35=模板/tokenizer 渲染漂移，跨基座位级不可比 → 位级门降为门 4 主判 + 单批 bisect，登记合法口径切换（HANDOFF §2.3 回归门：算术改变的 MD5 变化须登记为合法口径切换）。prompt_n=35 而 md5 异 → 首散点分析（HANDOFF §9.3：单点分歧后汇合=合法 shape-effect 同族；持续漂移=可疑）+ 门 4 定性 + 单批 bisect |
| 4 KLD 面板 | 16 分块对账（语料 data/kld_corpus.txt；truth25593.bin 2.03GB 在仓库根 data\，gitignore、不入 git，§1.3 查存在性）；数值敏感批次必修。truth 是旧构建产物：迁移后二进制先按同参考配置（f32 KV / -fa off / ctx512 / chunks16）重建 new-truth；old-truth 对 new-truth 的 KLD 量化上游自身漂移；默认配置对 new-truth 的比值=补丁位级判据（参照 HANDOFF §3.8 NEW 臂 Max KLD 0.000055 量级）。重建模板=commit de26e65/2ce560c 注记，脚本以 tools/README.md 为准 | 双臂比值，阈值沿用 HANDOFF §3.8；old→new truth 漂移量级作为门 3/门 5 的解读依据 |
| 5 冷机 ABBA | A 臂=§0-6 封存的旧二进制整目录（独立目录启动，勿与 build\ 混放），B 臂=新构建。每臂：env 回显仅 GRAPH_FORCE（认账 94/P21）+ 对应档启动命令=HANDOFF §1.1 三档+MoE（或生产 bat，口径须与锚一致）+ 活性三件套 tasklist/netstat/health（认账 72）+ ping -n 121 冷却 + 新实例；单发差 <2% 不可判（认账 119） | 创作/贪心/省电/MoE 全部落带或漂移可解释（绝对值可漂，成对差为准） |
| 6 稳定性 | #29466 二请求回归 + P2 门（parallel 2 双槽） | 零 assert 零崩 |
| 7 功能活性 | GRAPH_FORCE=1 vs 0 成对速度差（≈+15%）；env 回显仅 GRAPH_FORCE（七件套其余六项不得在位，认账 94/P21） | 活性实证（速度差=唯一 oracle，计数器作废） |
失败处理：落带外→单批 bisect（每批一 commit 的意义所在）→ 命中批内逐 hunk 复审 → 修复后重走门 0-7。

## 6. 已知迁移雷区（预注册，逐条核对）

1. **fattn-gemm.cu 被上游重写**（FA 换代高概率）：0010+fp32 默认整套需重审，NaN 修复存活性必须实测复证，不得假设上游已修。
2. **allreduce.cu 接口变更**：0003/0004/0006/32b9763/6fb569d 五件语义迁移；One-shot 设计（vLLM custom_all_reduce 同族）仍是最优，勿倒退。
3. **common.cuh 三道门重构**（:261 宏门/:305 编译门/:311 硬件门）：5216f92 单行收窄需重新定位；改错门=杀 0007 的 2.03×（v7→v8 教训）。
4. **wave1 host 三件**：上游 sampler/sched/graph-slot 同域改动频繁（#22/#24549/#29466 家族），语义移植概率最高，预留最大工作量。
5. **--no-mmap 弃用**：全部 bat/文档换 --load-mode none。
6. **CUDA 版本**：上游若强制 CUDA 13 → 停在该版本前的最后一个 release（Pascal 硬约束优先于追新）。
7. **新 op/新模型结构**（GDN 演进、qwen3.9 等）：0009/gated_delta_net 折叠需同步审计。
8. **树态改变后侦察命令换形式**（认账 148）：新 commit 后用 git show <hash> 而非 git diff。
9. **计数器铁律**：任何 acceptance/graphs-reused 计数器≠证据，判决只认速度成对差+MD5/KLD。
10. **D:\temp 易失**：迁移期全部产物直接落 D:\p100-mig（§1.1），旧二进制等大件落 D:\p100-bin-old（§0-6）。
11. **本仓库根≠上游根**：qr0n 式补丁（路径相对上游根，如 ggml/src/...）必须从仓库根以 git apply/am --directory=llama.cpp 应用；从 llama.cpp 子目录 cwd 调用=静默跳过（Skipped patch，假 rc=0）。rc=0≠已应用，一律 -v + 前后文件哈希双验（HANDOFF 认账 157/158/160）。
12. **旗标面漂移**：新上游可能改名/删除/改义本 fork 依赖的启动旗标（--spec-type draft-mtp / --spec-draft-n-max / --fit / --jinja / --dry-* / --cache-type-k|v / -sm tensor / -fa on 等）。帮助行缺席≠旗标不存在（认账 129），存在性以直接旗标探针为准；批 4 后逐旗标核对全部生产 bat 与 HANDOFF §1.1 命令，门 7 前完成。

## 7. 收官落账

1. verify-source.sh 对新基座重新推导并 diff 通过（证明树=新版上游+本 fork 补丁，别无他物）。
2. README 树状态段更新（b10660→新基座 hash）+ 各专节数字标注"迁移后复测值"。
3. HANDOFF 终版：迁移档案章（八门结果+漂移说明+commit 链）+ 维护模式声明。
4. 旧基线封存：`git tag old-base-b10660` + 提示用户把 bin_old 与 golden 基准文件移出易失区另行备份。
5. push myfork（永远 myfork，勿 origin）。

## 8. 快速命令卡（逐字可贴级，按需展开）

```
:: 盘点
git -C D:\p100-llama-cpp --no-pager log --oneline
git -C D:\p100-llama-cpp --no-pager log --stat > D:\p100-mig\mig_commit_stat.txt
:: 重放
git -C D:\p100-llama-cpp am -3 --keep --directory=llama.cpp D:\p100-llama-cpp\patches\000X-xxx.patch   # 分支内提交导出的补丁已含 llama.cpp/ 前缀，不得再加 --directory（批 3）
git -C D:\p100-llama-cpp am --abort
git -C D:\p100-llama-cpp apply --check --3way --directory=llama.cpp D:\p100-llama-cpp\patches\000X-xxx.patch # 预检；同上，分支内导出补丁不加 --directory
:: 构建（重建前必 taskkill+ping 6）
cmd /c "taskkill /f /im llama-server.exe & ping -n 6 127.0.0.1 >nul"
cmake --build D:\p100-llama-cpp\llama.cpp\build --config Release --parallel 36
:: 验证
cmd /c "D:\p100-llama-cpp\llama.cpp\build\bin\Release\test-backend-ops.exe test -b CUDA0 -o MUL_MAT,MUL_MAT_ID > D:\p100-mig\mig_tbo.log 2>&1"
powershell -File D:\p100-llama-cpp\tools\golden.ps1 -Tag MIG   # 前置：对应档 server 已起、活性三件套过、env 回显仅 GRAPH_FORCE；脚本内路径先核对（tools/README.md 复用纪律①）
:: 落账（add -A 前先跑 git -C D:\p100-llama-cpp status --short 目检，防卷入意外文件——conns.log 先例，HANDOFF v8.6.9）
git -C D:\p100-llama-cpp add -A
git -C D:\p100-llama-cpp commit -m "mig-N: ..."
git -C D:\p100-llama-cpp push myfork p100-gp100-fp32
```

## 9. 附：新窗口首条消息模板（2026-11-05 增补；模板随手册入库，开窗时从本节复制）
用法：升级日新开聊天窗口，上传 HANDOFF.md / MIGRATION.md / README.zh-CN.md 三件，把下面模板填入版本号与克隆路径后作为首条消息发送。模板不写死 HANDOFF 版本号，以文件内最新增补段为准。
```
这是 llama.cpp P100 fork 的上游升级迁移窗口。附件三份：HANDOFF.md（权威，以文件内最新增补段为准）/ MIGRATION.md（操作规程）/ README.zh-CN.md（技术专节；英文版可 git show HEAD:README.md 读取）。目标：把官方新版 v〈版本号〉（已克隆于〈路径〉）改造为 P100 提速版。请按序：①0.2 协议通读 HANDOFF → ②执行 MIGRATION §1.1 自举盘点，把权威资产清单贴给我确认 → ③§2 冲突面预测 + Pascal 兼容审查 → ④等我确认后才开始批 0。开工前先确认 §0-6 迁移拓扑（新分支名、bundle、旧二进制封存）与门 3/4 的锚与 truth 重建口径。全程遵守：每批一 commit + key-sh 锚注、预注册先行、八门全过才算成功（基线锚以 HANDOFF §12 为准）、勿凭记忆断言文件状态、追加 HANDOFF 段必带防重复守卫、git 输出必加 --no-pager、长脚本一律存 .ps1 执行（HANDOFF 认账 171）、UTF-8 文件检索不用 findstr（认账 117）。
```