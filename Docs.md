<br>

<h3 align="center">ProtoJS 使用说明</h3>

<br>

1) 下载proto.js文件

```bash
git clone https:\/\/gitee.com/chuan_fu/protojs.git
```
或者：

```bash
git clone https:\/\/github.com/protomjs/protomjs.github.io.git
```

2) 引入proto.js

```javascript
import { Proto,__,ref,Router,query,pro } from "./proto.min.js"
```

<br>

| [H5演示地址](https://protomjs.github.io) |
|-----|

<br>

###### \_\_取代this，在methods的函数中调用全局属性，都需要使用\_\_而不是this

##### created() 生命周期钩子函数

###### created的参数只能在不使用Router路由的情况下进行，单页应用无法通过钩子函数调用GET参数。created参名紧跟随GET参名。顺序没有限制。默认类型：String。

##### onLoad() 生命周期钩子函数

###### onLoad生命周期钩子函数，为主运行挂载函数。也包括对methods中的函数调用和全局属性调用都可以从这里开始。

##### mounted() 生命周期钩子函数

###### mounted 在 created 之后 onLoad 之前被加载。所以刚好渲染完成可以操作Dom。但render函数没有完全渲染完成。需要谨慎使用。

```html
<script type="module">
	import { Proto,__,ref,Router,query,pro } from "./proto.min.js";
	new Proto({
		el:"#app",
		data() {
			return {
			}
		},
		created( nickname ){
			console.log(`https://example.com/?nickname=${nickname}`);
		},
		mounted(){

		},
		onLoad(){
			this.start();
		},
		methods:{
			start(){
				console.log('Running...');
			}
		}
	})
</script>
```

##### \_\_属性监听

```javascript
// 属性监听完全跟vue使用一样。
setTimeout(function(){
	__.title = "proto.js";　
},5000)

out.$watch("title",function(newVal,oldVal){ // 属性名称，function( 新值, 旧值 )
	console.log(newVal,oldVal); 
}); 
```

###### 按理说Proto,\_\_,ref,Router,watch这五个对象可以在\<scrpit\>\<\/script\>内import下任何地方使用，
也就是说\_\_可以在Proto中被调用，也可以在watch中被调用。所以它的全局远超于VueJS的限制。
在ProtoJS中\_\_全局属性没有任何限制条件。
你只需要理解，\_\_不是Proto对象的绝对成员属性的绝对全局共享属性。

##### Router：

###### 内置的路由，适用于单页应用。Router文档有介绍使用方法。

```html
<a href="#/">首页</a>
<a href="#/about">关于</a>
<a href="#/user/123">用户详情</a>
<a href="#/login">登录</a>
<!-- 容器 -->
<div id="router-view"></div>

<script>
	// 1. js创建路由
	const Home = '<div>Home</div>';
	const About = '<div>About</div>';
	const UserDetail = '<div>UserDetail</div>';
	const Login = '<div class="max-w-md mx-auto mt-10">Login</div>';

	// 2. 配置路由表
	const routes = [
		{ path: '/', component: Home, meta: { title: '首页' } },
		{ path: '/about', component: About, meta: { title: '关于' } },
		{ path: '/user/:id', component: UserDetail, meta: { title: '用户' } },
		{ path: '/login', component: Login, meta: { title: '登录' } } 
	];
	// 3.调用router
	Router(routes)

	// 4. 路由可以配合点击事件获取GET参数
	console.log(query(window.location.href))
</script>
```

##### ref获取dom

```html
<div ref="refs" ></div>

<script>
	console.log(ref.refs)
</script>
```

##### 指令集：

- v-if
- v-for
- v-bind
- v-model
- v-show
- v-html
- click
- mouseover
- 插值指令{{}}

###### v-for同级标签，可以使用v-if，但在使用v-if需要注意，v-for内层的v-if跟外层的普通v-if指令处理方式是不一样的，内层v-if实际上是一种类似的虚拟出来的另一种if语句。所以在使用内层v-if时，双引号中不能有空格v-if="key==0"。而外层v-if必须有空格v-if="ok == 1"

```html
<ul>
	<li v-for="user in list" v-if="key==0"></li>
</ul>
<ul>
	<li v-for="user in list" v-if="user!=''"></li>
</ul>
```

###### v-for指令包含一个隐含key，也就是说可以使用插值指令{{key?"y":"n"}}或表达式来使用他们。

##### v-if：

###### 支持条件判断、支持运算符、基本都支持、条件分支语句。

```html
<div v-if="ok < 2">Hello</div>
```

##### v-else：

###### v-else 语句,否则执行。条件分支语句。

```html
<div v-if="true === 1">1</div>
<div v-else>2</div>
```

##### v-else-if：

###### v-else-if语句。条件分支语句。

```html
<div v-if="true === 1">1</div>
<div v-else-if="false === 0">2</div>
<div v-else>3</div>

