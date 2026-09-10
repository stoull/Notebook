

## 设置终端代理

`export HTTP_PROXY=http://127.0.0.1:1087;export HTTPS_PROXY=http://127.0.0.1:1087;export ALL_PROXY=socks5://127.0.0.1:1080`

可把这段设置写成 shell 函数，放到你的 shell 启动文件里。这样新终端会自动加载，之后只需要输入一个短命令，比如 proxy 就能开启。

假设你用的是 zsh，编辑 `~/.zshrc`；如果是 bash，通常是 `~/.bashrc`，macOS 的 bash 登录终端可能是 `~/.bash_profile`。

```
proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:1087"
  export HTTPS_PROXY="http://127.0.0.1:1087"
  export ALL_PROXY="socks5://127.0.0.1:1080"

  # 同时设置小写，兼容更多工具
  export http_proxy="$HTTP_PROXY"
  export https_proxy="$HTTPS_PROXY"
  export all_proxy="$ALL_PROXY"

  # 可选：本地地址不走代理
  export NO_PROXY="localhost,127.0.0.1,::1"
  export no_proxy="$NO_PROXY"

  echo "127.0.0.1:1087 代理已开启"
}

proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY
  unset http_proxy https_proxy all_proxy
  unset NO_PROXY no_proxy
  
  echo "127.0.0.1:1087 代理已关闭"
}
```

之后新打开的终端里就可以直接：

* `proxy_on`     # 开启代理
* `proxy_off`    # 关闭代理


# OpenClaw

不同agent之前切换

* 使用 main agent

	`openclaw tui --session agent:main:main`
* 使用 work agent

	`openclaw tui --session agent:work:main`


# Claude Code

配置文件位置

* 全局: `~/.claude/settings.json`
* 特定项目: `你的项目/.claude/settings.local.json`

你的项目/.claude/settings.local.json

配置使用三方模型

常用:

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-your-openrouter-key",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek/deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "xiaomi/mimo-v2.5",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek/deepseek-v4-flash-0731"
  },
  "permissions": {
    "allow": [],
    "deny": []
  }
}
```

全局配置：
~/.claude/settings.json

```
{
  "theme": "auto",
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-your-openrouter-key",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek/deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "xiaomi/mimo-v2.5",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek/deepseek-v4-flash-0731"
  },
  "permissions": {
    "allow": [],
    "deny": []
  }
}
```

高端:

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-your-openrouter-key",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "anthropic/claude-opus-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "anthropic/claude-sonnet-4.6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "anthropic/claude-haiku-4.5"
  },
  "permissions": {
    "allow": [],
    "deny": []
  }
}
```

或者使用命令行配置

```
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek/deepseek-v4-flash"
export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek/deepseek-coder-v2"
export ANTHROPIC_DEFAULT_OPUS_MODEL="anthropic/claude-sonnet-4.5"

```

常用模型：

```
tencent/hy4-preview
deepseek/deepseek-v4-flash-0731
minimax/minimax-m3:free
xiaomi/mimo-v2.5
z-ai/glm-5.3-flash

deepseek/deepseek-v4-pro
anthropic/claude-opus-5
anthropic/claude-sonnet-4
```



[高端模型-openrouter.ai](https://openrouter.ai/rankings?view=month#benchmarks)

```
anthropic/claude-fable-5.1
anthropic/claude-opus-5
anthropic/claude-fable-5
z-ai/glm-5.3
openai/gpt-5.6-terra

anthropic/claude-opus-4.8
anthropic/claude-sonnet-5
openai/gpt-6-astra
openai/gpt-5.6-sol
moonshotai/kimi-k3
```