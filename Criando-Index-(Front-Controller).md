Este é o arquivo principal de sua aplicação, este arquivo é responsável pela inicialização do EasyFast.

```php
$app = new EasyFast\App();
$app->setConfigFile('config.ini');
$app->setConfigFileRoute('routes.ef');
$app->run();
```
