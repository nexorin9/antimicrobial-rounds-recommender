# 抗菌药学查房降阶梯推荐 Ledger

## 项目背景

抗菌药物管理（AMS）是医院质量管理的重要内容。根据《抗菌药物临床应用指导原则》和 DRG/DIP 控费要求，临床药师需要在查房时为重症感染患者提供降阶梯用药建议。

本工具基于病区药敏数据（WHONET 格式）和抗菌药物降阶梯规则库，使用**约束满足问题（CSP）求解器**生成查房推荐清单。系统枚举当前可用的一线药物中哪些因耐药应降为二线，输出 Ledger 供临床药师查房使用。

**核心特点**：
- 纯 CSP 规则引擎，**无 LLM 幻觉风险**
- 支持 WHONET 格式药敏数据导入
- 可配置病区耐药率阈值
- CLI 和 Web 双模式

## 技术架构

- **CSP 求解器**：python-constraint
- **数据处理**：pandas
- **CLI**：Click
- **Web**：Flask + Bootstrap5

## 目录结构

```
antimicrobial-rounds-recommender/
├── data/                  # WHONET 数据文件
├── src/                   # 源代码
│   ├── antibiotics.py      # 抗菌药物规则库
│   ├── ward_config.py      # 病区配置
│   ├── csp_solver.py       # CSP 求解器
│   ├── models.py           # 数据模型
│   ├── whonet_reader.py     # WHONET 数据读取
│   ├── recommendation_engine.py  # 推荐引擎
│   ├── ledger.py           # Ledger 输出
│   ├── cli.py              # CLI 入口
│   ├── app.py              # Web 入口
│   └── __main__.py         # 主入口
├── templates/             # Web 模板
├── requirements.txt
└── README.md
```

## 使用方法

### 安装依赖

```bash
pip install -r requirements.txt
```

### 生成模拟数据

```bash
python data/generate_mock_whonet.py
```

### CLI 模式

```bash
# 查看病区推荐 Ledger
python -m src.cli ledger --ward ICU

# 生成患者降阶梯推荐
python -m src.cli recommend --patient-id P001 --ward ICU

# 导出 Ledger 到 CSV
python -m src.cli ledger --output ledger.csv --format csv
```

### Web 模式

```bash
python -m src --mode web
# 访问 http://127.0.0.1:5000/
```

## WHONET 数据格式

| 字段 | 说明 |
|------|------|
| Ward_ID | 病区编码 |
| Bacteria | 菌种名称 |
| Antibiotic | 抗菌药物 |
| S/I/R | 敏感/中介/耐药 |
| Date | 培养日期 |

## Ledger 输出格式

Ledger 清单包含：
- 患者 ID
- 菌种
- 推荐药物（及依据）
- 不推荐药物（及原因）
- 建议操作

## 适用场景

- 临床药师查房降阶梯用药参考
- ICU/呼吸科/普外科等病区药敏管理
- 抗菌药物AMS管控数据支持

---

## 支持作者

如果您觉得这个项目对您有帮助，欢迎打赏支持！
Wechat:gdgdmp
![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| 币种 | 地址 |
|------|------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |