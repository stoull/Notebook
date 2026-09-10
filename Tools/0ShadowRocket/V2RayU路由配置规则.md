# V2RayU 路由配置规则

> 用途：作为以后配置 V2RayU / V2Ray(Xray) 分流时的速查文档。
>
> 核心思想：
>
> **PAC 决定请求是否进入系统代理/V2RayU；V2Ray 核心 Routing 决定进入核心后的流量走 `direct` 还是 `proxy`；DNS 决定域名如何解析。**
>
> 三者是不同层次，不要混为一谈。

---

在PAC文件，即 user-rule.txt 文件中，提前决定哪些需要走到 V2RayU 中。

在 Routing Setting... 配置走到V2RayU的流量哪些需要走代理，哪些不要

在 Select Routing 中切换


## 1. 整体工作流程

典型的 Mac + V2RayU 分流：

```text
应用（浏览器、终端等）
        │
        ▼
macOS 系统代理 / PAC
        │
        ├── DIRECT ───────────────→ 目标网站
        │
        └── PROXY ────────────────→ V2RayU
                                      │
                                      ▼
                                V2Ray Core Routing
                                      │
                              ┌───────┴────────┐
                              │                │
                           direct             proxy
                              │                │
                              ▼                ▼
                           目标网站         V2Ray 节点
```

注意：

**PAC 中的 `DIRECT` 与 V2Ray Routing 中的 `direct` 都表示直连，但 PAC 的 DIRECT 发生在进入 V2Ray 核心之前；Routing 的 `direct` 发生在进入核心之后。**

---

# 2. V2Ray 核心 Routing 是什么？

Routing 是 V2Ray 核心内部的“分流器”。

它根据请求的：

- 域名（domain）
- IP 地址（ip）
- 端口（port）
- 协议（network）
- 入站（inbound）
- GeoIP / GeoSite 等规则

判断请求应该交给哪个 outbound（出站）。

最常见的两个出口：

```text
proxy  → 代理节点
direct → 直接连接目标
block  → 拒绝连接
```

一个简化的配置结构：

```json
{
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      {
        "type": "field",
        "domain": ["geosite:cn"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "ip": ["geoip:private"],
        "outboundTag": "direct"
      }
    ]
  }
}
```

---

# 3. Routing 的规则匹配原则

通常可以理解为：

```text
请求进入 V2Ray Core
        ↓
从上到下检查 routing.rules
        ↓
第一条匹配的规则生效
        ↓
交给对应 outbound
```

因此：

> **规则顺序非常重要。**

例如：

```text
规则 1：某个域名 → direct
规则 2：所有流量 → proxy
```

访问这个域名时，会先匹配规则 1，因此直连。

如果把顺序反过来：

```text
规则 1：所有流量 → proxy
规则 2：某个域名 → direct
```

规则 2 很可能永远没有机会生效。

**经验：更具体的规则放前面，更宽泛的兜底规则放最后。**

---

# 4. domainStrategy 是什么？

常见：

```json
"domainStrategy": "AsIs"
```

或：

```json
"domainStrategy": "IPIfNonMatch"
```

或某些核心版本支持的其他策略。

它解决的是：

> Routing 遇到域名时，要不要/如何把域名解析成 IP 后再进行 IP 规则判断。

例如：

```text
www.example.com
       │
       ├── domain 规则匹配？
       │
       └── 如果需要，再进行 DNS → IP 判断
```

这和“DNS 本身怎么配置”不是同一回事。

---

# 5. 常见 Routing 规则类型

## 5.1 domain

按照域名匹配。

例如：

```json
{
  "type": "field",
  "domain": [
    "domain:example.com",
    "full:example.org",
    "regexp:^example\\."
  ],
  "outboundTag": "proxy"
}
```

常见写法：

### domain:

```text
domain:example.com
```

匹配该域名及其子域名。

例如：

```text
example.com
www.example.com
api.example.com
```

### full:

```text
full:www.example.com
```

只匹配完整域名。

### regexp:

使用正则表达式匹配。

适合复杂规则，但维护成本高。

