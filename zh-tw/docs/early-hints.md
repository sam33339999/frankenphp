# Early Hints

FrankenPHP 原生支援 [103 Early Hints 狀態碼](https://developer.chrome.com/blog/early-hints/)。
使用 Early Hints 可以將網頁載入時間提升 30%。

```php
<?php

header('Link: </style.css>; rel=preload; as=style');
headers_send(103);

// 您的慢速演算法和 SQL 查詢 🤪

echo <<<'HTML'
<!DOCTYPE html>
<title>Hello FrankenPHP</title>
<link rel="stylesheet" href="style.css">
HTML;
```

一般模式和[工作模式](worker.md)都支援 Early Hints。
