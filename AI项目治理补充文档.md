# 初始化脚本
```js
#!/usr/bin/env node
// scripts/init-context.mjs
// 用法: node scripts/init-context.mjs [--root docs] [--mode Discovery]

import { mkdir, writeFile, access } from 'node:fs/promises';
import { join, resolve } from 'node:path';

const args = process.argv.slice(2);
const getArg = (name, fallback) => {
  const i = args.indexOf(`--${name}`);
  return i !== -1 && args[i + 1] ? args[i + 1] : fallback;
};

const ROOT = resolve(process.cwd(), getArg('root', 'docs'));
const MODE = getArg('mode', 'Discovery');
const TODAY = new Date().toISOString().slice(0, 10);

const dirs = [
  '00-governance/rules',
  '01-design',
  '02-plans/templates',
  '02-plans/done',
];

const files = {
  '00-governance/constitution.md': `# 项目宪法

## 定位
（一句话说明项目是什么、为谁解决什么问题）

## 北极星
（可判定的最终目标）

## 禁止清单
- （明确不做什么，防止过度设计）

## 假设
- （当前依赖但未验证的前提）
`,

  '00-governance/rules/link-format.md': `# 引用格式规范

- 包内引用使用相对路径，禁止 ../ 与 file:///
- 禁止 emoji、可点击 markdown 链接
- 外部章节号引用前确认目标存在
`,

  '00-governance/rules/anti-hallucination.md': `# 反幻觉守则

- 路径、文件、接口必须来自本次实际读取结果
- 负断言（"无 X"）必须对照本次 LS/读文件
- 拿不准写「待定」，禁止编造
`,

  '00-governance/rules/task-workflow.md': `# 任务生命周期工作流

## 两阶段硬门槛

### 阶段一：结构化
- Status 初始为「待审批」
- 输出 Goal / Spec / Plan，Spec 必须含「不做清单」
- 硬门槛①：必须获得人工批准（Status → 已批准）才能进入阶段二

### 阶段二：实现
- 前置条件：Status = 已批准 或 进行中
- 约束：改动前先跑通现有测试；不得删除旧测试；新增代码须有对应测试；完结前全量测试通过
- 硬门槛②：全量测试通过后，Status → 已完成，移入 done/

## 回退触发条件（满足任一即触发）
1. 用户明确要求改需求 / 改方案 / 重新评估
2. 实现中发现 Spec 与现有架构不兼容（AI 须主动报告）
3. 验收条件在执行前被判定不可验证（AI 须主动报告）

触发后：补「变更记录」→ 重新过硬门槛①→ 继续推进
`,

  '01-design/vision.md': `# 愿景

## 定位
## 北极星
## 禁止清单
## 假设
`,

  '01-design/architecture.md': `# 架构

## 技术栈
## 包边界
## 仓库结构概要
## 关键决策
`,

  '01-design/user-story-map.md': `# 用户故事地图

## 角色
## 主旅程
`,

  '02-plans/roadmap.md': `# 路线图

## 节奏
（phase / quarter / month / week / free）

## 优先级
- （待填充）
`,

  '02-plans/current-sprint.md': `# 当前冲刺

## Active Mode：${MODE}

## 当前任务
- （待填充）
`,

  '02-plans/backlog.md': `# 待办池

（仅有真实待评估 / 否决项时写实质内容）
`,

  '02-plans/templates/task-template.md': `# task-YYYY-MM-DD-NNN-<slug>

## Status：待审批

## Goal（目标）
- 一句话可判定完成的目标描述

## Spec（规格）
- 背景：
- 目标：
- 改动点：
- 验收条件：
- 不做清单：

## Plan（实现计划）
- 改动定位（先读源码后填）：
- 依赖排序：
- 风险自查：

## Implementation（实现记录）
- 实际改动：
- 测试结果：

## 变更记录
- （每次回退或调整的记录）
`,
};

const AGENTS_MD = `# 项目治理入口

本项目的治理资产位于 \`${getArg('root', 'docs')}/\` 目录。
接手会话时，请先读取以下文件并按顺序加载：

1. \`${getArg('root', 'docs')}/00-governance/constitution.md\` - 项目定位与硬约束
2. \`${getArg('root', 'docs')}/00-governance/rules/task-workflow.md\` - 任务生命周期工作流
3. \`${getArg('root', 'docs')}/01-design/architecture.md\` - 技术架构
4. \`${getArg('root', 'docs')}/02-plans/current-sprint.md\` - 当前冲刺与 Active Mode

任务卡位于 \`${getArg('root', 'docs')}/02-plans/\` 下，执行任务前必须先读对应任务卡的 Status。
`;

async function exists(p) {
  try { await access(p); return true; } catch { return false; }
}

async function main() {
  if (await exists(ROOT)) {
    console.error(`✗ 目标目录已存在：${ROOT}`);
    console.error('  为避免覆盖，请先手动确认或删除后重试。');
    process.exit(1);
  }

  for (const d of dirs) {
    await mkdir(join(ROOT, d), { recursive: true });
  }

  for (const [rel, content] of Object.entries(files)) {
    await writeFile(join(ROOT, rel), content, 'utf8');
  }

  const agentsPath = resolve(process.cwd(), 'AGENTS.md');
  if (await exists(agentsPath)) {
    console.log('⚠ AGENTS.md 已存在，未覆盖。请手动确认入口指针。');
  } else {
    await writeFile(agentsPath, AGENTS_MD, 'utf8');
  }

  console.log(`✓ 治理骨架已生成：${ROOT}`);
  console.log(`✓ Active Mode: ${MODE}`);
  console.log(`✓ 入口文件：AGENTS.md`);
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```
