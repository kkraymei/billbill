# BillBill

**同一笔消费，微信有付款记录，银行账单也有扣款。BillBill 把两条记录对起来，按你的 Excel 模板只记一笔。**

Import bank and wallet statements, reconcile balances and export a single Excel ledger. Processing runs locally, with optional on-device models for scans and unfamiliar merchants.

[下载 Windows x64 / Download](https://github.com/kkraymei/billbill/releases/tag/v2026.11.03) · [使用说明](billbill/README.md) · [English](#english) · [License](LICENSE)

![示例：银行扣款和钱包小票都记录了同一笔 32 元咖啡消费，匹配后只记一笔。Example of matching a wallet receipt to a bank debit.](docs/overview.svg)

## 从账单到 Excel

| 步骤 | BillBill 如何处理 | 你可以检查什么 |
| --- | --- | --- |
| 导入 | 按内容识别 PDF、Word、Excel、CSV、纯文本和网页表格，支持多工作表及 GBK 文本 | 导出为 `.xls` 的网页表格也可读取。扫描页和图片需要本地视觉模型 |
| 核对余额 | 用上笔余额、收支和本笔余额交叉核对，并检查期初与期末 | 在「余额对不上」里定位异常。缺少余额列的账单单独标为「无法核对」 |
| 合并重复项 | 识别重叠日期范围和微信、支付宝与银行间的同一笔付款，保留明细较全的记录 | 被排除的记录可恢复。金额相同本身不足以判断两笔交易相同 |
| 分类 | 按关键词、商户表和已确认的分类处理，区分本人账户互转和对外转账 | 检查「待确认」记录，手动修改的分类会保留 |
| 导出 | 使用内置模板，或按自定义表头映射列，保留格式与公式 | 导出前核对列映射和异常记录 |

## 第一次使用

1. 在 [发行页](https://github.com/kkraymei/billbill/releases) 下载 Windows x64 的 `.exe` 和对应的 `.sha256` 校验文件。将程序放到可写的独立目录，打开后拖入文件或整个账单文件夹。
2. 在「设置 → 本人账户」补充自己的账号。需要沿用现有账本时，在「设置 → 记账模板」选择 Excel 模板。
3. 先复核余额差异和待确认分类，再点「导出 Excel」。命令行也能直接转换一个文件夹。下面以 v2026.11.03 的发行文件名为例。

```powershell
.\BillBill-windows-x64-0.1.0.exe --convert "ledger.xlsx" ".\statements"
```

**本地数据与模型** · 普通表格可以直接处理。识别陌生商户可配置 GGUF 文字模型，读取扫描页另需视觉模型和配套的 `mmproj`。模型文件需自行提供。金额与日期由程序解析。Windows 默认在程序旁保存 `data/` 和 `templates/`，备份时请一并保管。

## English

Download the Windows x64 executable and matching checksum from [Releases](https://github.com/kkraymei/billbill/releases). Run the app in a writable folder, choose English in the general settings and drop in a folder of statements. Add your own accounts so transfers between them can be separated from spending.

Review balance mismatches and uncategorized merchants before exporting. Statements without balance columns remain unverified. You can restore excluded duplicates and map columns to your existing Excel template while keeping its formatting and formulas.

Text PDFs, Word documents, spreadsheets and text tables work locally. Scanned pages need a separately supplied vision model and projector. See the [implementation and build guide](billbill/README.md#开发) for source builds, tests and the CLI.

## 从源码运行

```powershell
cd billbill
.\start.ps1
```

[解析与分类原理](billbill/README.md) · [构建与测试](billbill/README.md#开发) · [桌面构建流程](.github/workflows/build-desktop.yml)
