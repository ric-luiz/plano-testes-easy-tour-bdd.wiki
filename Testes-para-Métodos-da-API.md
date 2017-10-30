
# Objetivo
- Projetar testes para os dois principais métodos, e os métodos internos desses principais, da API deste projeto.

# Plano de teste
   - equipe ( [Hugo Pablo](https://github.com/Dextter), [Juscelino Messias](https://github.com/LinusWeb), [Ricardo Luiz](https://github.com/ric-luiz), [Thomas Nogueira](https://github.com/Thomas-Nogueira), [Yuri Jordan](https://github.com/Yuri-Jordan))
      - [Composer](https://getcomposer.org/download/) versão 1.5.2 , Editor de Texto [Atom](https://atom.io/) 1.21.1, SO Windows 10 Education.
      - plano de testes(dois métodos principais, e dois métodos internos da API)
      - como executar os testes

# Dois métodos principais da API
https://github.com/Yuri-Jordan/easy_tour_parceiros_docker/blob/master/easyTourAPI/tests/Feature/ParceiroApiTest.php
### Método POST Http para cadastro de parceiros
| Entrada   |               Condição             |    Entrada válida               |         Entrada inválida         |
|-----------|------------------------------------|----------------------------------|----------------------------------|
| POST request| Body da req com o mínimo de informações necessárias ao cadastro |Body com latitude,longitude, categoria de parceiros e nome |body da req sem categoria de parceiros |
### Casos de teste
#### 1° Caso
```php
GIVEN( cadastrar_parceiro_com_PostHttp(Post formParceiro) ).WHEN( !isEmpty(retorno) ).THEN( return parceirosCadastrado )
```
#### 2° Caso
```php
GIVEN( nao_pode_cadastrar_parceiros_antes_de_cadastrar_categoria(Post formParceiroSemAtributoCategoriaParceiro) ).WHEN( isEmpty(retorno) ).THEN( return statusHttp(500) )

```

### Método GET Http para busca de parceiros
| Entrada   |               Condição             |    Entrada válida               |         Entrada inválida        |
|-----------|------------------------------------|----------------------------------|----------------------------------|
| GET request| Body do response deve conter Json com parceiros |Método: GET - Rota: api/parceiros |Método: GET - Rota: api/parceiros/{id de parceiro não existente } |
### Casos de teste
#### 1° Caso
```php
getHttp_deve_listar_parceiros(Get api/parceiros) return Json(parceiros);
```
#### 2° Caso
```php
parceiro_deve_pertencer_a_uma_categoria(Get api/parceiros) return Json(parceiros[x]->categoria_parceiro_id != null);
```

# Métodos internos dos métodos principais da API
https://github.com/Yuri-Jordan/easy_tour_parceiros_docker/blob/master/easyTourAPI/tests/Unit/ParceiroApiMetodosInternosTest.php

### Método criarParceiros() interno ao POST Http da API
| Entrada   |               Condição             |    Entrada válida               |         Entrada inválida        |
|-----------|------------------------------------|----------------------------------|----------------------------------|
| Objeto Request| Atributos do Request devem ter o mínimo de informações necessárias ao cadastro |Atributos: Latitude, Longitude, Categoria de Parceiro e Nome |Atributos: Categoria de Parceiro == vazio |
### Casos de teste
#### 1° Caso
```php
verificar_cadastro_parceiro(Request $request) return Json($request);
```
#### 2° Caso
```php
parceiro_nao_pode_ser_cadastrado_sem_categoria(Request $request->categoria_pareiro_id == null) throw Illuminate\Database\QueryException;
```

### Método buscarParceiros() interno ao GET Http da API
| Entrada   |               Condição             |    Entrada válida               |         Entrada inválida        |
|-----------|------------------------------------|----------------------------------|----------------------------------|
| Método GET para rota api/parceiros>controller>buscarParceiros()|  |||
### Casos de teste
#### 1° Caso
```php
verificar_parceiros_retornados(criarParceiros(10)) return Json->size() == 10;
```
#### 2° Caso
```php
parceiro_deve_pertencer_a_uma_categoria(buscarParceiros(x)) return Json(parceiro->categoria_parceiro_id == x);
```

# Como executar os testes

1. Clone este repositório

2. Instale na sua máquina o gerenciador de dependências [Composer](https://getcomposer.org/download/)

3. Na raiz desse projeto digite o comando: **composer install** para baixar as dependências

4. Após isso, digite **phpunit**. Se caso o comando não funcionar digite o caminho completo de onde está o executável **vendor/bin/phpunit**



