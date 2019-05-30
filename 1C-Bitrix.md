# Использование в 1С-Битрикс

В файле **init.php**, который находится по адресу **/bitrix/php_interface/init.php** или **/local/php_interface/init.php**, подключаем файл автозагрузки composer'a 
```php
require $_SERVER['DOCUMENT_ROOT'].'/vendor/autoload.php';
```
и добавляем обработчик события **OnEndBufferContent**
```php
use WebPParseAndConvert\WebPParseAndConvert;

AddEventHandler('main', 'OnEndBufferContent', 'convertToWebP');

function convertToWebP(&$content)
{
    $rootDir = $_SERVER['DOCUMENT_ROOT'];
    $options = [
        "formats" => [
            '.jpg', 
            '.jpeg', 
            //.png // на старом php-расширением GD не работает
        ]
    ];

    $converter = new WebPParseAndConvert(
        $content,  // HTML страницы
        $rootDir,  // корень сайта
//      $options   // необязательные параметры
    );

    $content = $converter->execute();
}
```
При ошибке **PNG file skipped. GD is configured not to convert PNGs** необходимо отключить обработку png изображений, для этого нужно в аргумент **$options** передать массив обрабатываемых форматов