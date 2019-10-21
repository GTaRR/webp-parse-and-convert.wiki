# Использование в ModX
1. Проверяем включены ли `GD` и `Imagick` на сервере. На `GD` старых версий работает конвертирование только для jpg/jpeg. В некоторых конвертирование в WebP не поддерживается вовсе. Без `Imagick` не определяется автоматически качество исходного изображения, конвертируется по умолчанию в 75 для jpg и 85 для png.
#### Проверка возможности конвертирования:
```php
var_dump(function_exists('imagewebp')); // bool(true) - можно
```
2. Устанавливаем библиотеку через composer или без него.
3. Создаём плагин, называем "WebP", привязываем к системному событию `OnWebPagePrerender` (ставим галочку).
4. Вставляем следующий код:
```php
//<?php
require $modx->config['base_path'].'vendor/autoload.php';

use WebPParseAndConvert\WebPParseAndConvert;

$content = $modx->Event->params['documentOutput'];     
//$content = &$modx->resource->_output; //Для ModX Revolution раскомментируйте эту строку и первую.
$rootDir = $modx->config['base_path']; // корень сайта

// инициализация
$converter = new WebPParseAndConvert($content, $rootDir);
// конвертирование изображений и замена в $content адресов на webp версии
$content = $converter->execute();

$modx->Event->output($content);
```
5. Сохраняем плагин.