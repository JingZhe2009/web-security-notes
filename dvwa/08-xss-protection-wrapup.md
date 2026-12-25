# XSS 防护面收口-JS(07补充)

> 本篇为`07-xss-js-context.md`(`XSS 输出编码：JS(JavaScript)上下文`)的收尾：将JS上下文的防护讲完，并补上URL上下文，最后用表格总结四种上下文收尾

## 一、JS上下文防护

### 1.1 `htmlspecialchars`为何“碰巧”能用

`htmlspecialchars($s, ENT_QUOTES)`将单引号`'`转义为`&#039;`、双引号`"`转义为`&quot;`

关键在于：**`<script>`标签里的内容HTML解析器不解码实体，于是直接交给了JS引擎**；所以JS引擎看到的是`&#039;`这六个文本含义的字面字符，而不是一个引号——这就导致字符串不会提前闭合

```
?name=';alert(1); //

//经过htmlspecialchars→被转义为&#039;→payload变成：&#039;;alert(1);//
//字符串内容是：&#039;;alert(1);// ，全程没有闭合
```

### 1.2 然而，这并不是正确答案
1.1提到的方式之所以能防住，是因为它靠的是“JS引擎不解码HTL实体”这一**巧合**，并不是它为JS而设计
|问题|说明|
|---|---|
|**语义错配**|用HTML的规则处理JS数据，输出的是HTML实体而不是JS字面量|
|**二次解码**|这段数据如果被JS提取再塞入`innerHTML`，那么原本的`&#039;`会在HTML层解码回`'`，第二次进入JS时就成真引号了|
|**不处理JS特有字符**|换行再单引号字符串里不合法，语法会报错|

> **一个要澄清的误区**：不是"`\` 能绕过 `htmlspecialchars`"

> `htmlspecialchars` 根本不用反斜杠转义，输入 `\'` 出来是 `\&#039;`，JS 里 `\&` 不是合法转义、退化成 `&`，剩 `&#039;`，照样不闭合

> 反斜杠绕过针对的是**手写反斜杠转义**（`str_replace("'", "\\'", $s)`）：输入 `\'` 变成 `\\'`，`\\` 是字面反斜杠，后面那个 `'` 直接闭合——**这才叫绕过**。两种东西别混着记

### 1.3 `json_encode`才是正解

`json_encode`是按照**JS的规则**进行编码，输出合法的JS字面量：

```php
json_encode("a'b\"c\\d")

//→"a'b\"c\\d"
```

- `"`变成`\"`
- `\`变成`\\`
- 换行变成`\n`

一次性堵死JS字符串里所有的坑

### 1.4 `json_encode` 不会转义`<`和`>`

而**HTML解析器在找`</script>`时根本不看JS字符串状态**——看到`</script>`就认为脚本结束，所以payload输入：
```php
$name = '</script><script>alert(1)</script>';
```
就能让`json_encode`失效，但这是HTML层的问题，所以需要加一个/flag：`JSON_HEX_TAG`

`JSON_HEX_TAG`可以把`<`和`>`分别转义为`\u003C`和`\u003E`

所以修复后的代码大概长这样：
```php
echo '<script>var name = ' . json_encode($name, JSON_HEX_TAG) . ';</script>';
```
> **注**：PHP的`json_encode`默认会把`/`转成`\/`，所以`</script>`默认会变成`<\script>`，**在PHP里默认已经挡了一层了**

## 二、URL上下文防护

### 2.1 危险不在定界符，在协议

`javascript:`伪协议——攻击者**不需要闭合任何引号或定界符**，输入**`javascript:alert(1)`，浏览器看到开头的`javascript：`就把后续内容视作JS执行。同类型的危险协议还有`data：`、`vbscript：`

```php
echo '<a href="' . htmlspecialchars($_GET['url'], ENT_QUOTES) . '">链接</a>';
```

`htmlspecialchars`在这里**完全无效**——因为根本没有引号需要闭合，`javascript:alert(1)`里一个特殊字符都没有

### 2.2 防护 = 协议白名单(URL验证)

只放行 `http://`、`https://`，其余全部拒绝——也就是**协议白名单**，这能有效防御伪协议并且是URL独有的

同时我们也不能不防用引号或其他定界符闭合的攻击方式，所以依然需要加上`htmlspecialchars(ENT_QUOTES)`

```php
if (preg_match('/^https?:\/\//i', $url)) {
    echo '<a href="' . htmlspecialchars($url, ENT_QUOTES) . '">链接</a>';
}
```
> #### 注意：然而，我们无法保证使用了`http://`或`https://`协议的链接就是安全的，所以依然存在安全隐患，需要更细的域名白名单

## 三、XSS四种上下文防护对照表
|上下文|正确防御|理由|
|---|---|---|
|HTML正文|`htmlspecialchars`(输出编码)|把`<`、`>`、`&`转义为实体，让标签失效|
|HTML属性|`htmlspecialchars($s, ENT_QUOTES)`|输出编码使用`ENT_QUOTES`能将引号一同转义，能有效防御闭合属性|
|JS上下文|`json_encode($s, JSON_HEX_TAG)`|按JS的规则编码，同时堵住`</script>`|
|URL上下文|协议白名单+`htmlspecialchars(ENT_QUOTES)`|伪协议没有特殊字符，所以需要白名单；同时依然需要防御可能的闭合属性攻击|

## 四、核心结论

1. **输出编码看上下文**——正文、属性、JS、URL 各用各的规则，没有万能函数
2. **输出编码在输出点做**——数据在内部保持原始形态，只在"进 HTML 的那一刻"按上下文编码
3. **白名单优于黑名单**——尤其 URL 协议这种"列不完"的场景

## 五、函数/符号速查

| 函数或符号 | 作用 | 适用上下文 |
|---|---|---|
| `htmlspecialchars($s)` | 转 `<` `>` `&` `"`（默认 `ENT_COMPAT`） | HTML 正文 |
| `htmlspecialchars($s, ENT_QUOTES)` | 再多转一个 `'` | HTML 属性 |
| `json_encode($s, JSON_HEX_TAG)` | 按 JS 规则编码 + 转 `<` `>` | JS 字符串 |
| `preg_match('/^https?:\/\//i', $url)` | 协议白名单校验 | URL |
| `javascript:` `data:` `vbscript:` | 伪协议 | URL 上下文的攻击面 |
