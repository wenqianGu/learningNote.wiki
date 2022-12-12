### console log 的错误
* 'apan' / 'tr''td' error 提醒
  * 因为JSX检查语法
  * HTML 容忍度较高，不校验错误 
* JSX里面
  * <>尖括号包起来都是HTML片段
  * {}花括号包起来的都是JS片段 
* JSX falsy值不会被渲染出来
  * boolean(true/false), null, undefined 都不会被渲染出来
  * 0 会被渲染出来 
  * {} ->空的object会报错 
  * [] 空的Array不会被渲染出来 
```jsx
const Page = () => {
  //写法3 推荐写法
  return (
          <div className="pages">
            {page === 'HOME' && (<HomePage/>)}
            {page === 'RESUME' && (<ResumePage/>)}
            {page === 'SERVICES' && (<ServicesPage/>)}
            {page === 'CONTACT' && (<ContactPage/>)}
            {page === 'BLOG' && (<BlogPage/>)}
          </div>
  )
}
```

#### JSX里面的双引号和单引号 
* HTML 里面给的是“” 只要是attribute的值，永远都是双引号“”
* JS里面是“”(市场占用率20%多) 或者 '' （市场占有率70%） ->根据项目要求，要统一；
* 在HTML里面写JS，用{} 括起来。

### 遇到可以
* function b c 都有一个变量，永远相等的话;
*  把变量提出去，然后作为变量传回来

```jsx
const a = () => {
    const s = 'ABC';
    b(s);
    c(s);
}

const b = (s) => {
    console.log(s);
    // const s = 'ABC';
}

const c = (s) => {
    console.log(s);
    // const s = 'ABC';
}
```

## Components 怎么传参？
#### props -> 以object的方式传递参数
* 把所有的attribute当作一个object传递给page，称之为props
```jsx
<Header argument={page} foo="bar" name="Lisa GU" />
```
* 拿到props之后，可以在props里面拿到相应的东西
```jsx
const Page = (props) => {
    const {argument} = props;
    props.foo;
    props.name;
}
```
* 按照 key value的形式传参
* HTML attribute： 永远是 key value => object {}
* such as key value; className = "main"
```jsx
const App = () => {
    const page = 'HOME';
    return (
        <div className="container">
            <Header argument = {page} /> // pass page to header as arg
            <Page argument = {page}/>  // pass page to Page as arg
            <Footer />
        </div>
    );
}

```
* Header / Page 怎么接收参数？
   * 解构 
   * component 传参的方式叫做props 
```jsx
const Page = (props) => {
    const {argument:page} = props;
    //写法3 推荐写法
    return (
        <div className="pages">
            {page === 'HOME' && (<HomePage/>)}
            {page === 'RESUME' && (<ResumePage/>)}
            {page === 'SERVICES' && (<ServicesPage/>)}
            {page === 'CONTACT' && (<ContactPage/>)}
            {page === 'BLOG' && (<BlogPage/>)}
        </div>
    )}
```

## React States 
### Webpack devServer 
* 启动一个服务器，自动刷新 显示在页面上
* 类似于 liver server 

* Step 1. npx webpack serve 
* Step 2 index.html -> script 
* DevServer 检测到代码有改动，把代码扔到内存里面 
  * 打包的结果会仍到一个网站 
  * 打包的js
  * http://localhost:8080/webpack-dev-server
* 所以需要html plugin
  * 在index.html页面，script改成
```jsx
<script src="webpack-dev-serve/main.js"></script>
```
* dist/main.js 是在什么情况下产生的？
  * npm run build（webpack）的时候产生的 
* webpack server - dev server automatically rebuild and recompile on change
  * 所以build的刚在哪里呀？ 
  * 是否继续放在dist/main.js??? 
  * 修改任何内容，都不工作 ->新的 js 不工作 ->是不是dev server出问题了
  * dev server 如果没出问题，打包出来的js就没有问题 
  * 其实前端的JS就包括两个部分，1. 打包 2. 引用 可以一步步校验
    * 验证引用是否有问题
      1. 在dev server的情况下，删除了index.html里面的dist/main.js ->页面不加载，js不存在
      2. 所以要去寻找，dev server打爆出来的结果在哪里？ 
      3. If you're having trouble, navigating to the /webpack-dev-server route will show where files are served. For example, http://localhost:9000/webpack-dev-server.
      4. https://webpack.js.org/configuration/dev-server/
      5. webpack-dev-server/main.js -> console 报错 不是合法的JS
      6. main.js ->http://localhost:8080/main.js
      7. 所以index.html里面的script 的src不需要使用步骤5路径。
