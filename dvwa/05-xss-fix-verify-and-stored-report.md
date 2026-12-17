# XSS修复验证与存储型XSS报告训练

## 环境
- 靶场：DVWA(Docker部署)
- 模块：XSS(Stored)报告分析/XSS(Reflected) Medium源代码修复
- 本篇重点：从"能打"走到"能修、能验证、能写报告"

# 一、存储型XSS：漏洞报告练习

示例漏洞代码(由ChatGPT生成)：
```php
<?php
// 接收用户提交的留言
$message = $_POST['message'];

// 保存留言
$file = fopen("messages.txt", "a");
fwrite($file, $message . "\n");
fclose($file);
?>

<h2>用户留言</h2>

<div class="message">
    <?php echo htmlspecialchars($message, ENT_QUOTES, 'UTF-8'); ?>
</div>
```

```php
<?php
$messages = file("messages.txt");

foreach ($messages as $message) {
    echo "<div class='message'>";
    echo $message;
    echo "</div>";
}
?>
```

两段代码的信息流大致是：
- 留言提交页面：将用户输入写入`message.txt`
- `history.php`：读取文件`message.txt`内容并直接输出到HTML页面
而关键问题出现在这一行：
```psp
echo $message;
```
用户提交的数据虽然被保存下来，但读取历史留言时并没有进行HTML输出编码

所以准确的成因描述部署笼统的“用户输入没有验证”，而是**用户可控数据经存储后，在HTML正文中被不安全地输出**

这符合存储型XSS的典型特征：一次注入，多人受害

## 报告撰写要点
|报告部分|要点/目的|
|-------|-----|
|漏洞标题|明确漏洞类型|
|漏洞位置|指出具体文件和具体代码输出位置|
|漏洞成因|说明输入、存储、读取、输出的完整数据流|
|安全影响|区分实际证据与潜在影响|
|风险等级|不能只凭漏洞类型和主观感觉定级|
|修复建议|修复位置要精准，不能夸大效果|

## 最重要的认知：证据意识
### 没有验证的危害，不能直接写成已经发生的事实

例如：管理员可能拥有更高权限，因此管理员访问存在问题的页面时，潜在影响可能更大；但不能据此推断管理员账号已被控制，也不能断言隐私数据已经泄露

这是安全报告中非常关键的一条原则——**推测和事实必须分开写**

# 二、DVWA Medium：Reflected XSS源码修复
## 1. 定位源码

通过docker进入容器，找到：
```
/var/www/html/vulnerabilities/xss_r/source/medium.php
```
过程用到的命令：`docker` `exec` `cat` `grep` `php -l`

## 2. 原始代码的问题

这是DVWA中Medium难度的Reflected XSS的源代码
```php
<?php

header ("X-XSS-Protection: 0");

// Is there any input?
if( array_key_exists( "name", $_GET ) && $_GET[ 'name' ] != NULL ) {
        // Get input
        $name = str_replace( '<script>', '', $_GET[ 'name' ] );

        // Feedback for end user
        $html .= "<pre>Hello ${name}</pre>";
}

?>
```

有问题的代码是
```
$name = str_replace( '<script>', '', $_GET[ 'name' ] );
```
```
$html .= "<pre>Hello ${name}</pre>";
```
有两个关键问题：

**第一：黑名单过滤不可靠**

`str_replace()`只删除完全匹配的`<script>`字符串，无法保证剩余内容安全

**第二：输出时缺少适当编码**

`$name`最终被拼接金HTML字符串。需要关注的并不是它来自于哪，而是它最终进入了什么输出上下文

## 3. 正确的修复方式
需要修复的地方是：
```php
$html .= "<pre>Hello ${name}</pre>";
```

这就是最终的HTML输出位置，修复方式就是为其加上HTML编码：
```php
$html .= "<pre>Hello " . htmlspecialchars($name, ENT_QUOTES, "UTF-8") . "</pre>";
```
这里有三个要点：
- `htmelspecialchars()`：对HTML特殊字符做实体编码，也就是我们加上的输出编码
- `ENT_QUOTES`：同时处理单引号和双引号
- `UTF-8`：明确指定字符编码

**关键细节**：只编码了不可信的`$name`，没有把整个HTML字符串一起编码是因为`<pre>`是程序本身提供的可信HTML结构，应当保留它的正常功能，同时也是为了防止编码过度导致用户输入的内容变成乱码

## 4. 验证修复结果
回到DVWA的XSS(Reflected)模块，在输入框输入文本测试：
```
Hello & <World> "Test"
```
浏览器输出结果显示特殊字符被当作文本呈现，没有解析成HTML结构

随后在终端继续执行语法检查：
```
php -l /var/www/html/vulnerabilities/xss_r/source/medium.php
```
若语法没有问题，会返回：
```
No syntax errors detected
```

**切记**：语法检查通过，不等于漏洞已经完全修复，还需要结合代码审计和浏览器行为验证。

## 5. 恢复实验环境
终端输入：
```
cp /root/medium.php.backup /var/www/html/vulnerabilities/xss_r/source/medium.php
```

实验环境的源码修改不能随意遗留，否则可能影响后续学习，修改前建议备份；修改后查验，结束实验后恢复，这是一套完整规范

# 三、今天的核心内容

#### 1. 存储型XSS：
用户可控数据经过存储后，在网页中被不安全地输出

#### 2. 黑名单过滤：
删除某些特定字符串，并不能保证剩余内容安全

#### 3. 输出编码(HTML编码)：
应根据数据最终进入的上下文选择编码程度与方式

#### 4. HTML正文上下文：
可使用`htmlspecialchars()`进行适当编码

#### 5. 安全报告：
事实、潜在影响和未经验证的推测必须区分

#### 6. 实操规范：
修改前备份，修改后检查并验证，结束后恢复

#### 这里再重点补充一下第四条：HTML正文上下文、HTML属性上下文、JavaScript字符串、URL等上下文的防护方式并不完全相同，不能把某一种编码函数当成万能方案

# 四、心得

今天最大的变化不只是会的东西变多了，还有**提问方式**有所改变

前两天我看到代码啥都看不懂，只会直接问deepseek/ChatGPT这是啥意思，但是两天下来我会思考：
- 数据从哪来又要怎么去哪里？
- 这个位置的防护是什么？
- 这个属性名代表什么意思？
- 一套代码审计下来我发现的问题该怎么论证清晰？

deepseek说我这是从学变成语法走向安全审计的思维转变
还有一点值得一提，就是今天提到过的**证据意识**，写报告时我容易把"可能"写成"已经"，也就是把推测写成事实。这一点会直接影响真实漏洞报告和赏金提交时的可信度