---

# 6. geosite

GeoSite 是“域名分类数据库”。

例如：

```text
geosite:cn
```

通常表示中国大陆相关域名集合。

典型：

```text
geosite:cn → direct
```

意思：

> 属于中国大陆分类的域名直连。

注意：

**GeoSite 是域名规则，不是 IP 规则。**

---

# 7. GeoIP

GeoIP 是按照目标 IP 所属地区/类别匹配。

例如：

```text
geoip:cn
```

表示中国大陆 IP。

```text
geoip:private
```

通常用于局域网/私有地址。

典型：

```text
geoip:private → direct
geoip:cn      → direct
其他          → proxy
```

这也是：

> “局域网 + 中国大陆直连，其他代理”

的核心思路。

---

# 8. V2rayU 中的 user-rule.txt

不同 V2RayU 版本对 PAC 和自定义规则的实现可能不同，因此不要把 `user-rule.txt` 与 V2Ray Core 的 JSON Routing 完全等同。

在常见 V2RayU 使用方式中：

> **user-rule.txt 主要用于给 PAC/系统代理提供用户自定义的分流规则。**

它解决的问题通常是：

> “默认 PAC 规则不够，我想自己指定某些网站 DIRECT 或 PROXY。”

例如你希望：

```text
公司内网 → DIRECT
某个网站 → PROXY
某个域名 → DIRECT
```

就可以通过用户规则补充。

---

# 9. user-rule.txt 的重要原则

首先要确认当前 V2RayU 版本所使用的 PAC 模板、规则语法以及 `user-rule.txt` 的加载方式。

**不要直接把 V2Ray Core JSON 规则复制到 user-rule.txt。**

也就是说：

```text
V2Ray Core Routing
≠
PAC user-rule.txt
```

二者可能都出现：

```text
DOMAIN
IP
DIRECT
PROXY
```

但语法和执行位置不同。

---

# 10. PAC 文件是什么？

PAC = Proxy Auto-Configuration。

PAC 是给系统/浏览器使用的 JavaScript 配置文件。

核心函数通常类似：

```javascript
function FindProxyForURL(url, host) {
    ...
}
```

返回值常见：

```text
DIRECT
PROXY 127.0.0.1:端口
SOCKS 127.0.0.1:端口
```

例如：

```javascript
function FindProxyForURL(url, host) {
    if (dnsDomainIs(host, ".example.com")) {
        return "PROXY 127.0.0.1:1080";
    }

    return "DIRECT";
}
```

含义：

```text
example.com
     ↓
V2RayU

其他网站
     ↓
直接连接
```

---

# 11. PAC 与 V2Ray Routing 的区别

这是最重要的一部分。

## PAC

运行位置：

```text
macOS / 浏览器 / 系统代理层
```

主要作用：

```text
这个请求要不要交给 V2RayU？
```

---

## Routing

运行位置：

```text
V2Ray Core
```

主要作用：

```text
进入 V2Ray Core 后：
这个请求应该 direct、proxy 还是 block？
```

---

## 对比

| 项目 | PAC | V2Ray Routing |
|---|---|---|
| 运行位置 | 系统代理层 | V2Ray Core |
| 主要判断 | 是否使用代理 | 使用哪个出口 |
| 常见结果 | DIRECT / PROXY | direct / proxy / block |
| 规则来源 | PAC 文件 / user-rule | routing.rules |
| 能否使用 GeoIP/GeoSite | 取决于 PAC 生成器 | 核心原生支持 |
| 对所有应用都有效 | 取决于应用是否遵守系统代理 | 只处理进入 Core 的流量 |
| 规则顺序重要 | 是 | 是 |

---

# 12. V2rayU 的四个 Select Routing 选项

V2rayU 常见界面：

```text
Global
Bypassing the LAN Address
Bypassing mainland address
Bypassing LAN and mainland Address
```

可以这样理解：

## Global

```text
基本所有进入 V2rayU 的流量
        ↓
      proxy
```

适合：

> 希望所有流量都经过代理。

---

## Bypassing the LAN Address