* npm run build 还工作不？ 
  * index 里面的引用的js 文件 、 <script src="main.js"></script>
  * 外层根目录下的index.html 不工作了 -> 把index.html / main.css 拷贝到dist下面，就工作了
  * 如果不拷贝的话，应该如何操作 
    * 在index.js 里面import ‘./main.css’; -> 在index.html里面删除css的引用 ->同一放到js文件里面管理
    * 交给webpack管理 maintainable
    * 再拷贝index.html到dist下面，就可以直接查看页面了
  * HtmlWebpackPlugin -> 可以不拷贝html 
    * https://github.com/jantimon/html-webpack-plugin
    * 打包的时候，在dist下面自动生产index.html页面
```jsx
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
module.exports = {
    mode:'development',
    entry:'./index.js',
    module:{
        rules:[
            {
                test:/\.m?js$/,
                use:{
                    loader:'babel-loader',
                    options:{
                        presets:['@babel/preset-react']
                    }
                }
            },
            {
                test: /\.css$/i,
                use: ["style-loader", "css-loader"],
            }
        ]
    },
    devServer: {
        static: {
             directory: path.join(__dirname, ''),
        }
     },
    plugins: [
        new HtmlWebpackPlugin()
    ]
}
```

* Error:  Uncaught Error: Target container is not a DOM element.
  * HTML 页面不知道绘制在那个DOM element上面
  * 修改webpack.config.js 
```jsx
plugins: [
        new HtmlWebpackPlugin({
            template: 'index.html',
        }),
    ]
```

#### "key" props
* Warning: Each child in a list should have a unique "key" prop.
* 只需要在header.js页面做如下的修改 
  * React Virtual DOM 虚拟DOM
  * JSX -> HTML ->DOM  怎么把JSX文件，渲染成HTML，然后绘制到DOM上
  * 当项目非常大的时候，比如binance，会非常考验浏览器的性能 
```jsx
<div className="navbar">
                    { navbarItems.map((navbarItem) => (
                      <a
                          key ={navbarItem.key}
                          className={getNavbarItemClassName(navbarItem.key)} href={navbarItem.value}>
                          {navbarItem.value}
                      </a>
                    ))}
  
                </div>
```

### Virtual DOM 虚拟DOM
1. 出现的原因
* 浏览器性能瓶颈 - 例如Binance 网站需要实时更新很多数据，每分每秒
* HTML开发的初衷，方便美国军方更方便快捷的分享文档， markup language -> 跟world文档比较类似 ->快速的写文档，分享给别人来看
* 文档(wikipedia) 进化成为Applicaiton 
* 文档的情况下，不需要考虑页面刷新问题，页面动态效率的问题 
* Applicaiton ->页面的每一帧都在改变， -> HTML 能不能实现这个功能？ 
* HTML无法支持这么高校的复杂的UI绘制工作  ->所以之前并没有专门的前端程序员的 

2. AngularJS -> 提出来了Declarative, component的概念，才出现前端开发
* Angular JS 在三年时间内迅速衰败 ->由于性能问题 
* 成功把IT行业划分为前端和后端
* Angular 没有考虑浏览器性能问题，有任何页面改动 刷新整个页面 （update 100%） ->导致了性能问题 

3. React 
* HTML like -> Virtual DOM -> 浏览器DOM
* 有任何页面的改动，React会绘制虚拟DOM ->比较浏览器DOM ->拿到差异 ->只更新差异部分 (update 1% or 3% or 100%)
4. 绘制虚拟DOM的时候，React是否会混乱 （key）
* list的时候，不知道是那一个
* Key 在list里面必须是唯一的，可以解决混乱问题 
* Each child in a list should have a unique "key" prop
  * 没有key的情况下，要制造key
  * 如果是后端取数据，那就一定有key， 数据里面是有primary key的
  * 如果实在没办法，那就用index，但是是非常大的性能隐患 
```jsx
{navbarItems.map((navbarItem) => {
<a
key = {navbarItem.key}
className = {`navbarItem ${page === navbarItem.key && 'navbarItem--avtive'}`}
href ={navbarItem.value}
>
{navbarItem.value}
</a>
})}
```

### 学习途径
* GOOGLE
* Stack overflow
* React getting started 
  * https://zh-hans.reactjs.org/docs/getting-started.html
* Webpack getting started 
  * https://webpack.js.org/guides/getting-started/

####  Styled component ->props
* stype component根据不同的条件，去渲染不同的样式
* props -> styled component -> 是一个component ->一定会有props
* component 传一个active = {page === navbarItem.key} // 传一个true false的
* 在styled component里面可以通过 ${} -> 接受props，是一个回调函数
```jsx
 ${(props) => {
        console.log(props);
    }} 
// {active: true, href: 'Home', children: 'Home', theme: {…}}
// active: true
// children: "Home"
// href: "Home"
// theme:
```
* styled component 
```jsx
&::after {
 width: ${(props) => props.active ? '24px' : '0'}; 
 // width: ${({active}) => active ? '24px' : '0'}; 
}


  ${(props) => {
       const  {active} = props;
        console.log({active});
        console.log(props.active);
    }}
```

