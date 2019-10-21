# Использование в 1С-Битрикс
1. Проверяем включены ли `GD` и `Imagick` на сервере. На GD старых версий работает конвертирование только для jpg. Также есть GD без поддержки конвертирования в WebP вообще (флаг `WebP Support` должен присутствовать во вкладке `GD` вывода функции `phpinfo()`). В противном случае конвертирование работать не будет. 

#### Проверка возможности конвертирования:
```php
var_dump(function_exists('imagewebp')); // bool(true) - можно
```
2. Устанавливаем библиотеку через composer или без него.
3. В файле `init.php`, который находится по адресу `/bitrix/php_interface/init.php` или `/local/php_interface/init.php`, дописываем следующее:
```php
// подключаем файл автозагрузки composer'a 
require \Bitrix\Main\Application::getDocumentRoot() . '/vendor/autoload.php';

use WebPParseAndConvert\WebPParseAndConvert;

// добавляем обработчик события `OnEndBufferContent`
AddEventHandler('main', 'OnEndBufferContent', 'convertToWebP');

function convertToWebP(&$content)
{
    // Так как init.php срабатывает на всех страницах сайта нужна проверка на то,
    // что открываемая страница не из административной части сайта
    // 1С-Битрикс, до версии 14.0
    global $APPLICATION;
    if(strpos($APPLICATION->GetCurDir(), '/bitrix/admin/'))
        return;

    // 1С-Битрикс, начиная с версии 14.0 
    if(\Bitrix\Main\Context::getCurrent()->getRequest()->isAdminSection())
        return;

    $rootDir = \Bitrix\Main\Application::getDocumentRoot(); // корень сайта

    $converter = new WebPParseAndConvert($content, $rootDir);
    $content = $converter->execute();
}
```