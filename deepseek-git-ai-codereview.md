## 用 DeepSeek 给 Git 提交做自动 Code Review：从 0 落地一个本地 AI 审查流程

在这篇文章里，我们从一个空目录开始，搭建一套**在 git commit 前自动调用 DeepSeek 做代码审查**的工作流：

- 使用 **Node.js 脚本** 读取本次提交的 `git diff`
- 通过 **DeepSeek Chat API** 做代码审查，并按 **严重程度分级**
- 在 **pre-commit hook** 阶段自动执行，**有严重问题就阻止提交**
- 审查规则抽象为 **`rules.json` 配置**
- 模型配置通过 **`.env.local`** 管理，方便本地开发

你可以直接把这里的方案搬进自己的项目。

---

### 场景与目标

**问题**：团队日常开发中，Review 资源有限，小问题容易被漏掉，大问题又可能在合并后才暴露。  
**目标**：在每次 `git commit` 之前，让 AI 帮你快速过一遍变更，**提前发现严重问题**，并给出可执行的改进建议。

我们设计的方案满足这些要求：

- 只审查**本次提交的已暂存改动**（Staged Diff）
- AI 按 **严重 / 一般 / 建议** 三个级别输出问题
- 有严重问题时：**阻止提交**
- 所有规则（关注点、文案、阻断策略）都写在 **`rules.json`**，后续可自定义
- 模型 Key & 地址放在 **`.env.local`**，便于本地环境管理

---

### 项目初始化

在一个空目录（例如 `AI-Codereview`）下，我们先手写一个简单的 `package.json`：

```json
{
  "name": "ai-codereview",
  "version": "0.1.0",
  "description": "在 git 提交时调用 DeepSeek 模型进行代码自动审查的简单工具",
  "main": "scripts/deepseek-review.js",
  "bin": {
    "deepseek-review": "scripts/deepseek-review.js"
  },
  "scripts": {
    "review": "node scripts/deepseek-review.js"
  },
  "license": "MIT"
}
```

这里有两个点：

- **`bin` 字段**：将来可以通过 `npm install -g .` 安装成全局 CLI，直接用 `deepseek-review` 命令。
- **`scripts.review`**：方便本地调试，`npm run review` 即可执行审查脚本。

---

### 核心：DeepSeek 代码审查脚本

我们在 `scripts/deepseek-review.js` 里完成几件事：

1. **加载 `.env.local` 和规则配置 `rules.json`**
2. 从 `git diff --cached` 读取当前已暂存的变更
3. 构造一份带有「规则说明 + 输出格式」的 Prompt
4. 调用 DeepSeek Chat API
5. 解析 AI 输出中的 `BLOCK: YES/NO`，决定是否阻止提交

下面是一个精简版的实现结构（省略了一些注释）：

```javascript
#!/usr/bin/env node

const { execSync } = require("node:child_process");
const https = require("node:https");
const fs = require("node:fs");
const path = require("node:path");

// 1. 默认规则（可被 rules.json 覆盖）
const DEFAULT_RULES = {
  language: "zh-CN",
  name: "默认代码审查规则（通用行业规范）",
  description: "按照严重/一般/建议三个级别进行代码审查，并在存在严重问题时阻止提交。",
  severityLevels: {
    severe: {
      label: "严重问题",
      blockCommit: true,
      description: "可能导致功能不可用、数据损坏、安全漏洞或构建失败的问题。"
    },
    major: {
      label: "一般问题",
      blockCommit: false,
      description: "可以运行，但存在潜在 Bug、性能隐患或较大维护成本的问题。"
    },
    suggestion: {
      label: "建议与优化",
      blockCommit: false,
      description: "风格、命名、结构优化、更优写法等。"
    }
  },
  focus: [
    "逻辑正确性与潜在 Bug",
    "边界条件与异常处理",
    "性能问题（明显低效的算法、N+1、重复 IO 等）",
    "安全问题（SQL 注入、XSS、命令注入、敏感信息泄露等）",
    "可维护性与可读性"
  ],
  outputFormat: {
    overview: "1. 总体评价（1-2 句）",
    severe: "2. 严重问题（如果没有，请写“无严重问题”）\\n   - 【严重】描述问题 + 涉及的文件/大致位置 + 原因",
    major: "3. 一般问题（如果没有，请写“无一般问题”）\\n   - 【一般】描述问题 + 涉及的文件/大致位置 + 原因",
    suggestion: "4. 建议与优化（如果没有，可以写“暂无明显优化建议”）",
    blockRule:
      "5. 最终结论（只保留一行，且用英文 BLOCK 标记，必须大写）：\\n   - 若必须在提交前修复，请输出：BLOCK: YES\\n   - 若允许提交，仅给出建议，请输出：BLOCK: NO"
  },
  blockOnSevereDefault: true
};

// 2. 加载 .env.local（DEEPSEEK_API_KEY 等）
function loadEnvLocal() {
  const envPath = path.join(process.cwd(), ".env.local");
  try {
    if (!fs.existsSync(envPath)) return;
    const content = fs.readFileSync(envPath, "utf8");
    const lines = content.split(/\\r?\\n/);

    for (const line of lines) {
      const trimmed = line.trim();
      if (!trimmed || trimmed.startsWith("#")) continue;
      const eqIndex = trimmed.indexOf("=");
      if (eqIndex === -1) continue;

      const key = trimmed.slice(0, eqIndex).trim();
      let value = trimmed.slice(eqIndex + 1).trim();

      // 去掉两边成对的引号
      if (
        (value.startsWith("\"") && value.endsWith("\"")) ||
        (value.startsWith("'") && value.endsWith("'"))
      ) {
        value = value.slice(1, -1);
      }

      if (key && process.env[key] == null) {
        process.env[key] = value;
      }
    }
  } catch (e) {
    console.warn("[deepseek-review] 读取 .env.local 失败：", e.message);
  }
}

// 3. 加载规则配置 rules.json
function loadRules() {
  const rulesPath =
    process.env.DEEPSEEK_RULES_PATH || path.join(process.cwd(), "rules.json");

  try {
    if (fs.existsSync(rulesPath)) {
      const raw = fs.readFileSync(rulesPath, "utf8");
      const json = JSON.parse(raw);
      return { ...DEFAULT_RULES, ...json };
    }
  } catch (e) {
    console.warn("[deepseek-review] 读取规则文件失败，将使用内置默认规则：", e.message);
  }

  return DEFAULT_RULES;
}

// 4. 读取当前已暂存的 diff
function run(cmd) {
  return execSync(cmd, { encoding: "utf8" }).trim();
}

function getStagedDiff() {
  try {
    return run("git diff --cached --unified=0");
  } catch (e) {
    console.error("[deepseek-review] 读取 git diff 失败：", e.message);
    process.exit(1);
  }
}

// 5. 构造 Prompt，把规则和输出格式喂给模型
function buildPrompt(diff, rules) {
  const focusList = Array.isArray(rules.focus) && rules.focus.length
    ? rules.focus.map((item) => `- ${item}`).join("\\n")
    : "- 逻辑正确性与潜在 Bug\\n- 边界条件与异常处理\\n- 性能问题\\n- 安全问题\\n- 可维护性与可读性";

  const severeDesc = rules.severityLevels?.severe?.description
    || "可能导致功能不可用、数据损坏、安全漏洞或构建失败的问题。";
  const majorDesc = rules.severityLevels?.major?.description
    || "可以运行，但存在潜在 Bug、性能隐患或较大维护成本的问题。";
  const suggestionDesc = rules.severityLevels?.suggestion?.description
    || "风格、命名、结构优化、更优写法等。";

  const of = rules.outputFormat || {};

  return `
