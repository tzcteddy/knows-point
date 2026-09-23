## 总体
```mermaid
flowchart TB
  subgraph boot["启动（DSH）"]
    Profile["Profile / cordis.yml 插件列表"]
    Loader["Loader 解析 config、disabled、!!js"]
    Profile --> Loader
  end

  subgraph cordis["Cordis 运行时"]
    RootCtx["根 Context（Proxy）"]
    Reflect["ReflectService<br/>props 声明表 + store 实现表"]
    Registry["RegistryService<br/>plugin / inject"]
    Events["EventsService<br/>emit / waterfall / …"]
    RootFiber["根 Fiber<br/>runtime = null，ACTIVE"]

    RootCtx --> Reflect
    RootCtx --> Registry
    RootCtx --> Events
    RootCtx --> RootFiber
  end

  Loader -->|"ctx.plugin(plugin, config)"| Registry
  Registry -->|"new Fiber"| PluginFiber["插件 Fiber + 子 Context"]
  PluginFiber -->|"apply(ctx, config)"| PluginCode["插件代码"]
  PluginCode -->|"ctx.provide / ctx.effect / ctx.on"| Reflect
  PluginCode --> Events

```

- Context = 服务容器 + 事件总线入口（ctx 是 Proxy，读属性走 ReflectService.handler）。
- Fiber = 某次 ctx.plugin() 对应的插件运行时（生命周期、effect 清理、inject 依赖）。
- Plugin.Runtime = 同一插件函数/类在 registry 里的共享元数据（Config schema、fiber 列表）；每次 plugin() 会 new 一个 Fiber。

## 加载插件流程
```mermaid
sequenceDiagram
  participant App as 调用方 / Loader
  participant Reg as ctx.registry
  participant Fib as Fiber
  participant Ref as ctx.reflect
  participant Plg as plugin.apply / new Plugin()

  App->>Reg: plugin({ inject, apply, Config }, config)
  Reg->>Reg: resolve 插件形状，复用或创建 Runtime
  Reg->>Fib: new Fiber(parentCtx, config, inject, runtime)
  Fib->>Fib: ctx = parent.extend({ fiber: this })
  Fib->>Fib: emit internal/plugin
  Fib->>Fib: _checkImpl(每个 inject 名)
  Fib->>Ref: _getImpl(name) 沿 fiber 链找 ACTIVE 的实现
  alt 依赖未齐
    Fib->>Fib: epoch = INACTIVE → PENDING
  else 依赖齐了
    Fib->>Fib: _reload() → LOADING
    Fib->>Plg: 执行 callback(ctx, config)
    Plg->>Ref: provide("myService", impl)
    Plg->>Fib: effect(() => disposer) / on(event)
    Fib->>Fib: ACTIVE
    Ref->>Ref: notify → 唤醒等该服务的其他 Fiber
  end

```

- 入口：RegistryService.plugin() → new Fiber(...)（registry.ts）。
- 依赖：Fiber._checkImpl + _refresh 拼 epoch；全齐才 _reload（fiber.ts）。
- 插件体：函数 apply(ctx, config) 或 new Class(ctx, config)（Fiber 里 _runner.execute）。

## Fiber 状态机
```mermaid
stateDiagram-v2
  [*] --> PENDING: new Fiber(inject 未满足)
  PENDING --> LOADING: 依赖满足 → _reload
  LOADING --> ACTIVE: apply 成功
  LOADING --> FAILED: apply 抛错
  ACTIVE --> UNLOADING: 依赖丢失 / dispose / epoch 变化
  PENDING --> UNLOADING: dispose
  UNLOADING --> DISPOSED: disposer 跑完
  FAILED --> UNLOADING: 重试或卸载
  ACTIVE --> LOADING: 配置或依赖变化 → 先 unload 再 reload

```

插件作者日常接触的是：

- PENDING：在等 inject 里的服务（例如另一个插件还没 provide）。
- ACTIVE：可以 ctx.effect / 读 inject 到的服务。
- 卸载：fiber 的 disposer → _disposables 逆序执行（provide 的清理也在 effect 里）。


## 读ctx.xxx时发生了什么
```mermaid
flowchart LR
  A["ctx.myService"] --> B{Proxy get trap}
  B -->|target 自有字段| C["fiber / reflect 等"]
  B -->|props 里是 accessor| D["mixin：转发到 events.on 等"]
  B -->|props 里是 service| E["沿 fiber 父链 + isolate 作用域"]
  E --> F["fiber.store[name].value"]
  F --> G["getTraceable：调用方 Context 追踪"]
  G --> H["返回给插件"]

```

- reflect.props：这个名字是 service 还是 accessor（provide / accessor / mixin 写入）。
- reflect.store：真正实例挂在哪个 fiber、隔离域（symbol key）下。
- getTraceable：跨 fiber 调用时，this.ctx 跟当前调用方，不跟创建者。

子 Context 还有 extend / isolate / intercept：不改父容器，只改继承链上的 scope 或 intercept 配置。

## 插件在架构里通常做什么（Harness 视角）

```mermaid
flowchart TB
  subgraph plugin["一个 Harness 插件"]
    P1["declare inject: 依赖 ctx.llm, ctx.tools …"]
    P2["apply: 读配置、注册能力"]
    P3["ctx.provide('xxx', Service 子类)"]
    P4["ctx.effect / ctx.on 注册可逆副作用"]
  end

  P1 --> P2
  P2 --> P3
  P2 --> P4

  P3 --> Others["其他插件 inject 'xxx' 后自动加载"]
  P4 --> Teardown["unload 时自动拆 listener / 注销服务"]

```

Primer 里的五条可以压成一句：插件声明依赖 → Cordis 按服务就绪顺序加载 → 通过 provide 挂服务、通过 event 做横切、通过 effect 保证可卸载。

## DSH 多一层：Profile 只是「批量 plugin」
```mermaid
flowchart LR
  B1["dsh-base bundle"] --> Stack["按序叠加 patch"]
  B2["dsh-web / headless / …"] --> Stack
  Patch["cordis.patch.yml"] --> Stack
  Stack --> Boot["app-boot 启动根 Context"]
  Boot --> Loop["对每一行：ctx.plugin(entry)"]
  Loop --> Tree["整棵插件树 + 共享根 reflect.store"]

```

没有「内核补丁」路径：agent-loop、session、tools 本身也是插件，和你在 patch 里加的一行同级