[English](README.md) | 简体中文

# 把 cz-cli 接入 magpie

[cz-cli](https://cz-cli.ai) 是 ClickZetta Lakehouse 的 agent CLI：带 ClickZetta
工具和品牌的一层 OpenCode TUI。它能用的每个 LLM 都写在 `~/.clickzetta/llm.json`
（一份 OpenCode 配置）里，当前模型取其中的 `model`。

这个插件在文件里加一个属于 magpie 的 provider（id 就是 `magpie`），带上 magpie
的完整模型目录；于是 cz-cli 的 agent 用你在 magpie 里选的那个模型——Claude
Code、Codex、Pi 和 cz-cli 可以共用同一个模型、同一把 key 和同一套路由组。

## 安装

clone 仓库，再加目录：

```sh
git clone https://github.com/tf431/magpie-cz-cli.git
magpie plugin add ./magpie-cz-cli
```

装好后 cz-cli 出现在 magpie 的 Agents 页，`magpie cz-cli` 显示它当前的模型。

## 选模型

在 Agents 页选，或命令行：

```sh
magpie models cz-cli     # cz-cli 可以选哪些模型
magpie cz-cli deepseek/deepseek-flash
```

改完要重启 cz-cli 的 agent（或会话）：它在启动时读 `~/.clickzetta/llm.json`。
行里的 **effort** 是 magpie 自己的：它让网关按那一档推理级别发请求，改它不需要
重启 cz-cli。

## 写进去的东西

`~/.clickzetta/llm.json` 里会多出下面这个 provider，`model` 指向选中的那个：

```json
{
  "provider": {
    "magpie": {
      "name": "magpie",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://127.0.0.1:3425/v1",
        "apiKey": "magpie-cz-cli"
      },
      "models": {
        "deepseek/deepseek-flash": {
          "name": "deepseek/deepseek-flash",
          "tool_call": true,
          "reasoning": true,
          "attachment": true,
          "modalities": { "input": ["text", "image"], "output": ["text"] },
          "limit": { "context": 1048576, "output": 393216 }
        }
      }
    }
  },
  "model": "magpie/deepseek/deepseek-flash"
}
```

- 模型列表就是 magpie 的目录，目录一变就重写，所以 cz-cli 的 `/model` 选择器
  跟着 magpie 走（在那里选的仍属于 magpie 的模型，接线保持不变）。
- 模型 id 可以带斜杠（`deepseek/deepseek-flash`、路由组 `group/fast`）：
  cz-cli 在第一个斜杠处分，所以 `magpie/group/fast` 的 provider 是 `magpie`，
  模型是 `group/fast`。
- 文件里其他内容——你的 ClickZetta 条目、别的 provider、key、cz-cli 自己写的
  注释——原样保留。`cz-cli agent llm add` / `show` / `use` 照常可用。
- key 是 magpie 给这个 agent 专用的 `magpie-cz-cli`，所以尽管 cz-cli 发的是
  OpenCode 的 User-Agent，magpie 的 Usage 也把它记在 cz-cli 名下。
- 把 cz-cli 从 magpie 上摘下（`magpie cz-cli disconnect`，或在 Agents 页关掉
  开关）会把 provider 表和 model 还原成原来的样子。

## 验证环境

magpie 0.1.5910（Linux）与 cz-cli 2.0.10，对着一个沙盒 magpie 和一个假的
OpenAI 兼容上游：`cz-cli agent run` 带着 `magpie-cz-cli` 到达网关并用了选中的
模型，`magpie usage` 把这几次调用记在 cz-cli 名下。

插件的构建与测试方式见 [AGENTS.md](AGENTS.md)。