<!-- 或者 -->
<div v-if="true === 0">1</div>
<div v-else-if="false === 0">2</div>
<div v-else-if="false === 0">3</div>
<div v-else>4</div>
```

##### v-bind：

###### 绑定属性，也支持三目运算符

```html
<div v-bind:class="style ? style : 'css'">Hello</div>
```

###### v-bind指令在写三目运算符时，注意留空格位，如：style ? style : 'css'，如果不留空格style?style:'css'这样的错误的。

##### v-model：

###### 获取输入标签的值，支持input、textarea，textarea支持换行符。v-model指令防止XSS攻击，转存数据时需要对 ` \ 两个字符转义回来。否则存储的内容为转义字符。

```html
<input  v-model="str1">
```

```html
<textarea v-model="str2"></textarea>
```

##### v-show：

###### 布尔类型，true 或者 false。为false时，不显示；为true时，显示。

```html
<div v-show="true">Hello</div>
```

##### v-html：

###### 输出一段html

```html
<div v-html="html"></div>
```

##### v-cloak指令：

###### 控制插值指令不闪烁问题。v-cloak需要配合css来使用。

```html
<style>
[v-cloak]{
	display: none;
}
</style>

<div v-cloak></div>
```

###### 以上示例：可完全避免页面闪烁的问题。

##### v-text指令：

###### 文本插值指令

```html
<div v-text="value"></div>
```

##### 鼠标事件绑定

##### click

###### 点击事件

```html
<button  click="output(2,val1,val2)">点击事件</button>
```

##### mouseover

###### 移入事件

```html
<button  mouseover="output(2,val1,val2)">移入事件</button>
```

###### 更多的事件绑定，需要也可自行在proto.js中加入，也就是说框框已做好，只等你往里面填充功能，作者已填入两个事件。其它的你可以看着搞。

##### dblclick：

###### 双击事件。

```html
<button dblclick="output()">双击事件</button>
```

##### change：

###### 输入框失去焦点事件。

```html
<button change="output()">输入框失去焦点事件</button>
```

##### scroll：

###### 滚动事件。

```html
<button scroll="output()">滚动事件</button>
```

###### 事件也可以使用@符号，如：

```html
<div @click="output()">点击</div>
```

##### v:on 自定义事件

```html
<div v-on:auxclick="output()">自定义事件</div>
```

##### 插值{{}}：

###### 支持三目运算符、运算符、函数调用等

```html
<div>{{title}}</div>

<div>{{title ? title : "html"}}</div>

<div>{{list.length+1}}</div>

<div>{{new Date()}}</div>
```

##### components

###### 组件、插槽

##### computed

###### 属性计算

```html
<div>{{ reversedMessage }}</div>

<script type="module">
import { Proto,__,ref,Router,query,pro } from "./proto.min.js";

new Proto({
	el:"#app",
	data() {
		return {
			message:"hello",
		}
	},
	computed: {
	// 计算属性的 getter
		reversedMessage: function () {
			return __.message.split('').reverse().join('');
		}
	}
})
</script>
```

```html
<slot></slot>

<script type="module">
import { Proto,__,ref,Router,query,pro } from "./proto.min.js";
import { badge } from "./badge.js";

new Proto({
	components:{
		slot: badge
	},
	el:"#app",
	data() {
		return {
		}
	}
})
</script>
```

##### 自定义指令 directive 钩子方法。

###### 自定义指令以 v- 为前缀。只能加一个"-"。比如：v-proto、v-demo，Proto.directive为静态方法。由于先加载静态方法再加载Proto类构造方法。所以暂不支持获取属性。

```html
<script>
import { Proto,__,ref,Router,query,pro } from "./proto.min.js";

Proto.directive( 'proto', function( el, binding ){
	el.innerHTML=binding.value;
	el.style.color="red";
	el.style.backgroundColor='aliceblue';
});
</script>
```

##### Request HTTP请求：

##### POST示例：

```html
<script>
pro.request({
	url: 'http://',
	header: {
		'Content-Type': 'application/x-www-form-urlencoded'
	},
	method: 'POST',
	data: { name: "" },
	success: (res) => {
		console.log(res.data);
	},fail: (err) => {
		console.error(err.errMsg);
	}
})
</script>
```

##### GET示例：

```html
<script>
pro.request({
	url: 'http://',
	header: {
		'Content-Type': 'application/x-www-form-urlencoded'
	},
	method: 'GET',
	success: (res) => {
		console.log(res.data);
	},fail: (err) => {
		console.error(err.errMsg);
	}
})
</script>
```

##### 示例代码：

```html
<!-- 示例代码 -->
<script type="module">
	import { Proto,__,ref,Router,query,pro } from "./proto.min.js";
	new Proto({
		components:{
			
		},
		el:"#app",
		data() {
			return {
				list:[
					"hello",
					"world"
				],
				title:'Proto.JS',
			}
		},
		created(){
			document.title=this.title;
		},
		onLoad(){
			this.p();
			//__.p();
		},
		methods:{
			p(){
				console.log(`${__.list[0]} ${__.list[1]}!!!`);
			}
		}
	})

</script>
```
<br>