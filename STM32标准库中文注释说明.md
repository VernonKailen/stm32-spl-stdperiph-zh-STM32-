# STM32F4xx 标准库中文注释说明

## 一、对应压缩包

| 项目 | 内容 |
|---|---|
| 压缩包 | `STM32F4xx_DSP_StdPeriph_Lib_V1.9.0.zip`（约 77.18 MB） |
| 官方基线 | ST `STM32F4xx_DSP_StdPeriph_Lib_V1.9.0` |
| 解压后顶层目录 | `STM32F4xx_DSP_StdPeriph_Lib_V1.9.0/` |
| 翻译来源 | DeepSeek、智谱、KIMI、豆包等模型翻译结果整合，质量不齐，经简单人工拼接，可能有错漏，敬请见谅 |

本说明对应压缩包内「标准库核心」144 个源文件的中文注释版本；`DSP_Lib`、`Examples`、`Utilities`、`Documentation` 等目录保持官方原样。

## 二、翻译范围

`STM32F4xx_DSP_StdPeriph_Lib_V1.9.0` 中「标准库核心」的 **144 个源文件**，全部 `.c` / `.h` / `.s`：

| 目录 | 内容 | 文件数 |
|---|---|---|
| `Libraries\STM32F4xx_StdPeriph_Driver` | 外设驱动库 `inc` + `src`（GPIO/RCC/USART/TIM/SPI/I2C/ADC/DMA/FLASH/PWR/CAN/USB… 及 misc） | 81 |
| `Libraries\CMSIS\Device\ST\STM32F4xx` | `stm32f4xx.h`、`system_stm32f4xx.c/h`，以及 **启动文件** 11 个器件系列 × 5 种工具链（arm / gcc_ride7 / iar / SW4STM32 / TrueSTUDIO）共 56 个 `startup_*.s` | 57 |
| `Project\STM32F4xx_StdPeriph_Templates` | 模板工程 `main.c`、`main.h`、`stm32f4xx_it.c/h`、`stm32f4xx_conf.h`、`system_stm32f4xx.c` | 6 |

未包含（按约定范围）：`DSP_Lib`、`Examples`、`Utilities`、`Documentation` 等目录。

## 三、翻译体量

- 注释块（含行尾注释）实例：**22,141** 处
- 注释文本行（实例）：**48,306** 行
- 去重后的独立注释单元：**10,098** 个（**34,595** 行），译一次、复用到所有出现位置
- 实际回填替换：**33,105** 处

## 四、处理原则

1. **只改注释，不动代码。** 回填脚本以备份为基准、按字符区间替换注释文本，行数严格一一对应。
   已用「剥离全部注释后逐字符比对」的方式校验 144 个文件：**非注释内容与原文完全一致（0 处差异）**。
2. **保留原样的内容**：
   - Doxygen 指令：`@file` `@author` `@brief` `@param` `@retval` `@note` `@warning` `@attention` `@defgroup` `@addtogroup` `@verbatim` `@arg` `@{` `@}` 等；
   - `@defgroup` / `@addtogroup` 后面的**组名标识符**（如 `RCC_Exported_Constants`）—— 它是 Doxygen 的引用 ID，翻译会导致交叉引用失效；
   - 代码标识符、宏、寄存器名、位域名、函数名、文件名、器件型号（`GPIO_Init`、`RCC_AHB1Periph_GPIOA`、`STM32F407xx`、`ADC_FLAG_EOC`…）；
   - 版本号、日期、地址与位号、ASCII 装饰线（`=====`、`-----`、`*****`）、制表排版；
   - 版权声明段落（Copyright / All rights reserved / licensed under … AS-IS）；
   - 被注释掉的代码（如 `/*#define OB_RDP_Level_2 …*/`）与纯器件型号清单。
3. 表格类注释（`SYSCLK(Hz) | 168000000`）只译左侧字段，竖线及右侧数值列原位保留并尽量对齐。

## 五、文件编码与 Keil MDK 使用

- 全部为 **UTF-8（无 BOM）**，换行符与原文件保持一致（原为 CRLF 的仍是 CRLF）。
- 原库中有 4 个文件（`stm32f4xx.h`、`stm32f4xx_qspi.c`、两个 `system_stm32f4xx.c`）含少量 CP1252 字符（`’`、`—`），已随注释一并转为 UTF-8。
- **Keil MDK 提示**：若中文显示为乱码，请在 `Edit → Configuration → Editor → Encoding` 选择 `UTF-8`（MDK5 默认是 ANSI/GB2312）。若工程必须用 GB2312，可整体转码后再使用。

## 六、备份与还原

- 翻译时的原始文件备份（`_orig_backup\`）与中间产物（批处理脚本、批次数据、译文 JSONL，`_work\`）保留在本地工作目录，**未随本压缩包发布**；压缩包内只包含 `STM32F4xx_DSP_StdPeriph_Lib_V1.9.0/` 这一层目录。
- 需要还原官方原始文件时，可从 ST 官网重新获取 `STM32F4xx_DSP_StdPeriph_Lib_V1.9.0` 原包，将对应文件覆盖回去；由于非注释内容与原文完全一致，也可用官方原包与本包做逐字符比对来核验。

## 七、已知取舍

- 少数超长注释块（如 `system_stm32f4xx.c` 的时钟配置表）为保证「行数一一对应、代码零改动」，采用逐行对译，个别中文行可能比英文原行略短，右侧留有空格。
- 启动文件向量表中的行尾注释按原列位置对齐，中文较英文短，右侧空位为正常现象，不影响汇编。
- 翻译结果由多个模型整合而成，术语与措辞可能存在不一致或错漏；如发现影响理解的误译，欢迎对照英文原文核查并反馈。