* 页面导航的切换 
  * 一个遍历 let page = 'BLOG';
  * 一个variable，相应的button点击后，可以更改赋值，实现页面和导航的自动切换
    * 如何click
    * 如何赋值 
* 在 Header.js 里面 <NavbarItem> -> 增加onClick（）
  * camelCase
  * pass javascript function 

  ```jsx
  <Flex>
                    {navbarItems.map((navbarItem) => (
                        <NavbarItem
                            onClick = { () => {
                                console.log('ON CLICK');
                                //非常简单的js的assignemnt过程，react没有参与，不知道如何修改Virtual DOM
                                page = navbarItem.key;
                                console.log(page);
                            }}
                            key = {navbarItem.key}
                            active={page === navbarItem.key}
                            href={navbarItem.value}
                        >
                            {navbarItem.value}
                        </NavbarItem>
                    ))}
                </Flex>
  ```
  * 正常赋值了，但是页面没有切换 -> STATE 、Virtual DOM的比较 
  * reconsoliation/协调 React 虚拟DOM的比较过程 
    * 所有UI 相应的更改，都需要通过React 
    * 这样React 才能去做VDOm的 reconsoliation 
  * 把page整个变量，通过props，从App 传到 Header 
#### REACT STATE
  * React 需要知道当前组件的状态是什么，才能根据当前的状态做相应的渲染 
  * React需要知道状态发生了改变，才能触发协调 reconsolidation
  * Function component -> 通过声明Function 来创建的组件 
  * 但是 Function component 无法持久化状态 
  
  1. 持久化保存值的概念 
  * 当我在代码中需要一个地方去持久化保存可更改的值的时候？
    * 我需要的东西是什么？ 
  * 需要OOP / object oritented 之后 才有instance的概念 
    * instance -> instance.property 
    * instance的属性和状态是可以持久化保存
  * STATE是一个需要保存的，持久化的值； 
2. Class Component 
* 返回一段JSX片段  -> Function直接返回JSX片段 return {()}
* 调用Rect.Component里面的method render 
* 需要在render里面去return 一段JSX 片段 
* 下面的class component 等同于下面的function  component 
  * 一个react 组件，返回一段 JSX片段，或者通过render 返回一个JSX片段 
  * class component 持久化一个值 
```jsx
class App extends React.Component {
  constructor(props){
    super(props);
  }
  render(){
    let page = 'BLOG';
    return(
    <div className="container">
            <Header page = {page} />
            <Page page = {page}/>
            <Footer />
        </div>
    );
  }
}
```

* Function component
```jsx
const App = () => {
    let page = 'SERVICES';
    return (
        <div className="container">
            <Header page = {page} />
            <Page page = {page}/>
            <Footer />
        </div>
    );
}

```
### Reat setState;
```jsx
class App extends React.Component {
    constructor(props) {
        super(props);
        // 在react里面，通过声明一个state来保存一个持久化的变量 
        // 初始化的state page的值是blog ， 通过更改state的值，来修改绘制的页面；
        this.state = {
            page: 'HOME',
        };
        this.handlePageChange = this.handlePageChange.bind(this);
    }
    // class component里面可以写method
    handlePageChange(newPage) {
        this.setState({
            page:newPage,
        })
    }

    render() {
        const { page } = this.state;
        // 这里只是简单的标准的JS赋值，这里没有React的参与 
        // React 就不知道需要去做协调，去更新结果 
        // this.state.page = 'RESUME';
        // 怎么让给react 参与进来？ 
        // React -> setState 
        // 把this.state 更新到最新值；
        // 执行协调（reconsolidation）更新内容

        return (
            <div className="container">
                <button onClick={ () => this.handlePageChange('SERVICES')}>Setp page state to Services</button>
                <Header page={page} />
                <Page page={page} />
                <Footer />
            </div>
        )
    }
}

```

### 传递函数
* 函数是平头老百姓
* 把函数当成一个props 传递给其他的page 
* App.jsx多传递一个props,给<Header />
* Uncaught TypeError: Cannot read properties of undefined (reading 'setState')
* this -> no caller of the method (onPageChange) 
* 当我们在页面Header.js里面调用 onPageChange的时候，找到App.js 页面，但是找不到caller ，解决办法
  * 箭头函数
  * this.handlePageChange = this.handlePageChange.bind(this) ->永远指向当前的this； 无论caller是谁，