# XSS输出编码：HTML属性上下文

- 环境：本地授权靶场(DVWA/自建PHP练习站)
- 前置：01-xss-reflected.md (正文上下文)

## 本次学习目标
清晰一点：为什么已经使用了输出编码```htmlspecialchars()```，依然存在XSS风险

答案不在函数本身，而是输出点所处的上下文以及输出编码的选择

## 1, 漏洞代码(示例构造，非DVWA源码)
```php
<?php
$name = $_GET['name'];
echo "<input type='text' value=' " . htmlspecialchars($name, ENT_COMPAT)
```
关键顶为以下三点：
|位置|事实|
|---|---|
|输出位置|`<input>`标签内部，`value`里|
|属性定界符|单引号`'`|
编码参数|`ENT_COMPAT`——将双引号`"`转义，但是不转义单引号`'`|

这三者叠加在一起时，有输出编码`htmlspecialchars()`存在依然可以被XSS突破，缺任何一个都不成立

## 2, `htmlspecialchars()`到底做了什么
默认转换五个字符(PHP8.1起还会额外转义单引号`'`，但**前提是你传了**`ENT_QUOTES`):
|字符|转义后的实体|ENT_COMPAT|ENT_QUOTES|ENT_NOQUOTES|
|---|---|---|---|---|
|`&`|`&amp;`|可以转义|可以转义|可以转义|
|`"`|`&quot;`|可以转义|可以转义|无法转义|
|`'`|`&#039;`/`&apos;`|无法转义|可以转义|无法转义|
|`<`|`&lt;`|可以转义|可以转义|可以转义|
|`>`|`&gt;`|可以转义|可以转义|可以转义|

`ENT_COMPAT`是**历史默认值**，不是“安全默认值”

它假设你的属性用双引号包裹——一旦代码使用单引号，输出编码这层防御直接失效。

## 3, 攻击机制(三步)
1. **找位置**：`name`被拼进`<input>`的`value`属性值，属性用单引号包裹
2. **看编码**：`ENT_COMPAT`只转义双引号。**单引号依然可以原样输出**
3. **判断是否突破**：单引号没被处理，则代表着可以提前闭合`value`，闭合后就可以追加一个**事件属性**

**机制链**：可控输入再输出属性内，定界符并没有被转义，就可以输入内容提前闭合并注入属性，以此触发JS指令

## 4, payload与生成的HTML
### 4.1严谨写法
攻击者输入(URL中`?name=`后内容)：
```php
内容' onmouseover='alert(1)
```
这样，拼接后生成的HTML会变成：
```html
<input type='text' value=' 'onmouseover='alert(1)'>
```
浏览器视角：
- `value`被空串闭合
- 后面多出一个完整的`onmouseover`属性，值是一段JS
- 鼠标移到输入框上出现`alert(1)`弹窗

### 4.2省略前引导写法
攻击者输入：
```php
onmouseover='alert(1)
```
生成：
```html
<input type='text' value='onmouseover='alert(1)''>
```

浏览器**容错解析**后同样可以执行，但是属性边界是混乱的(`value`的值变成了`onmouseover=`)，属于“碰巧能用”，不是构造正确

*注：是否掌握这一点的判断标准是能否解释每个引号属于谁*

### 4.3其他可用的属性上下文payload(思路相同)
```
' onfocus='alert(1)--配合autofocus
' onclick='alert(1)--需要点击
' onerror='alert(1)--如果是标签是 img 等可能加载失败
```
反射型XSS在`<input>`里选`onmouseover`最为常见；`onfocus`+`autofocus`更适合不需要交互的场景

## 5. 三个关键区分
### 5.1 PHP字符串定界符不等于HTML属性引号
```php
echo "<input type='text' value='" . ... . "'>"/

//外层的双引号是 PHP 的，负责“这是个字符串”，不会出现在最终HTML里
//单引号才是真正输出到浏览器的属性引号
```
**判断依据永远只有一个**：浏览器收到的那串HTML是什么样，而非PHP源码里长什么样

### 5.2 “被解析”和“被执行”是两码事
|类型|例子|浏览器行为|
|---|---|---|
|普通属性|`color='blue'`、`size='10'`|只改变输出内容外观，不会跑代码，属于解析|
|事件属性|`onmouseover`、`onclick`等|属性值是JS，会被执行|

注入的目的不是“插一个属性进去”，而是“插一个**事件**属性进去”

### 5.3 正文上下文和属性上下文对比

|对比项|正文上下文|属性上下文|
|---|---|---|
|输出位置|`<div>...<div>`之间|标签内部，引号包裹的属性值|
|攻击者目标|塞进一个新标签|闭合属性值，追加事件属性|
|关键字符|`<` `>`|**包裹属性值的那个引号**|
|有效防护|转义`<` `>`|**把双引号单引号全部转义**(`ENT_QUOTES`)|

## 6. 修复方案判断
**方案一**——`htmlspecial($name,ENT_QUOTES)`

```php
$name = $_GET['name'];
echo "<input type='text' value='" . htmlspecialchars($name, ENT_QUOTES) . "'>";
```

这个方案有效；单引号被转义为实体，这样使得攻击者无法提前闭合`value`，追加的事件属性就会被当成**值的一部分**而不是命令或标签继而不会区解析或是执行

生成的HTML为(payload为`'onmouseover='alert(1)`)：
```html
<input type='text' value='&#039; onmouseover=&#039;alert(1)'>
```

整条都是`value`的值，没有新属性产生

**方案二**——`str_replace('<script>',' ',$)`+`ENT_COMPAT`

```php
$name = str_replace('<script>', '', $_GET['name']);
echo "<input type='text' value='" . htmlspecialchars($name, ENT_COMPAT) . "'>";
```

这个方案无效，有两个原因：
1. **过滤对象错了**：这次的payload根本没有用到`<script>`的标签，输入验证彻底落空
2. **编码参数错了**：`ENT_COMPAT`不会转义单引号，闭合仍然成立

## 7. 边界：`ENT_QUOTES`并不是万能的
输出编码`htmlspecialchars`只负责"**HTML语境下的字符转义**"，换到以下输出点，输出编码一样挡不住：
|输出上下文|为什么输出编码失效|正确做法|
|---|---|---|
|`<script>`内部|不解析HTML实体，`alert(1)`依然是合法JS|用`json_encode`+避免拼进JS；不要反射到脚本中|
|`href`/`src`|转义了引号也挡不住`javascript:alert(1)`|协议白名单：只允许`http`/`https`|
|**无引号属性**<input value=xxx>`|空格、`/`、`onmouseover`等即可切开属性|**属性必须加引号**+转义|
|`on事件`属性内部|实体会被HTML解码之后交给JS引擎|完全不去反射用户输入|
|`<textarea`/注释内|解读规则特殊|单独处理|

***所以防御是按上下文选择合适的工具，而不是找一个函数一招打天下***

## 8. 总结
1. **输出编码要看上下文**——同一个输出编码换个位置就从防护变成花瓶摆设
2. **"被解析"和"被执行"是两码事**——普通属性只被解析，事件属性才被执行
3. **分析固定三步走**：**位置、编码、能否突破**，而不是靠感觉
4. **看代码时永远记得站在浏览器视角**——PHP定界符不是HTML引号，最终生效的是浏览器收到的那串文本
