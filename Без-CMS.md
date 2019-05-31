# Использование без CMS
```php
ob_start();

// контент страницы

$content = ob_get_contents();
ob_clean();

$rootDir = $_SERVER['DOCUMENT_ROOT'];

require $rootDir . '/vendor/autoload.php';

use WebPParseAndConvert\WebPParseAndConvert;

$converter = new WebPParseAndConvert($content, $rootDir);  

$content = $converter->execute();

echo $content;
```