你是一个严格的资深代码审查专家，请审查下面这次 git 提交的变更 diff。

【审查重点】
${focusList}

【分级规则】
- 严重问题：${severeDesc}
- 一般问题：${majorDesc}
- 建议与优化：${suggestionDesc}

【输出格式（必须严格遵守，方便工具解析）】
${of.overview || "1. 总体评价（1-2 句）"}
${of.severe || "2. 严重问题（如果没有，请写“无严重问题”）\\n   - 【严重】描述问题 + 涉及的文件/大致位置 + 原因"}
${of.major || "3. 一般问题（如果没有，请写“无一般问题”）\\n   - 【一般】描述问题 + 涉及的文件/大致位置 + 原因"}
${of.suggestion || "4. 建议与优化（如果没有，可以写“暂无明显优化建议”）"}

${of.blockRule || "5. 最终结论（只保留一行，且用英文 BLOCK 标记，必须大写）：\\n   - 若必须在提交前修复，请输出：BLOCK: YES\\n   - 若允许提交，仅给出建议，请输出：BLOCK: NO"}

注意：
- 不要输出除上述格式以外的额外总结行。
- “BLOCK: YES/NO” 必须是独立一行，前后不要加其他字符。

下面是本次提交的 diff（统一 diff 格式）：

${diff}
`;
}

// 6. 调用 DeepSeek Chat API
function callDeepseek({ apiKey, baseUrl, model, prompt }) {
  return new Promise((resolve, reject) => {
    const postData = JSON.stringify({
      model,
      messages: [
        { role: "system", content: "你是一个资深代码审查工程师，擅长发现问题并提出可行建议。" },
        { role: "user", content: prompt }
      ],
      temperature: 0.2
    });

    const url = new URL("/v1/chat/completions", baseUrl);

    const options = {
      method: "POST",
      hostname: url.hostname,
      path: url.pathname,
      port: url.port || 443,
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${apiKey}`,
        "Content-Length": Buffer.byteLength(postData)
      }
    };

    const req = https.request(options, (res) => {
      let data = "";
      res.on("data", (chunk) => (data += chunk));
      res.on("end", () => {
        if (res.statusCode >= 200 && res.statusCode < 300) {
          try {
            const json = JSON.parse(data);
            const content =
              json.choices?.[0]?.message?.content ||
              json.choices?.[0]?.text ||
              "";
            resolve(content.trim());
          } catch (e) {
            reject(new Error("解析 DeepSeek 响应失败：" + e.message));
          }
        } else {
          reject(
            new Error(`DeepSeek API 响应错误：${res.statusCode} ${res.statusMessage} ${data}`)
          );
        }
      });
    });

    req.on("error", (err) => reject(err));
    req.write(postData);
    req.end();
  });
}

// 7. 主流程：加载配置 -> 调用模型 -> 解析 BLOCK 标记
async function main() {
  loadEnvLocal();
  const rules = loadRules();

  const diff = getStagedDiff();
  if (!diff) {
    console.log("[deepseek-review] 当前没有已暂存的变更，跳过代码审查。");
    process.exit(0);
  }

  const apiKey = process.env.DEEPSEEK_API_KEY;
  const baseUrl = process.env.DEEPSEEK_API_BASE || "https://api.deepseek.com";
  const model = process.env.DEEPSEEK_MODEL || "deepseek-chat";

  if (!apiKey) {
    console.error("[deepseek-review] 未设置 DEEPSEEK_API_KEY，无法调用 DeepSeek。");
    process.exit(1);
  }

  const prompt = buildPrompt(diff, rules);

  console.log("[deepseek-review] 正在调用 DeepSeek 进行代码审查，请稍候...\\n");

  try {
    const content = await callDeepseek({ apiKey, baseUrl, model, prompt });
    console.log("========== DeepSeek 代码审查结果 ==========

