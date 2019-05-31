# Использование в 1С-Битрикс
1. Проверяем включены ли GD и Imagick на сервере. На GD старых версий работает конвертирование только для jpg.
2. В файле `init.php`, который находится по адресу `/bitrix/php_interface/init.php` или `/local/php_interface/init.php`
```php
// корень сайта
$rootDir = $_SERVER['DOCUMENT_ROOT'];

// подключаем файл автозагрузки composer'a 
require $rootDir . '/vendor/autoload.php';

// подключаем библиотеку
use WebPParseAndConvert\WebPParseAndConvert;

// добавляем обработчик события `OnEndBufferContent`
AddEventHandler('main', 'OnEndBufferContent', 'convertToWebP');

function convertToWebP(&$content)
{
    // инициализация
    $converter = new WebPParseAndConvert($content, $rootDir);
    // конвертирование изображений и замена в $content адресов на webp версии
    $content = $converter->execute();
}
```