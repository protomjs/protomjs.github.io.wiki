<br>

<h3 align="center">功能详情介绍</h3>

<br>

- 声明式渲染：通过模板中的指令控制 DOM。
- 响应式系统：通过代理属性来实现数据驱动的视图更新。
- 单页应用能力：内置路由和 HTTP 请求支持。
- 安全性：内置了解析器以防止非法的 JS 代码执行。

1. 头部信息与全局预处理 (Initial Script)

    _初始化脚本：
        在页面加载时立即执行（IIFE）。
        指令标准化：遍历 DOM 元素，将 Vue 风格的指令属性（如 v-if, @click, v-cloak）重命名为内部识别的属性名（如 if, click, vcloak），以便后续处理。
        样式注入：为 v-cloak 指令添加默认 CSS，防止组件未加载前闪烁。_

2. 核心组件类 Proto 

	_框架的基本单元，类似于 Vue 中的实例。_

    _构造函数 (constructor)：
        接收配置对象 \_object（包含 data, methods, el 等）。
        初始化数据 (\_data)，提取生命周期钩子 (\_created, \_init)。
        注册方法 (\_func)，将 methods 映射到实例上。
        调用 render 渲染视图，建立 VDOM (\_json_temp, renders)。
        绑定引用 (\_ref)，处理动态指令 (\_directive)。
        启动主循环 requestAnimationFrame(\_st\_out\_) 用于监听状态变化。
    数据处理：
        data()：将 options.data() 返回的对象平铺到实例属性中，方便模板访问。
        $watch()：使用 Object.defineProperty 实现简单的依赖观察，当属性变更时触发回调。
    生命周期：支持 created 和 onLoad 钩子。_

3. 模板编译系统 (Template Compiler) 

	_负责将 HTML 模板字符串转换为可执行的渲染函数。_

    _词法分析 (tokenize)：
        将模板字符串切分为 Tokens（文本、插值、标签开始/结束）。
        处理特殊指令：如 v-if, v-for, v-model, 事件绑定等。
    代码生成 (generateCodeFromTokens)：
        根据 Tokens 生成 JavaScript 代码片段。例如，遇到 {{ variable }} 会生成输出变量的代码；遇到 v-if 会生成条件判断语句。
        包含复杂的逻辑处理器（如 handleVIf, handleVFor, handleOnClick），用于构建带有指令属性的渲染代码。
    编译入口 (compile)：
        调用 tokenize 和 generateCodeFromTokens，最终封装成 new Function 形式的渲染函数。
        生成的代码在 with(data) 上下文中执行，模拟 Vue 2.x 的数据上下文行为。_

4. 虚拟 DOM 与渲染引擎 (Virtual DOM & Rendering)

    _基础构建符：
        h(tag, props, children)：创建虚拟节点 (VNode) 的工厂函数。
        text(str)：创建文本 VNode。
    真实 DOM 操作：
        createDom(vnode)：递归地将 VNode 转化为真实的 DOM 节点。
        renders(vnode, container)：清空容器并将新 DOM 插入（全量更新）。
        patch(...)：核心差异算法。对比新旧 VNode，只更新发生变化的部分（如属性变更、子节点增删替换），以提高性能。
    主更新循环 (\_st\_out\_)：
        利用 requestAnimationFrame 持续运行。
        检测事件统计标志 (event\_stats)，触发相应的事件处理函数 (events)。
        更新模型数据 (vmodel())，缓存状态。
        重新生成 VNode 并调用 patch 进行 DOM 修补。_

5. 路由系统 (Router)

    _RouterController 类：
        基于 Hash 路由 (window.location.hash) 实现前端 SPA 路由。
        维护路由表 (routes)，匹配路径参数。
        支持前置守卫 (beforeEach)。
        渲染目标组件到指定容器 (router-view)。
    Router 函数：快捷方式，用于初始化路由器并设置页面标题。_

6. 网络请求模块 (proRequest) 

	_封装了浏览器原生的 fetch API。_

    _功能：
        支持 GET, POST, PUT, DELETE 等方法。
        自动处理 URL 查询参数和 JSON Body。
        包含超时控制 (timeout)。
        支持拦截器 (interceptors)：允许在请求发送前或响应处理后修改数据。_

7. JS 词法解析器 (Parser Block)

    _用途：在该框架中，它被用于安全地解析和验证模板表达式。
        例如在 buildVNode 函数中，通过 parseModule 来检查模板内使用的 JavaScript 表达式是否合法。
    关键部分：
        TokenTypes / KeywordDescTable：定义关键字和符号的类型映射。
        Parser 类：执行实际的解析流程，包括词法扫描 (scanNumber, scanString, scanIdentifier) 和语法树构建。
        errorMessages：定义了解析错误提示。_

8. 辅助工具函数

    _HTML 处理：escapeHtml, decodeHtmlEntities 用于 XSS 防护和字符编码转换。
    DOM 转换：domToJson 将 DOM 树转为 JSON 对象，jsonToHFunction 将其转为 h 函数调用链。
    正则/标识符处理：大量的 Unicode 查找表和处理函数用于正确识别 JS 标识符（如 \_ 开头，Unicode 字符等）。_


<br>

<br>