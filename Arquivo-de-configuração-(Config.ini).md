Abaixo é o modelo do arquivo de configuração.

Você pode criar qualquer variável dentro de App e View e recupera-las dentro da aplicação, isso é muito útil durante o desenvolvimento.

Caso seja uma aplicação Web e não Web Service ou Script é necessário configurar o WebHost para que a View funcione corretamente. 

```ini
; Application initial config
[App]
Name                    = EasyFast Tests
WebHost                 = http://localhost/easyfast/Tests
DefaultController       = Main
RouteAutomatic          = true
ControllerDirectory     = Controller

; Data Base config
[DataBase]
Main[HostName]          = localhost
Main[DBName]            = easyfast
Main[UserName]          = root
Main[Password]          = easyfast
Main[Drive]             = mysql
Main[Port]              = 3306
User[HostName]          = localhost
User[DBName]            = easyfast
User[UserName]          = root
User[Password]          = easyfast
User[Drive]             = mysql
User[Port]              = 3306

; Variables available in the View
[View]
Title                   = Site Title
DirTpl                  = View/Themes/Blue
ColorDefault            = red
```