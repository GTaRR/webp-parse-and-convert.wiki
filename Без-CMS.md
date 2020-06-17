# Использование без CMS
```php
// включение буферизации вывода
ob_start();

// контент страницы

// запись буфера в переменную и отключение буферизации вывода
$content = ob_get_clean();

require $_SERVER['DOCUMENT_ROOT'] . '/vendor/autoload.php';

use WebPParseAndConvert\WebPParseAndConvert;

$converter = new WebPParseAndConvert($content);  

$content = $converter->execute();

// выводим итоговый HTML
echo $content;
```