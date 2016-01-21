Este arquivo de configuração tem um formato próprio, mas é muito parecido com um arquivo de configuração do PHP (ini).

O que estiver dentro de colchetes ``"[Controller]"`` é tratado como a classe controladora das rotas que estão listas abaixo do mesmo.

Uma rota simples tem como parâmetros obrigatório ``url`` e ``action`` sem esses parâmetros sua rota não funcionará corretamente, Caso seja uma rota restful terá como obrigatório ``url``, ``action``, ``restful = true``.

```ini
[Main]
name => index, url => index, action => index, request => GET, restful => true
name => test, url => teste/main, action => restful, request => GET, restful => true,
name => notfound, url => 404, action => notfound, httpStatus => 404

[Cliente]
url => cliente/index, action => index, request => GET, restful => true
url => cliente/editar/:id, action => editar, request => GET

[Produtos]
url => produtos/index, action => index, request => GET
url => produtos/editar/:id, action => editar, request => PUT
url => produtos/inserir, action => editar, request => POST
```

Lista de Parâmetros:

- ``url*``: Url que será usada na rota, ex: http://easyfast.com/urlrota/urlparams. Para utilizar parâmetros em suas rotas use dois pontos seguidos do nome do parâmetro, ex: ``produtos/editar/:id``
- ``name``: Nome da rota, isso facilita para tratar suas rotas. Facilita tanto na didática quanto na busca de uma rota.
- ``action*``: É método que vai ser executado quando está rota for ativa.
- ``httpStatus``: É o status que vai ser enviado na resposta da requisição. Obs: não se aplica para requisições restful.
- ``restful``: Indica se é uma rota restful, na ausência é tratado como ``false``. 

Os parâmetros com * são obrigatórios.