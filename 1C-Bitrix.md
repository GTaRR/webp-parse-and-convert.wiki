# Использование в 1С-Битрикс

В файле `init.php`, который находится по адресу `/bitrix/php_interface/init.php` или `/local/php_interface/init.php`, 
```php
// подключаем файл автозагрузки composer'a 
require $_SERVER['DOCUMENT_ROOT'].'/vendor/autoload.php';

// подключаем библиотеку
use WebPParseAndConvert\WebPParseAndConvert;

// добавляем обработчик события `OnEndBufferContent`
AddEventHandler('main', 'OnEndBufferContent', 'convertToWebP');

function convertToWebP(&$content)
{
    $rootDir = $_SERVER['DOCUMENT_ROOT'];

    $converter = new WebPParseAndConvert($content, $rootDir);

    $content = $converter->execute();
}
```