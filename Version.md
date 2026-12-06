<br>

<h3 align="center">修复的问题</h3>

<br>

```
v1.0.6.dev+
[ok] 1. 修复同级标签使用 v-for 指令，不能同时使用 v-if 的问题。
[ok] 2. 修复轮询函数，静态标签不刷新的问题。
[ok] 3. 去除 Router 函数中错误的 title 标签赋值。
[ok] 4. 封装 Router 函数，弃用 Router 类，改为 RouterController。
[ok] 5. 增加 watch 属性监听钩子函数。
[ok] 6. 增加 Components 组件、插槽。
[ok] 7. 完善 Components 功能、限制 components 各种报错问题。
[ok] 8. 增加 dblclick、change、scroll 三个鼠标事件处理。

v1.0.7.dev+
[ok] 1. 增加 GET/POST HTTP 请求。
[ok] 2. Components 组件导致在谷歌浏览器报错重现 BUG，已修复。
[ok] 3. 暴露一个 query 函数，方便处理 GET 参数。
[ok] 4. 增加 v-cloak 防闪烁指令。
[ok] 5. 增加 v-text 插值指令。
[ok] 6. 修复 v-cloak 指令依然闪烁问题。
[ok] 7. 修复 Components 插槽放入网页开头影响到其它 dom 节点。
[ok] 8. 修复自定义 el 出现的错误。 

v1.0.8.dev+
[ok] 1. 修复 el 不能选取 class 标签的问题。
[ok] 2. 统一标准使用 ES6 语法。
[ok] 3. 修复一条 if 语句爆出的巨雷。
[ok] 4. 消灭多余的“依娃”，减少性能开销，使ProtoJS更加健全。
[ok] 5. 修复所有鼠标事件指令集也可以使用如：@click、@scroll。
[ok] 6. 修复事件指令->回调函数的参数类型推导。
[ok] 7. 修复 textarea 标签不能换行的问题。
[ok] 8. 修复 v-model 指令，预防用户无感知 XSS 攻击。

v1.0.9.dev+
[ok] 1. 提升 ProtoJS 性能，使用 requestAnimationFrame 取代 setTimeout。
[ok] 2. 移除 watch, 改为 $watch，使用方式跟VueJS完全一样。
[ok] 3. 增加 computed 属性计算对象，使用方式跟 vue 的 computed 一样。
[ok] 4. 消灭三个“伊娃”，还剩三个，必须消灭到只剩一个为止。绝对不能让“伊娃”蔓延。
[ok] 5. “伊娃” 已全部消灭，只剩一个。目标已达成。
[ok] 6. 修复 v-bind 指令内置的三目运算符规则。
[ok] 7. 增加 v-else-if、v-else 条件分支语句。
[ok] 8. 增加 @right 右键点击指令。

v1.1.0.dev+
[ok] 1. 增加 directive 自定义指令。自定义指令主要作用是获取、操作Dom元素。以及获取绑定的属性和值。
[ok] 2. 增加 AST 解析、分析、代码重新组合的功能，专门解决防止 XSS 攻击。
[ok] 3. 增加 mounted 生命周期钩子函数。
[ok] 4. 增加 v-on 自定义事件指令。
[ok] 5. 修复onLoad钩子弹窗时渲染停止[严重]，排查后得知，是一个异步回调的问题。钩子跟渲染器不能同步执行。需要错开还不能多线程执行。
[ok] 6. 修复 XSS 漏洞，防止注入风险，已修复。
[ok] 7. 修复 directive 自定义指令内存泄漏问题。
[ok] 8. 修复 v-for 同级标签中的v-if指令跟内层 v-if指令 的缺陷。
```