# Использование без CMS
```php
// включение буферизации вывода
ob_start();

// контент страницы

// запись буфера в переменную
$content = ob_get_contents();
// очистка буфера вывода и отключение буферизации вывода
ob_end_clean();

$rootDir = $_SERVER['DOCUMENT_ROOT'];

require $rootDir . '/vendor/autoload.php';

use WebPParseAndConvert\WebPParseAndConvert;

$converter = new WebPParseAndConvert($content, $rootDir);  

$content = $converter->execute();

// выводим итоговый HTML
echo $content;
```