```text
LAN → direct
其他 → proxy
```

适合：

> 需要访问 NAS、路由器、打印机、局域网服务器。

---

## Bypassing mainland address

```text
中国大陆 → direct
其他 → proxy
```

适合：

> 国内直连，国外代理。

---

## Bypassing LAN and mainland Address

```text
LAN → direct
中国大陆 → direct
其他 → proxy
```

这是最常见的：

> **国内直连 + 局域网直连 + 国外代理**

模式。

---

# 13. 推荐的日常配置

如果目标是：

```text
国内网站       → 直连
局域网/NAS     → 直连
Google         → 代理
YouTube        → 代理
GitHub         → 代理
ChatGPT        → 代理
其他国外网站   → 代理
```

可以采用：

```text
系统代理：
PAC

V2rayU Routing：
Bypassing LAN and mainland Address
```

逻辑：

```text
                 PAC
                  │
          ┌───────┴────────┐
          │                │
       DIRECT             PROXY
          │                │
          ▼                ▼
       Internet          V2rayU
                           │
                           ▼
                       Routing
                           │
                   ┌───────┴───────┐
                   │               │
                 direct           proxy
                   │               │
                   ▼               ▼
                国内/LAN         国外
```

---

# 14. 为什么 PAC + Routing 可以同时使用？

因为它们处在不同阶段。

例如访问 Google：

```text
Google
  ↓
PAC
  ↓
PROXY
  ↓
V2rayU
  ↓
Routing
  ↓
proxy
  ↓
代理节点
```

访问百度：

如果 PAC 已经判断：

```text
百度 → DIRECT
```

那么：

```text
百度
 ↓
PAC
 ↓
DIRECT
```

**请求不会进入 V2rayU Core，因此 Routing 根本不会处理它。**

这点非常重要。

---

# 15. 一个容易踩坑的情况

假设 PAC：

```text
中国大陆 → DIRECT
国外 → PROXY
```

Routing：

```text
所有流量 → proxy
```

结果：

```text
国内网站
 ↓
PAC
 ↓
DIRECT
```

所以 Routing 的：

```text
所有 → proxy
```

不会影响这些国内网站。

因为它们根本没有进入 Core。

---

# 16. 推荐的规则设计方式

如果自己维护规则，推荐按这个顺序思考：

```text
第一层：特殊例外
        ↓
第二层：局域网
        ↓
第三层：中国大陆
        ↓
第四层：特殊国外域名
        ↓
第五层：兜底规则
```

例如：

```text
1. 公司内网 → direct
2. LAN → direct
3. 中国大陆 → direct
4. 指定国外服务 → proxy
5. 其他 → proxy
```

不要把：

```text
所有 → proxy
```

放在最前面，否则后面的很多规则可能失效。

---

# 17. PAC 与 user-rule.txt 的实际维护思路

建议不要直接频繁修改生成出来的 PAC 文件。

更好的思路：

```text
默认 PAC
   +
user-rule.txt
   ↓
生成/组合
   ↓
PAC
   ↓
macOS 系统代理
```

因此：

> **把自己的例外规则尽量放在 user-rule.txt，而不是每次直接改 PAC。**

这样升级 V2rayU 或重新生成 PAC 时，不容易把自己的修改覆盖掉。

但由于不同版本 V2rayU 的 PAC 模板和 user-rule.txt 行为存在差异：

**配置前应以当前版本实际生成的 PAC/user-rule.txt 格式为准。**

---

# 18. DNS 是第三个独立问题

不要认为：

```text
Routing = DNS
```

它们不是一回事。

例如：

```text
访问 www.google.com
        │
        ├── DNS：把域名解析成 IP
        │
        └── Routing：决定这个请求走 direct/proxy
```

DNS 配错时可能出现：

```text
域名解析错误
DNS 污染
访问错误 IP
Routing 判断异常
```

所以排查分流问题时，建议按：

```text
PAC
 ↓
Routing
 ↓
DNS
 ↓
节点
```

分别检查。

---

# 19. 最实用的配置模板

## A. 全局代理

