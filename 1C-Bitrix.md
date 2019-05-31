# Использование в 1С-Битрикс
1. Проверяем включены ли GD и Imagick на сервере. На GD старых версий работает конвертирование только для jpg.
2. Устанавливаем библиотеку через composer или без него.
3. В файле `init.php`, который находится по адресу `/bitrix/php_interface/init.php` или `/local/php_interface/init.php`
```php
// корень сайта
$rootDir = $_SERVER['DOCUMENT_ROOT'];

// подключаем файл автозагрузки composer'a 
require $rootDir . '/vendor/autoload.php';

use WebPParseAndConvert\WebPParseAndConvert;

// добавляем обработчик события `OnEndBufferContent`
AddEventHandler('main', 'OnEndBufferContent', 'convertToWebP');

function convertToWebP(&$content)
{
    $converter = new WebPParseAndConvert($content, $rootDir);
    $content = $converter->execute();
}
```