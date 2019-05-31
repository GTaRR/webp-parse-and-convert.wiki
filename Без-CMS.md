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

// инициализация
$converter = new WebPParseAndConvert($content, $rootDir);  

// поиск и конвертирование изображений
$content = $converter->execute();

// выводим контент
echo $content;
```