```text
System Proxy → Global
Routing → Global / 全部 proxy
```

用途：

> 所有流量尽量走代理。

---

## B. 国内直连 + 国外代理

推荐：

```text
System Proxy → PAC
Routing → Bypassing mainland address
```

逻辑：

```text
CN → DIRECT
Other → PROXY
```

---

## C. 国内 + 局域网直连 + 国外代理

推荐：

```text
System Proxy → PAC
Routing → Bypassing LAN and mainland Address
```

逻辑：

```text
LAN → DIRECT
CN  → DIRECT
Other → PROXY
```

这是最推荐的日常模式。

---

# 20. 排查顺序

遇到：

> “某网站为什么没有走代理？”

按照这个顺序排查：

### 第一步：检查系统代理

确认 macOS 当前是否开启 V2rayU 系统代理。

### 第二步：检查 PAC

确认 PAC 是否把该域名判断成：

```text
DIRECT
```

还是：

```text
PROXY
```

如果 PAC 已经返回 DIRECT：

> V2Ray Core Routing 不会接收到这个请求。

### 第三步：检查 V2Ray Routing

如果请求进入 Core，再检查：

```text
routing.rules
```

以及规则顺序。

### 第四步：检查 DNS

如果域名规则/IP 规则行为异常，再检查 DNS 和 `domainStrategy`。

### 第五步：检查节点

最后才检查：

```text
节点是否可用
节点地区
TLS
传输协议
服务器状态
```

---

# 21. 一张图记住全部关系

```text
                 ┌─────────────────┐
                 │      应用       │
                 │ Safari/Chrome   │
                 │ Terminal/其他   │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   macOS PAC     │
                 │                 │
                 │ DIRECT / PROXY  │
                 └───────┬─────────┘
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
          DIRECT                  V2rayU
             │                       │
             │                       ▼
             │                ┌──────────────┐
             │                │ V2Ray Routing│
             │                │              │
             │                │ domain/IP    │
             │                │ GeoSite      │
             │                │ GeoIP        │
             │                └──────┬───────┘
             │                       │
             │               ┌───────┴───────┐
             │               │               │
             │               ▼               ▼
             │            direct           proxy
             │               │               │
             └───────────────┴───────┬───────┘
                                     │
                                     ▼
                                  Internet
```

---

# 22. 最终速查表

| 我想实现的效果 | 推荐 |
|---|---|
| 全部走代理 | Global |
| LAN 不代理 | Bypassing LAN Address |
| 中国大陆不代理 | Bypassing mainland address |
| LAN + 中国大陆不代理 | **Bypassing LAN and mainland Address** |
| 自己指定某个网站代理/直连 | PAC / user-rule.txt |
| Core 内部精细分流 | Routing |
| 按域名分类 | domain / GeoSite |
| 按 IP 地区分类 | GeoIP |
| NAS/路由器/局域网设备 | private/LAN → direct |
| 国内网站 | CN → direct |
| 国外网站 | → proxy |
| 最后的兜底 | 通常放 `proxy`，并放在规则最后 |

---

# 23. 最终推荐配置

如果没有特殊需求，可以从下面这个方案开始：

```text
系统代理：
    PAC

V2rayU Select Routing：
    Bypassing LAN and mainland Address

Routing 思路：
    private/LAN     → direct
    mainland/CN     → direct
    指定国外服务     → proxy
    其他国外流量     → proxy

DNS：
    根据实际网络环境单独配置
```

记住三个关键词：

```text
PAC
↓
决定“进不进入 V2rayU”

Routing
↓
决定“进入 Core 后走哪里”

DNS
↓
决定“域名怎么解析”
```

**这三个部分分开理解，V2rayU 的路由配置就不会乱。**

---

## 注意

V2rayU 不同版本可能使用不同的 V2Ray/Xray Core、PAC 模板和 `user-rule.txt` 语法，因此具体字段和文件路径不要机械照抄。

如果要做精确配置，应以你当前 V2rayU 版本实际生成的：

- `config.json`
- `user-rule.txt`
- PAC 文件

为准。
