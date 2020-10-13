Welcome to the TRaC-server wiki!

## Методы REST API:
1. Авторизованные [^авторизация]:
* данные пользователя: [http://localhost:9984/trac/api/v0.1/u/data](http://localhost:9984/trac/api/v0.1/u/data) с параметрами:
  + `xq` - запрос (текст или URL)
* шаблоны пользователя: [http://localhost:9984/trac/api/v0.1/u/templates](http://localhost:9984/trac/api/v0.1/u/templates)

2. Неавторизованные:
* шаблоны публичные: [http://localhost:9984/trac/api/v0.1/p/templates](http://localhost:9984/trac/api/v0.1/p/templates)

[^авторизация]: авторизация: JWT в параметре `access_token` или в заголовке `Authorization`