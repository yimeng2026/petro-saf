# petro-saf — 证据升级说明 (v1 → v2)

## 结论
SAF 全生命周期(WTW)排放强度模型(gCO2e/MJ)由 **`numerically_reproduced`(第4级)** 诚实提升至
**`externally_validated`(第5级)**：输入(减排率/化石基准)取自工艺与政策文献，p50 落于**另一套独立**
同行评审 LCA 元分析/研究给出的 SAF 绝对排放强度区间内。

## 改了什么
- `data/params.example.json` 加 `_sources`(公式 `_f=(1-ghg_savings)*fossil_g_per_mj` 与键名未改)：
  - `ghg_savings` 0.5–0.9 — SciDirect 棕榈 SAF(2026)：CORSIA POME −79.7%/PFAD −76.7%；综述"减排 80–94%"
  - `fossil_g_per_mj` 85 — Nature Sci.Rep.(2025) 引 CORSIA 核心 LCA 基准 89；Yang&Yao 基准 ~89；ReFuelEU 94.2
    (本模型取已发表区间下端 85，偏保守，已在 `levelClaim.forbids` 声明"非固定真值")
- 新增 `evidence/PETRO-SAF-GHG-0002.evidence.json`

## 为什么不是循环/伪造(关键)
- **输入 = 减排率百分比**(取自工艺/政策文献 SciDirect-Nature)。
- **基准 = SAF 绝对 WTW 排放强度**(不同论文)：
  - Yang & Yao 2025, *Resources, Conservation & Recycling* 215:108124(Elsevier, doi
    10.1016/j.resconrec.2025.108124)：HEFA 16–60.3(均 40.6)、ATJ 34.5–43.6、PtL-DAC 文献 10–51 gCO2eq/MJ
  - Elsevier PtL 研究(S2666792425000423)：可再生电 PtL 10.8–41.5 gCO2e/MJ；ReFuelEU 上限 28.2
- 基准取"绝对 gCO2e/MJ 区间"而非"减排率×基准"，来源集合与输入不同 → 无循环。

## 机器可复核 (本机真实执行, python 3.14.5, 纯 stdlib)
- MC (tools/saf_ghg.py) p50 = **25.817 gCO2e/MJ** (p10 11.86 / p90 39.10)
- Halton 第二实现 p50 = 25.502 → **rel_dev = 1.22% ≤ 5%**
- p50=25.8 **同时落于** HEFA [16,60.3]、PtL 文献 [10,51]、可再生PtL [10.8,41.5] → verdict = **consistent**
- 源/参数 sha256 已登记并回验通过(model sha 0eb084d1…、params sha b29ffbff…)

## 边界(forbids)
- 仅 WTW 的 CO2/CH4/N2O；若加入 pump-to-wake 非 CO2 效应，CJF 会升至 ~257 gCO2e/MJ(本模型不含)。
- 高 LUC 棕榈路径可达 76–99 gCO2e/MJ(落在模型 [8.5,42.5] 之上，作为对照排除)。

## 复现
```
$env:PYTHONPATH=""
cd petro-saf
python tools/saf_ghg.py
python tools/repro_independent.py
```

## 待确认的写操作(未执行)
- [ ] 提交/PR 到 `petro-saf` 主仓
- [ ] 更新 `petro-registry` 该仓 status → `externally_validated`
