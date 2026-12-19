---
栏目: 科技速览
期数: 3
日期: 2026-12-19
时间范围: 12月11日-12月19日
---

# 20261219期【科技速览】

本期 10 条：科学 5 条、开发 5 条，时间范围 12月11日到12月19日。文中标「预印本」的是未经同行评审的稿件，标「公司发布」的数据来自公司自己。

### 1. 超导转变温度到了零下 3 摄氏度

12 月 17 日前后，《自然》连发三篇论文：吉林大学两支团队和中科院物理所与德国马普所的合作团队，在镧-钪-氢三元化合物里观测到超过 270 K（约零下 3℃）的超导转变，一个样品升温时零电阻维持到 287 K，结果在十几个独立样品里重复出来。压力仍有 195~268 吉帕，只能在金刚石压砧里实现。

![La–Sc–H 样品的电阻随温度变化与同步辐射 XRD 谱（吉林大学物理学院供图）](../images/2026-12/1219-01-superconductor.jpg)

来源：[Nature · Evidence for superconductivity above 270 K in pressurized ternary La–Sc–H](https://www.nature.com/articles/s41586-026-11438-y)

### 2. 农田土壤里挖出的新抗生素

加拿大萨斯喀彻温一块农田的土壤样品放了 20 多年，科学家从中分离出一种新抗生素，按产地取名 saskemycin。它卡住细菌核糖体上一个其他抗生素都没瞄准的口袋，阻断蛋白质合成；对结核分枝杆菌的效力比受试的其他候选药物高约 1000 倍。论文 12 月 16 日发表在《自然》。

来源：[Nature · Potent antibiotic that targets tuberculosis-causing bacteria found in farmer’s field](https://www.nature.com/articles/d41586-026-04104-w)

### 3. 欧洲要自己送宇航员上太空

12 月 15 日，欧空局 23 个成员国在罗马开部长级会议，通过决议发展欧洲自主载人航天：从原定用于「门户」等项目的预算里调出 2.6 亿欧元，其中 1 亿用于载人飞船前期研究，1 亿用于机器人探月，6000 万用于猎户座欧洲服务舱。目标 2036 年前后实现欧洲自主载人发射，更大规模的钱留到 2028 年部长会再定。

![欧空局 IMM26 部长级会议合影（ESA 供图）](../images/2026-12/1219-02-esa.jpg)

来源：[ESA · ESA Member States make historic decision for Europe’s future in space exploration](https://www.esa.int/articles/esa-member-states-make-historic-decision-for-europe-s-future-in-space-exploration)

### 4. 《科学》年度十大突破，两项有中国团队

《科学》杂志 12 月 17 日公布 2026 年度十大科学突破。榜首是「数学领域的人工智能革命」，杂志同时指出部分 AI 生成的证明尚未获学界认可。中国团队参与的两项成果入选：北京谱仪Ⅲ确认粒子 X(2370) 是胶球；中国和欧洲团队各自研制出基于钍-229 原子核跃迁的核光钟。

来源：[中国科学院 · 胶球和核光钟研究成果入选《科学》2026年度十大科学突破](https://www.cas.cn/yw/202612/t20261218_5126761.shtml)

### 5. 【趣味位】美国 80 多年来首个新陆生哺乳动物

美国科罗拉多大学博尔德分校在南科罗拉多山区发现一种新的鼩鼱，是 80 多年来美国首次发现新的陆生哺乳动物物种。它体长约 3 英寸，体重不到一枚五分硬币，取名 Miipʉvʉchi shrew，来自犹特语「微小」，是为纪念守护这片土地的犹特人。论文 12 月 14 日发表于《哺乳动物学杂志》。

![Miipʉvʉchi 鼩鼱头骨，旁边是硬币和回形针（科罗拉多大学博尔德分校供图）](../images/2026-12/1219-03-shrew.jpg)

来源：[EurekAlert · Scientists discover first new land mammal from the US in eight decades](https://www.eurekalert.org/news-releases/1156137)

### 6. Anthropic 开源编程语言 Rattle

Anthropic 12 月中旬在 GitHub 开源编程语言 Rattle，Apache 2.0 协议，定位是面向内核、驱动等底层场景的「类 Rust」依赖类型语言。项目附带自研证明助手 AnTT，官方称目标是把调试构建速度做到 Rust 的 10 倍。仓库写明是研究预览：不维护、不接受外部贡献、未做安全审计。

来源：[GitHub · anthropics/rattle](https://github.com/anthropics/rattle)

### 7. systemd 263：第一个带 Rust 代码的稳定版

systemd 263 于 12 月 17 日发布，是第一个带 Rust 代码的稳定版：新增的 systemd-keyring-setup 服务用 Rust 写成，负责在启动早期把证书装进内核密钥环，编译时要加 -Drust= 选项才启用，核心代码仍以 C 为主。

来源：[GitHub · systemd v263 Release](https://github.com/systemd/systemd/releases/tag/v263)

### 8. DeepSeek 更新 V4.1-Flash，权重用 MIT 协议

DeepSeek 12 月 14 日发布 V4.1-Flash-1214，网页、App、API 同步切换，权重以 MIT 协议在 Hugging Face 和魔搭开源。训练同时用了英伟达 GPU 和华为昇腾 950DT 芯片；官方数据显示 Terminal-Bench 从 39.2 升到 61.1，OSWorld V2.1 得 83.3 分。

来源：[DeepSeek API Docs · DeepSeek V4.1 Flash 进阶更新](https://api-docs.deepseek.com/news/news261214/)

### 9. ESPHome 2026.12.0 把默认框架升到 ESP-IDF 6

ESPHome 2026.12.0 于 12 月 16 日发布。这个版本把 ESP32 的默认构建框架切到 ESP-IDF 6.1.1 和 Arduino 4.0.0，ESP8266 固件体积更小、可用内存更多，并新增 CANopen 和 CAN FD 总线协议支持。用 ESP32 做智能家居的玩家升级前要检查自定义组件是否兼容新框架。

来源：[ESPHome · ESPHome 2026.12.0: ESP-IDF 6 by default and leaner ESP8266 builds](https://esphome.io/blog/2026/12/16/esphome-2026-12/)

### 10. Perplexity 开放 Hydra 1 Flash 权重

Perplexity 12 月 16 日开放 Hydra 1 Flash 模型权重，MIT 协议：3210 亿参数的混合专家模型，基于智谱 GLM-5.3-Flash 用强化学习后训练，面向单智能体和多智能体协作的网页研究。配套的 Hydra 工具以 Apache 2.0 开源，官方称它在 Vals AI 法律研究基准上得分 55.77%。

来源：[Hugging Face · perplexity-ai/hydra-1-flash](https://huggingface.co/perplexity-ai/hydra-1-flash)

---

本周提问：如果超导能用上 200 吉帕的高压，你觉得第一个会落地的场景是什么？
