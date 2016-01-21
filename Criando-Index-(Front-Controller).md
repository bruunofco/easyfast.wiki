Este é o arquivo principal de sua aplicação, este arquivo é responsável pela inicialização do EasyFast.

```php
try {
    $app = new EasyFast\App();
    $app->setConfigFile('config.ini');
    $app->setConfigFileRoute('routes.ef');
    $app->run();
} catch (\EasyFast\Exceptions\EasyFastException $e) {
    echo 'Ocorreu um erro: ' . $e->getMessage();
}
```
