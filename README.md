# pot-app-translate-plugin-openai-compatible

[pot-desktop](https://github.com/pot-app/pot-desktop) 通用 **OpenAI 兼容** AI 翻译插件。

只需填写 **服务地址 (API URL)** 和 **API 密钥**,即可接入任何提供 OpenAI Chat Completions 兼容接口的服务,例如:

| 服务 | 服务地址填写示例 |
| --- | --- |
| DeepSeek | `https://api.deepseek.com` |
| OpenAI | `https://api.openai.com/v1` |
| Moonshot Kimi | `https://api.moonshot.cn/v1` |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` |
| 阿里 DashScope(兼容模式) | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| SiliconFlow 硅基流动 | `https://api.siliconflow.cn/v1` |
| Ollama(本地) | `http://127.0.0.1:11434/v1` |
| LM Studio(本地) | `http://127.0.0.1:1234/v1` |
| one-api / new-api 中转 | `https://你的中转地址/v1` |
| Gemini(OpenAI 兼容层) | `https://generativelanguage.googleapis.com/v1beta/openai` |

> 由 [pot-app-translate-plugin-openai-compatible](https://github.com/Tzulao55/pot-app-translate-plugin-openai-compatible) 改造而来。

## 功能特性

- **通用接入**:自动识别各种地址写法——只填域名自动补 `/v1/chat/completions`;填到 `/v1` 自动补 `/chat/completions`;粘贴完整 `.../chat/completions` 地址则原样使用
- **模型自动发现**:「模型」一栏留空或填 `?`,随便翻译一句话,插件会调用 `/models` 接口把该服务所有可用模型列在翻译框里,复制其中一个填回配置即可
- **流式输出**:默认开启,逐字显示翻译;推理模型思考阶段会显示 `💭 思考中(N 字)` 进度,正文开始后逐字输出
- **完整语言支持**:覆盖 pot 全部 32 种语言,包括粤语、挪威语、希伯来语等
- **推理模型友好**:默认不发送 `temperature` 等采样参数,兼容 DeepSeek-Reasoner、o1 等限制采样参数的模型;思考行为通过「思考力度」下拉一键控制

## 安装

### 方式一:下载打包好的插件

1. 到本仓库 [Releases](../../releases) 页面(或 Actions 构建产物)下载 `plugin.com.generic.openai_compatible.potext`
2. 打开 pot → `设置` → `服务设置` → `翻译服务` → `添加插件`,选择本地安装,选中下载的 `.potext` 文件
3. 在服务列表中添加「OpenAI 兼容服务」,填好配置即可

### 方式二:远程地址安装

如果仓库已发布 Release,也可以在 pot 的添加插件界面直接填入 `.potext` 文件的下载 URL。

## 配置说明

| 配置项 | 说明 |
| --- | --- |
| 服务地址 (API URL) | 服务商的 API 地址,支持域名、带 `/v1` 的地址或完整接口地址,详见上表 |
| API 密钥 (API Key) | `sk-` 开头的密钥;本地服务(Ollama、LM Studio)可留空 |
| 模型 | 模型名。**留空或填 `?`** 后随便翻译一句,可用模型列表会显示在翻译结果里;或直接手动填写已知模型名,如 `deepseek-chat` |
| 思考力度 | **默认(不干预)**:不发送任何参数;**关闭思考(翻译更快)**:按服务地址自动选择对应写法;**深入思考**:开启思考并调到 high。注意:①`low` 只是最低档思考,真正的关闭值是 `none`,插件已改用 `none`;②能否关闭最终取决于模型本身——各家都有"仅思考"模型(如 GLM-5.3、Kimi-K3)无法关闭,针对这类模型插件会退回最低档以减少思考量 |

插件按服务地址自动适配各厂商的思考控制字段(未知域名/中转网关统一用 `reasoning_effort`,避免严格接口报错):

| 服务地址域名 | 关闭思考时的写法 |
| --- | --- |
| `deepseek.com` / `bigmodel.cn`(智谱) / `volces.com`(火山方舟) | `thinking: {"type": "disabled"}`;深入思考为 `enabled` + `reasoning_effort: "high"` |
| `aliyuncs.com`(阿里百炼) | `enable_thinking: false` |
| 端口 `11434`(Ollama 默认) | `think: false` |
| 其他(OpenAI、Kimi、Gemini 兼容层、中转网关如 magpie 等) | `reasoning_effort: "none"`(真正关闭)/ `"high"`;若接口不认 `none` 返回 400/422,插件自动退回 `"low"` 重试 |
| 流式输出 | 默认开启。Pot 的网页环境无法发起或读取流式请求时，自动改用非流式请求 |

> Pot 的网页环境发起跨域流式请求时，网关需要允许来自 Pot 的请求来源。自动改用非流式请求后，Pot 会保持加载状态，直到收到完整译文或错误。

使用本地 Magpie 并希望启用流式输出时，请在 Magpie 的跨域来源白名单中允许 Pot 的实际来源（例如 Windows 上的 `http://tauri.localhost`），并在 Pot 的「API 密钥」中填写已启用的 [Magpie 网关密钥](https://usemagpie.ai/docs/remote)。即使同一地址的原生请求可以使用占位密钥，跨域请求也需要有效的网关密钥，否则 Magpie 会返回 401。

### 首次使用建议流程

1. 填好「服务地址」和「API 密钥」,「模型」先留空
2. 随便输入一句话翻译,结果框会显示检测到的模型列表
3. 复制想要的模型名(如 `deepseek-chat`),粘贴到配置的「模型」一栏,保存
4. 之后正常划词翻译即可

## 已知限制

- 插件配置面板由 pot 主程序渲染,仅支持文本输入和固定下拉选项,因此模型列表展示在翻译结果框中,需要手动复制一次模型名
- Azure OpenAI 的地址格式(`/openai/deployments/...`)请直接粘贴完整 `chat/completions` 地址,但注意其鉴权头为 `api-key`,本插件默认发送 `Authorization: Bearer`,以中转服务使用为宜

## 从源码打包

`main.js`、`info.json`、`icon.svg` 三个文件压缩为 zip 后重命名为 `plugin.com.generic.openai_compatible.potext` 即可(推送代码后 GitHub Actions 会自动打包)。

本地运行测试:

```bash
node test/smoke.js
# 可选:对真实服务联调(校验关闭思考是否生效)
POT_LIVE_BASE=http://127.0.0.1:3425/v1 POT_LIVE_KEY=your-key \
POT_LIVE_MODEL=your-model node test/live.js
```

> 注意:pot 通过 `eval(main.js + " translate")` 加载插件,`translate` 函数声明必须保持在 `main.js` 文件末尾。

## License

[GPL-3.0](./LICENSE)
