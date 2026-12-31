---
title: API Reference

language_tabs: # must be one of https://git.io/vQNgJ
  - shell: cURL

toc_footers:
  - <a href="https://afsys.com.br" target="_blank">Afsys - Gestão Sindical</a>

search: true
---

# Introdução

Disponibilizamos essa API com o intuito de fornecer acesso aos recursos do Afsys - Gestão Sindical por meio da arquitetura RESTful, dessa forma, você poderá fazer uso dos recursos do nosso sistema fora do nosso ambiente UI, e com isso, contextualizar melhor as funcionalidades dentro da sua necessidade.

# Visão geral

O objetivo desta documentação é orientar o desenvolvedor sobre como integrar com o AFSYS-API, descrevendo as funcionalidades, os métodos a serem utilizados, listando informações a serem enviadas e recebidas, e provendo exemplos.

O mecanismo de integração com o AFSYS-API é simples, de modo que apenas conhecimentos intermediários em linguagem de programação para Web, requisições HTTP/HTTPS e manipulação de arquivos JSON são necessários para integrar com o AFSYS-API.

Nesse manual você encontrará a referência sobre todas as operações disponíveis na API REST do AFSYS-API. As operações devem ser executadas utilizando um token de acesso obtido através do recurso de autenticação. Esse token é gerado com base em um usuário e senha ativo no Afsys.

Disponibilizamos abaixo as urls de acesso aos nossos ambientes:

**Ambiente Produção:** https://webapi.afsys.com.br

**Ambiente Homologação:** https://apphml.afsys.com.br/api

# Paginação

Os endpoints que retornam listas paginadas aceitam os parâmetros `_page` e `_limit` na query string e retornam o total de registros através do **HEADER de resposta** `X-Total-Count`.

> Exemplo de requisição com paginação:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/boletos?_page=2&_limit=30" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -i
```

> Exemplo de cabeçalhos retornados:

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-Total-Count: 245
Access-Control-Expose-Headers: X-Total-Count
```

### Query Parameters

Parametro | Tipo    | Descrição
--------- | ------- | ------------------------------------------------------------------
\_page    | integer | Número da página solicitada (default: 1)
\_limit   | integer | Quantidade de registros por página (default: 30)

### Response Headers

Header                          | Descrição
------------------------------- | --------------------------------------------------
X-Total-Count                   | Quantidade total de registros (sem paginação) da consulta
Access-Control-Expose-Headers   | Lista de headers expostos pela API (inclui `X-Total-Count`)

<aside class="notice">
O header <code>X-Total-Count</code> é retornado em <strong>todos</strong> os endpoints que devolvem coleções paginadas (boletos, clientes, agendas, parceiros etc). Use-o para calcular o número de páginas e exibir totalizadores na sua aplicação.
</aside>

# Códigos de status

No AFSYS-API, os status de retorno das requisições devem ser esperados conforme especificado nas situações abaixo:

CÓDIGO | DESCRIÇÃO                | SITUAÇÃO
-------|--------------------------|-----------------------------------------------
200    | *OK*                     | Requisição atendida com sucesso
201    | *Created*                | Registro criado (geralmente em método POST /recurso)
204    | *No Content*             | Registro alterado ou excluído (geralmente em método PATCH ou DELETE /recurso)
401    | *Unauthorized*           | Token ausente, expirado ou não autorizado
403    | *Forbidden*              | Acesso proibido ao recurso requisitado (usuário sem permissão)
404    | *Resource Not Found*     | Registro ou recurso não encontrado
422    | *Unprocessable Entity*   | Quando ocorrer erros de validação, como, um campo obrigatório não informado
429    | *Too Many Requests*      | Excedeu o seu limite de requisições por minuto
500    | *Internal Server Error*  | Quando ocorrer um erro interno no recurso da API
502    | *Bad Gateway*            | Sistema em atualização, voltaremos em poucos segundos
503    | *Service Unavailable*    | No momento estamos offline para manutenção no sistema, tente mais tarde

# Controle de retornos

Cada linguagem de programação adota um tipo de composição diferente para classes, métodos, funções e variáveis. Normalmente, nos deparamos com os tipos *CamelCase*, *snake_case* e *dash-case*, sendo assim, disponibilizamos o atributo **X-Key-Inflection** que poderá ser enviado no HEADER da requisição.

Os valores válidos para esse atributo são: **camel**, **dash**, ou **snake**.

Por padrão, **X-Key-Inflection = snake**

**Nota**:

*CamelCase* é a prática de escrever palavras compostas ou frases, onde cada palavra é iniciada com maiúsculas e unidas sem espaços.

*SnakeCase* é a prática de escrever palavras compostas ou frases, onde as palavras são separadas por um caractere de sublinhado (\_) e sem espaços.

*DashCase* é a prática de escrever palavras compostas ou frases, onde as palavras são separadas por um caractere de traço (-) e sem espaços.

# Autenticação

O processo de autenticação do AFSYS-API é realizado através da requisição ``POST /auth/login``, que deve retornar um token de identificação válido por 24 horas. Esse token tem como objetivo identificar quem é o usuário que está requisitando o recurso do AFSYS-API.

Essa identificação é importante para registrar o requerente e, ao mesmo tempo, verificar se o mesmo tem permissão para acessar o recurso solicitado.

Para obter um token de identificação válido, é necessário passar um usuário e senha ativo no sistema.

## Obtendo o Token

> Exemplo de requisição:

```shell
# With shell, you can just pass the correct header with each request
curl -X POST "https://webapi.afsys.com.br/v2/autenticar" \
  -d email=EMAIL \
  -d senha=SENHA \
```
<aside class="notice">
  Substitua os atributos <code>EMAIL</code> e <code>SENHA</code> pelos dados fornecidos pelo administrador do sistema.
</aside>

> Exemplo de resposta:

```json
{
  "auth_token": "TOKEN"
}
```

O token de identificação é válido por 24 horas.

### HTTP Request

`POST https://webapi.afsys.com.br/v2/autenticar`

### Query Parameters

Parametro    | Tipo    |
------------ | ------- |
email        | string  |
senha        | string  |


# Contas

No Afsys os sindicatos possuem uma conta no sistema onde todos os contribuintes, associados, boletos e etc pertecem a essa conta. Para cada conta são criados vários usuários e perfis de acesso, e assim, cada um terá o acesso de acordo com suas responsabilidades no sistema.

## Previsão orçamentaria

> Exemplo de requisição:

```shell
curl -H "Authorization: SEU-TOKEN" -X GET https://webapi.afsys.com.br/v2/contas/previsao_orcamentaria
```

> Exemplo de resposta:

```json
{
  "ano": 2010,
  "valor": 10,
  "valor_baixado": 10
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/contas/previsao_orcamentaria`


## Mensalidades

Esse recurso retornará as mensalidades dos clientes Afsys.

> Exemplo de requisição:

```shell
curl -H "Authorization: SEU-TOKEN" -X GET https://webapi.afsys.com.br/v2/contas/mensalidades
```

> Exemplo de resposta:

```json
{
  "id": 2257282,
  "conta_id": 115,
  "cliente_id": 196825,
  "associado_id": null,
  "convenio_id": 516,
  "remessa_id": null,
  "registrado": true,
  "remessa_local": false,
  "data_emissao": "2020-01-31",
  "data_remessa": null,
  "data_pagamento": null,
  "data_credito": null,
  "status": "C",
  "layout": "santander",
  "competencia": "04/2018",
  "numero_documento": "20039757",
  "nosso_numero": "200000039757",
  "data_vencimento": "2018-05-10",
  "pagador_nome": "NOME DO PAGADOR",
  "pagador_documento": "12345678901234",
  "juros": null,
  "multa": null,
  "desconto": null,
  "valor": "163.92",
  "valor_pago": null,
  "visualizacao": 0,
  "ultima_visualizacao": null,
  "data_cancelamento": null,
  "link_boleto": "https://app.afsys.com.br/boletos/impresso/M95581049374544003",
  "cliente": {
    "id": 196825,
    "conta_id": 115,
    "pessoa_juridica": true,
    "cpf": null,
    "nome": "",
    "cnpj": "12345678901234",
    "razao_social": "NOME DO PAGADOR",
    "nome_fantasia": "NOME DO PAGADOR"
  },
  "associado": null
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/contas/mensalidades`

### Query Parameters

Parametro  | Tipo    | Exemplo
---------- | ------- | ----------------------------------------------
status     | string  | Veja o item "Status dos boletos" (suporta ainda `aberto` e `vencidos`)

## Visualizar conta

Esse recurso retornará os dados da conta no AFSYS.

> Exemplo de requisição:

```shell
curl -H "Authorization: SEU-TOKEN" -X GET https://webapi.afsys.com.br/v2/conta
```

> Exemplo de resposta:

```json
{
  "id": 1,
  "status": "A",
  "permalink": "nw956klr",
  "email": "comercial@afsys.com.br",
  "pessoa_juridica": true,
  "nome": "",
  "cpf": "",
  "cnpj": "81574631000116",
  "razao_social": "Afsys Apresentação Sindicato",
  "nome_fantasia": "Sinthoresca",
  "cnae": "",
  "cnae_descricao": "",
  "rateio_federacao": "0.00",
  "site": "",
  "telefone_area": "16",
  "telefone_numero": "33333333",
  "celular_area": "",
  "celular_numero": "",
  "cep": "14000-000",
  "endereco": "Rua Vicente golfeto",
  "numero": "2",
  "complemento": "",
  "bairro": "CAMPOS",
  "cidade": "RIBEIRAO PRETO",
  "uf": "SP",
  "logo_url": "https://app.afsys.com.br/uploads/contas/1/original/logo.jpg?1520854626"
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/conta`

### Campo `status`

Status | Descrição
-------|-----------------
A      | Ativado
D      | Desativado

### Campo `pessoa_juridica`

Tipo    | Descrição
------- | ----------------------------------------------------------------
true    | Pessoa jurídica — utiliza os campos `cnpj`, `razao_social` e `nome_fantasia`
false   | Pessoa física — utiliza os campos `cpf` e `nome`


# Clientes

Com esse recurso você poderá consultar, cadastrar, atualizar e excluir os contribuintes cadastrados no Afsys.

Todas as operações são restritas à conta do usuário dono do token. Contribuinte de outra conta responde `404`, nunca `403` — a API não confirma a existência de registros de outras contas. Se o usuário do token estiver restrito a sub-sedes, ele enxerga apenas os contribuintes das suas sub-sedes (ou sem sub-sede definida).

Operação           | Método | Endpoint
------------------ | ------ | -------------------------------
Listar clientes    | GET    | `/v2/clientes`
Visualizar cliente | GET    | `/v2/clientes/:id`
Criar cliente      | POST   | `/v2/clientes`
Atualizar cliente  | PATCH  | `/v2/clientes/:id`
Excluir cliente    | DELETE | `/v2/clientes/:id`

### Campo Status

Logo abaixo você pode conferir os possíveis valores para o campo `status` do cliente

Status | Descrição
-------|---------------------------------------------------
A      | Ativado
D      | Desativado

### Campo Status Cadastro

Indica a origem e a situação da aprovação do cadastro. Contribuintes criados pela API nascem como `cadastrado`.

Status Cadastro | Descrição
--------------- | ---------------------------------------------------------
cadastrado      | Cadastrado diretamente no Afsys ou via API
pendente        | Cadastrado pelo portal do contribuinte, aguardando aprovação
autorizado      | Cadastro do portal já aprovado pelo sindicato

## Listar clientes

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/clientes?status=A&_page=1&_limit=30" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
[
  {
    "id": 320660,
    "conta_id": 8,
    "status": "A",
    "status_cadastro": "cadastrado",
    "pessoa_juridica": true,
    "cpf": null,
    "nome": null,
    "cnpj": "12345678901234",
    "razao_social": "RAZAO SOCIAL DO CLIENTE",
    "nome_fantasia": "NOME FANTASIA DO CLIENTE",
    "documento": "12.345.678/9012-34",
    "email": "contato@empresa.com.br",
    "cep": "01226-000",
    "endereco": "RUA MARTIN FRANCISCO",
    "numero": "604",
    "bairro": "SANTA CECÍLIA",
    "cidade": "SAO PAULO",
    "uf": "SP"
  },
  ...
]
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/clientes`

### Query Parameters

Você poderá filtrar os clientes pelos parâmetros abaixo:

Parametro        | Tipo    | Exemplo
---------------- | ------- | -------------------------------------------------------------
s                | string  | Pesquisa pelo CPF, CNPJ, Nome ou Razão Social
status           | string  | A ou D
pessoa_juridica  | boolean | true (somente PJ) ou false (somente PF)
grupo_id         | integer | 123
categoria_id     | integer | 123
contabilidade_id | integer | 123, ou `todos_com_vinculo` para todos que possuem contabilidade
sub_sede_id      | integer | 123
setor_id         | integer | 123
matricula        | string  | C000000123
data_inicio      | date    | 2026-01-01 (período de cadastro)
data_fim         | date    | 2026-12-31 (período de cadastro)
\_page           | integer | Número da página solicitada (default: 1)
\_limit          | integer | Registros por página (default: 30, máximo: 100)

<aside class="notice">
O filtro por período só é aplicado quando <code>data_inicio</code> <strong>e</strong> <code>data_fim</code> são informados. Datas inválidas nesses parâmetros são ignoradas, sem gerar erro.
</aside>

A listagem devolve apenas os campos do contribuinte. As coleções aninhadas (endereços, contatos, sócios etc.) são retornadas em `GET /v2/clientes/:id`, `POST` e `PATCH`.

## Visualizar cliente

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/clientes/320660" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "id": 320660,
  "conta_id": 8,
  "contabilidade_id": null,
  "grupo_id": null,
  "categoria_id": null,
  "sub_sede_id": null,
  "setor_id": null,
  "posicao_cobranca_id": null,
  "texto_posicao_cobranca": null,
  "status": "A",
  "status_cadastro": "cadastrado",
  "autorizado": true,
  "pessoa_juridica": true,
  "tipo_empresa": null,
  "matricula": null,
  "associado": false,
  "mei": false,
  "cadastra_emissao": false,
  "nome": null,
  "razao_social": "RAZAO SOCIAL DO CLIENTE",
  "nome_fantasia": "NOME FANTASIA DO CLIENTE",
  "descricao": "RAZAO SOCIAL DO CLIENTE",
  "documento": "01.000.000/0001-54",
  "cpf": null,
  "cnpj": "01000000000154",
  "email": "contato@empresa.com.br",
  "email_receita_federal": null,
  "site": null,
  "data_cadastro": null,
  "data_abertura": "2017-01-01",
  "data_associacao": null,
  "data_situacao": null,
  "situacao": null,
  "motivo_situacao": null,
  "natureza_juridica": null,
  "cnae": "94.20-1-00",
  "cnae_descricao": "Atividades de organizações sindicais",
  "capital_social": "1000.00",
  "capital_social_contribuicao": null,
  "quantidade_funcionarios": 12,
  "contato_principal": null,
  "telefone_area": "16",
  "telefone_numero": "956654111",
  "telefone_ramal": null,
  "celular_area": null,
  "celular_numero": null,
  "cep": "01226-000",
  "endereco": "RUA MARTIN FRANCISCO",
  "numero": "604",
  "complemento": null,
  "bairro": "SANTA CECÍLIA",
  "cidade": "SAO PAULO",
  "uf": "SP",
  "comentarios": null,
  "ultima_atualizacao": null,
  "created_at": "2026-08-07T00:08:30.000-03:00",
  "updated_at": "2026-08-07T00:08:30.000-03:00",
  "enderecos": [
    {
      "id": 13663,
      "tipo": "cobranca",
      "cep": "01226-000",
      "logradouro": "RUA MARTIN FRANCISCO",
      "numero": "604",
      "complemento": null,
      "bairro": "SANTA CECÍLIA",
      "cidade": "SAO PAULO",
      "uf": "SP"
    }
  ],
  "atividades": [
    {
      "id": 17,
      "tipo": "S",
      "codigo": "01.11-3",
      "descricao": "Cultivo de cereais"
    }
  ],
  "socios": [],
  "contatos": [
    {
      "id": 1797,
      "nome": "Contato Um",
      "email": "contato@empresa.com.br",
      "data_nascimento": "1990-05-10",
      "cargo": null,
      "contato_cargo_id": null,
      "telefone_area": null,
      "telefone_numero": null,
      "telefone_ramal": null,
      "recebe_email": true,
      "assina_pela_empresa": false
    }
  ],
  "metas": [],
  "ceis": [],
  "cobrancas_automaticas": []
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/clientes/:id`

## Criar cliente

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/clientes" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -d "cliente[pessoa_juridica]=true" \
     -d "cliente[cnpj]=48528161000189" \
     -d "cliente[razao_social]=Razão social da empresa" \
     -d "cliente[nome_fantasia]=Nome fantasia da empresa" \
     -d "cliente[status]=A" \
     -d "cliente[email]=contato@empresa.com.br" \
     -d "cliente[data_abertura]=2017-01-01" \
     -d "cliente[cnae]=94.20-1-00" \
     -d "cliente[cnae_descricao]=Atividades de organizações sindicais" \
     -d "cliente[telefone_area]=16" \
     -d "cliente[telefone_numero]=956654111" \
     -d "cliente[enderecos_attributes][][tipo]=cobranca" \
     -d "cliente[enderecos_attributes][][cep]=14340-000" \
     -d "cliente[enderecos_attributes][][logradouro]=Rua Teste" \
     -d "cliente[enderecos_attributes][][numero]=4511" \
     -d "cliente[enderecos_attributes][][bairro]=Centro" \
     -d "cliente[enderecos_attributes][][cidade]=Ribeirão Preto" \
     -d "cliente[enderecos_attributes][][uf]=SP"
```

Responde `201 Created` com o cliente criado, no mesmo formato de **Visualizar cliente**.

### HTTP Request

`POST https://webapi.afsys.com.br/v2/clientes`

<aside class="warning">
Todo contribuinte precisa de <strong>exatamente um</strong> endereço com <code>tipo: "cobranca"</code>. Enviar nenhum ou mais de um resulta em <code>422</code>.
</aside>

### Parâmetros e tipagem

Parametro                   | Tipo     | Descrição
--------------------------- | -------- | ----------------------------------------------------------------
status                      | string   | A ou D
pessoa_juridica             | boolean  | Define quais campos são obrigatórios
tipo_empresa                | string   | matriz ou filial
nome                        | string   | Obrigatório se pessoa física. Mínimo 5, máximo 255 caracteres
cpf                         | string   | Obrigatório se pessoa física. 11 dígitos, único por conta
razao_social                | string   | Obrigatório se pessoa jurídica. Mínimo 2, máximo 255 caracteres
nome_fantasia               | string   | Obrigatório se pessoa jurídica. Mínimo 2, máximo 255 caracteres
cnpj                        | string   | Obrigatório se pessoa jurídica. 14 caracteres, único por conta. Aceita CNPJ alfanumérico
email                       | string   | Máximo 160 caracteres
email_receita_federal       | string   | Máximo 160 caracteres
site                        | string   | Máximo 160 caracteres. O prefixo `http://` ou `https://` é removido
telefone_area, celular_area | string   | Máximo 2 dígitos
telefone_numero, celular_numero | string | Máximo 9 dígitos. Caracteres não numéricos são removidos
telefone_ramal              | string   | Máximo 4 dígitos
contato_principal           | string   | Máximo 255 caracteres
data_abertura               | date     | 2017-01-01
data_associacao             | date     | 2017-01-01
data_cadastro               | date     | 2017-01-01
data_situacao               | date     | 2017-01-01
ultima_atualizacao          | datetime | 2026-08-07T10:30:00
situacao, motivo_situacao   | string   | Máximo 255 caracteres
natureza_juridica           | string   | Máximo 255 caracteres
cnae                        | string   | Máximo 30 caracteres
cnae_descricao              | string   | Máximo 255 caracteres
capital_social              | decimal  | 1000.00 (máximo 999999999999.99)
capital_social_contribuicao | decimal  | 1000.00 (máximo 999999999999.99)
quantidade_funcionarios     | integer  | Zero ou positivo
matricula                   | string   | Máximo 10 caracteres
associado, mei, cadastra_emissao | boolean | true ou false
comentarios                 | text     | Texto descritivo
contabilidade_id            | integer  | 123
grupo_id                    | integer  | 123
categoria_id                | integer  | 123
sub_sede_id                 | integer  | 123
setor_id                    | integer  | 123
posicao_cobranca_id         | integer  | 123
texto_posicao_cobranca      | string   | Máximo 255 caracteres

<aside class="warning">
O campo <code>capital_social</code> enviado como <strong>texto</strong> é interpretado em centavos: <code>"1000,00"</code> resulta em R$ 1.000,00, mas <code>"1000"</code> resulta em R$ 10,00. Envie sempre com as duas casas decimais.
</aside>

<aside class="notice">
Os campos <code>conta_id</code>, <code>status_cadastro</code>, <code>senha</code> e <code>senha_portal</code> não são aceitos: a conta é definida pelo token e as credenciais do portal do contribuinte não são gerenciadas por esta API.
</aside>

### Coleções aninhadas

Cada coleção aceita no máximo **100 registros** por requisição.

Coleção                          | Campos
-------------------------------- | ----------------------------------------------------------
enderecos_attributes             | tipo (`cobranca`), cep, logradouro, numero, complemento, bairro, cidade, uf
atividades_attributes            | tipo (`P` ou `S`), codigo, descricao
socios_attributes                | codigo, funcao, nome, cpf
contatos_attributes              | nome, email, data_nascimento, cargo, contato_cargo_id, telefone_area, telefone_numero, telefone_ramal, recebe_email, assina_pela_empresa
metas_attributes                 | codigo, descricao, rastreador, data_renovacao
ceis_attributes                  | convenio_id, codigo, emite_boleto, quantidade_funcionarios, cep, endereco, numero, complemento, bairro, cidade, uf, data_inicio, data_fim
cobrancas_automaticas_attributes | convenio_id, servico_id, ativo, dia_vencimento (0 a 30), enviar_email (`N`, `CON`, `CNT`, `CEC`), tipo_cobranca (`clientes` ou `dependentes`), mensagem_padrao

Os campos `contabilidade_id`, `grupo_id`, `categoria_id`, `sub_sede_id`, `setor_id`, `posicao_cobranca_id`, `contato_cargo_id`, `convenio_id` e `servico_id` precisam referenciar registros da **mesma conta** do token. Caso contrário, a API responde `422`.

### Validações mais comuns

Campo                | Regra
-------------------- | ---------------------------------------------------------------
cep (endereço)       | 8 dígitos, com ou sem hífen: `14340-000` ou `14340000`
uf (endereço)        | Uma das 27 UFs brasileiras
endereço             | cep, logradouro, numero, bairro, cidade e uf são obrigatórios
datas                | Data inexistente é recusada: `2026-02-30` e `2026-13-01` resultam em `422`
ano das datas        | Deve estar entre 1900 e 2100
ceis.data_fim        | Maior ou igual a `data_inicio`
contatos.email       | Obrigatório quando `recebe_email` ou `assina_pela_empresa` for verdadeiro

## Atualizar cliente

> Exemplo de requisição:

```shell
curl -X PATCH "https://webapi.afsys.com.br/v2/clientes/320660" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -d "cliente[nome_fantasia]=Novo nome fantasia" \
     -d "cliente[comentarios]=Atualizado via API"
```

> Alterando um registro aninhado existente:

```shell
curl -X PATCH "https://webapi.afsys.com.br/v2/clientes/320660" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -d "cliente[enderecos_attributes][][id]=13663" \
     -d "cliente[enderecos_attributes][][numero]=1000"
```

> Removendo um registro aninhado:

```shell
curl -X PATCH "https://webapi.afsys.com.br/v2/clientes/320660" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -d "cliente[contatos_attributes][][id]=1797" \
     -d "cliente[contatos_attributes][][_destroy]=true"
```

Responde `200 OK` com o cliente atualizado, no mesmo formato de **Visualizar cliente**.

### HTTP Request

`PATCH https://webapi.afsys.com.br/v2/clientes/:id`

Envie apenas os campos que deseja alterar — os demais permanecem inalterados. Para modificar um registro de uma coleção aninhada, informe o `id` dele; para removê-lo, envie `_destroy=true`. Registros aninhados sem `id` são criados.

<aside class="warning">
Informar o <code>id</code> de um registro aninhado que pertence a outro contribuinte resulta em <code>404</code>.
</aside>

## Excluir cliente

> Exemplo de requisição:

```shell
curl -X DELETE "https://webapi.afsys.com.br/v2/clientes/320660" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "id": 320660,
  "excluido": true
}
```

### HTTP Request

`DELETE https://webapi.afsys.com.br/v2/clientes/:id`

<aside class="warning">
A exclusão remove também os boletos, acordos, atendimentos, caixas, contas financeiras e o usuário de portal vinculados ao contribuinte. Contribuintes com boletos vinculados só podem ser excluídos por usuários com a permissão específica para isso — caso contrário, a API responde <code>422</code>.
</aside>

## Erros

> Exemplo de resposta com erro de validação:

```json
{
  "errors": {
    "cnpj": ["não é válido"],
    "enderecos.uf": ["não é uma UF válida"]
  },
  "full_messages": [
    "CNPJ não é válido",
    "UF não é uma UF válida"
  ]
}
```

Código | Situação
------ | -------------------------------------------------------------------------------
400    | O objeto `cliente` não foi enviado no corpo da requisição
401    | Token ausente, inválido ou expirado
403    | Usuário sem permissão para a operação
404    | Cliente de outra conta, ID inexistente, ou `id` aninhado de outro contribuinte
422    | Erro de validação, exclusão com boletos vinculados, ou coleção aninhada acima de 100 registros

O objeto `errors` traz os erros agrupados por campo (registros aninhados usam a notação `colecao.campo`) e `full_messages` traz as mensagens prontas para exibição.


# Convênios

Os convênios são utilizados para definir a carteira de cobrança adquirida com banco e as regras de multas, juros e descontos.

## Listar convênios

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/convenios" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
[
  {
    "id": 568,
    "ativo": true,
    "visualiza": true,
    "padrao": false,
    "competencia": false,
    "mensagem_competencia": true,
    "acordo": false,
    "link_boleto_email": false,
    "imprime_boleto": false,
    "created_at": "2018-07-30T14:34:22.000-03:00",
    "updated_at": "2019-03-07T11:07:41.000-03:00",
    "tipo_convenio": {
      "id": 11,
      "descricao": "CONTRIBUICAO ASSISTENCIAL",
      "created_at": "2016-06-30T15:33:38.000-03:00",
      "updated_at": "2016-06-30T15:33:38.000-03:00"
    }
  },
  ...
]
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/convenios`


# Boletos

Esse recurso fornece os recursos necessários para LISTAR, VISUALIZAR, CRIAR e CANCELAR boletos no sistema

## Listar boletos

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/boletos" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
[
  {
    "id": 2257282,
    "conta_id": 115,
    "cliente_id": 196825,
    "associado_id": null,
    "convenio_id": 516,
    "remessa_id": null,
    "registrado": true,
    "remessa_local": false,
    "data_emissao": "2020-01-31",
    "data_remessa": null,
    "data_pagamento": null,
    "data_credito": null,
    "status": "O",
    "layout": "santander",
    "competencia": "04/2018",
    "numero_documento": "20039757",
    "nosso_numero": "200000039757",
    "data_vencimento": "2018-05-10",
    "pagador_nome": "NOME DO PAGADOR",
    "pagador_documento": "12345678901234",
    "juros": null,
    "multa": null,
    "desconto": null,
    "valor": "163.92",
    "valor_pago": null,
    "visualizacao": 0,
    "ultima_visualizacao": null,
    "data_cancelamento": null,
    "link_boleto": "https://app.afsys.com.br/boletos/impresso/M15804934474595003",
    "cliente": {
      "id": 196825,
      "conta_id": 115,
      "pessoa_juridica": true,
      "cpf": null,
      "nome": "",
      "cnpj": "12345678901234",
      "razao_social": "NOME DO PAGADOR",
      "nome_fantasia": "Tantô Temakeria"
    },
    "associado": null
  },
  ...
]
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/boletos`

### Query Parameters

Você poderá filtrar os boletos pelos parâmetros abaixo:

Parametro           | Tipo    | Exemplo
------------------- | ------- | ----------------------------------------
convenio_id         | integer | 123
cliente_id          | integer | 123
associado_id        | integer | 123
tipo_pagador        | string  | "cliente" ou "associado"
status              | string  | Veja o item "Status dos boletos"
emissao_inicial     | string  | 01/01/2020 ou 2020-01-01
emissao_final       | string  | 01/01/2020 ou 2020-01-01
vencimento_inicial  | string  | 01/01/2020 ou 2020-01-01
vencimento_final    | string  | 01/01/2020 ou 2020-01-01
aguardando_banco    | string  | "falta_enviar" ou "aguardando_retorno"
nosso_numero        | string  | AB0000123456
seu_numero          | string  | AB0000123456
\_page              | string  | 1
\_limit             | string  | 30

### Status dos boletos

O itens abaixo podem ser utilizados no filtro de boletos por status.

Status                | Descrição
----------------------|---------------------------------------------------
emitido               | Emitido
pendente              | Remessa pendente
pendente_vencido      | Remessa pendente (boleto vencido)
pendente_nao_vencido  | Remessa pendente (boleto não vencido)
remetido              | Remetido
remetido_nao_vencido  | Remetido (boleto não vencido)
rejeitado             | Rejeitado
baixados              | Baixado
pagos                 | Pagos
aberto                | Em aberto
aberto_vencidos       | Em aberto e vencidos
aberto_remessa        | Em aberto (boletos registrados e não registrados)
vencidos              | Vencido
vencidos_remessa      | Vencido (boletos registrados e não registrados)
cancelados            | Cancelado
negociados            | Negociado
juridico              | Jurídico

### Boletos aguardando o banco

O parâmetro `aguardando_banco` lista os boletos que ainda não foram confirmados pelo banco:

Valor                | Boletos listados
---------------------|---------------------------------------------------
falta_enviar         | Emitidos com valor maior que zero (`E`) e com remessa pendente (`O`), vencidos ou não
aguardando_retorno   | Remetidos ao banco e aguardando o retorno (`R` e `L`), vencidos ou não

Com esse parâmetro, a lista vem ordenada pelo vencimento mais antigo primeiro (no mesmo vencimento, pelo `id`). Sem ele, a ordem continua do boleto mais novo para o mais antigo. Outro valor devolve `400`. As quantidades batem com as da rota "Boletos aguardando o banco".

Quem não tem permissão para ver valores financeiros recebe os boletos com `valor`, `juros`, `multa`, `desconto` e `valor_pago` vazios.

### Sigla de status dos boletos

No sistema, os status dos boletos são compostos por uma letra. Logo abaixo você pode conferir o significado de cada letra de status:

Status | Descrição
-------|--------------------------
E      | Emitido
O      | Remessa pendente
R      | Remetido
L      | Remetido (em lote)
A      | Em aberto
I      | Rejeitado
B      | Baixado
D      | Baixado por não pagamento
P      | Pago
C      | Cancelado
N      | Negociado
J      | Jurídico

### Demais campos do boleto

Campo            | Tipo     | Descrição
---------------- | -------- | -------------------------------------------------------------
registrado       | boolean  | `true` quando o boleto foi efetivamente registrado no banco
remessa_local    | boolean  | `true` quando o boleto foi gerado como remessa local (sem registro bancário)
layout           | string   | Layout do banco utilizado (ex: `santander`, `bradesco`, `cef`, `bb`, `itau`, `sicoob`, `afpay`)
tipo_pagador     | string   | `cliente` (contribuinte) ou `associado`


## Totalizador de boletos

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/boletos/totalizador" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "quantidade": 50,
  "valor_total": "10000.10",
  "total_pago": 1300.00,
  "total_tarifas": 27.00
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/boletos/totalizador`


### Query Parameters

Você poderá filtrar os boletos pelos parâmetros abaixo:

Parametro           | Tipo    | Exemplo
------------------- | ------- | ----------------------------------------
convenio_id         | integer | 123
cliente_id          | integer | 123
associado_id        | integer | 123
tipo_pagador        | string  | "cliente" ou "associado"
status              | string  | Veja o item "Status dos boletos"
emissao_inicial     | string  | 01/01/2020 ou 2020-01-01
emissao_final       | string  | 01/01/2020 ou 2020-01-01
vencimento_inicial  | string  | 01/01/2020 ou 2020-01-01
vencimento_final    | string  | 01/01/2020 ou 2020-01-01

## Boletos aguardando o banco

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/boletos/aguardando_banco" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "falta_enviar": {
    "quantidade": 3,
    "valor_total": "700.0"
  },
  "aguardando_retorno": {
    "quantidade": 2,
    "valor_total": "2400.0"
  }
}
```

Quantidade e valor dos boletos que ainda não foram confirmados pelo banco, separados em dois grupos:

- `falta_enviar`: emitidos com valor maior que zero (`E`) e com remessa pendente (`O`). O boleto `O` de valor zero entra na quantidade, sem somar valor.
- `aguardando_retorno`: remetidos ao banco e aguardando o retorno (`R` e `L`).

Todos os vencimentos entram, inclusive os vencidos. Para listar esses boletos, use o parâmetro `aguardando_banco` em "Listar boletos".

### HTTP Request

`GET https://webapi.afsys.com.br/v2/boletos/aguardando_banco`

### Query Parameters

Parametro           | Tipo    | Exemplo
------------------- | ------- | ----------------------------------------
tipo_pagador        | string  | "cliente" (padrão) ou "associado"

Outro valor em `tipo_pagador` devolve `400`.

### Permissões

Exige permissão para consultar boletos (`403` sem ela). Quem não tem permissão para ver valores financeiros recebe `valor_total` como `null` nos dois grupos.

## Visualizar boleto

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/boletos/123" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "id": 2257282,
  "conta_id": 115,
  "cliente_id": 196825,
  "associado_id": null,
  "convenio_id": 516,
  "remessa_id": null,
  "registrado": true,
  "remessa_local": false,
  "data_emissao": "2020-01-31",
  "data_remessa": null,
  "data_pagamento": null,
  "data_credito": null,
  "status": "O",
  "layout": "santander",
  "competencia": "04/2018",
  "numero_documento": "20039757",
  "nosso_numero": "200000039757",
  "data_vencimento": "2018-05-10",
  "pagador_nome": "NOME DO PAGADOR",
  "pagador_documento": "12345678901234",
  "juros": null,
  "multa": null,
  "desconto": null,
  "valor": "163.92",
  "valor_pago": null,
  "visualizacao": 0,
  "ultima_visualizacao": null,
  "data_cancelamento": null,
  "link_boleto": "https://app.afsys.com.br/boletos/impresso/M95581049374544003",
  "cliente": {
    "id": 196825,
    "conta_id": 115,
    "pessoa_juridica": true,
    "cpf": null,
    "nome": "",
    "cnpj": "12345678901234",
    "razao_social": "NOME DO PAGADOR",
    "nome_fantasia": "Tantô Temakeria"
  },
  "associado": null
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/boletos/:id`

## Criar boleto

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/boletos" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -d "boleto[associado_id]=79616" \
     -d "boleto[convenio_id]=80" \
     -d "boleto[data_vencimento]=2020-02-20" \
     -d "boleto[valor]=127.32" \
     -d "boleto[competencia_mes]=2" \
     -d "boleto[competencia_ano]=2020" \
     -d "boleto[enviar_email]=false"
```

### Query Parameters

Parametro          | Tipo    | Exemplo
------------------ | ------- | ----------------------------------------
convenio_id        | integer | 123
cliente_id         | integer | 123
associado_id       | integer | 123
data_vencimento    | date    | 01/01/2020 ou 2020-01-01
valor              | integer | 123.12
competencia_mes    | integer | 01
competencia_ano    | integer | 2020
enviar_email       | boolean | TRUE ou FALSE

> Exemplo de resposta:

```json
{
  "id": 2257282,
  "conta_id": 115,
  "cliente_id": 196825,
  "associado_id": null,
  "convenio_id": 516,
  "remessa_id": null,
  "registrado": true,
  "remessa_local": false,
  "data_emissao": "2020-01-31",
  "data_remessa": null,
  "data_pagamento": null,
  "data_credito": null,
  "status": "O",
  "layout": "santander",
  "competencia": "04/2018",
  "numero_documento": "20039757",
  "nosso_numero": "200000039757",
  "data_vencimento": "2018-05-10",
  "pagador_nome": "NOME DO PAGADOR",
  "pagador_documento": "12345678901234",
  "juros": null,
  "multa": null,
  "desconto": null,
  "valor": "163.92",
  "valor_pago": null,
  "visualizacao": 0,
  "ultima_visualizacao": null,
  "data_cancelamento": null,
  "link_boleto": "https://app.afsys.com.br/boletos/impresso/M95581049374544003",
  "cliente": {
    "id": 196825,
    "conta_id": 115,
    "pessoa_juridica": true,
    "cpf": null,
    "nome": "",
    "cnpj": "12345678901234",
    "razao_social": "NOME DO PAGADOR",
    "nome_fantasia": "Tantô Temakeria"
  },
  "associado": null
}
```

### HTTP Request

`POST https://webapi.afsys.com.br/v2/boletos`

## Cancelar boleto

> Exemplo de requisição:

```shell
curl -X PATCH "https://webapi.afsys.com.br/v2/boletos/123/cancelar" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -d "boleto[motivo_cancelamento]=Mensagem de cancelamento" \
```

> Exemplo de resposta:

```json
{
  "id": 2257282,
  "conta_id": 115,
  "cliente_id": 196825,
  "associado_id": null,
  "convenio_id": 516,
  "remessa_id": null,
  "registrado": true,
  "remessa_local": false,
  "data_emissao": "2020-01-31",
  "data_remessa": null,
  "data_pagamento": null,
  "data_credito": null,
  "status": "C",
  "layout": "santander",
  "competencia": "04/2018",
  "numero_documento": "20039757",
  "nosso_numero": "200000039757",
  "data_vencimento": "2018-05-10",
  "pagador_nome": "NOME DO PAGADOR",
  "pagador_documento": "12345678901234",
  "juros": null,
  "multa": null,
  "desconto": null,
  "valor": "163.92",
  "valor_pago": null,
  "visualizacao": 0,
  "ultima_visualizacao": null,
  "data_cancelamento": null,
  "link_boleto": "https://app.afsys.com.br/boletos/impresso/M95581049374544003",
  "cliente": {
    "id": 196825,
    "conta_id": 115,
    "pessoa_juridica": true,
    "cpf": null,
    "nome": "",
    "cnpj": "12345678901234",
    "razao_social": "NOME DO PAGADOR",
    "nome_fantasia": "NOME DO PAGADOR"
  },
  "associado": null
}
```

### Query Parameters

Parametro             | Tipo    | Exemplo
--------------------- | ------- | ----------------------------------------
motivo_cancelamento   | text    | Boleto com problema

### HTTP Request

`PATCH https://webapi.afsys.com.br/v2/boletos/:id/cancelar`


# Aplicativo do gestor

Rotas usadas pelo aplicativo do gestor do sindicato. São exclusivas para usuários do sistema: o token de associado recebe `403`.

## Configuração do aplicativo

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/app/config" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "usuario": {
    "id": 2,
    "nome": "Maria Gestora",
    "email": "maria.gestora@example.com",
    "quantidade_de_contas": 2
  },
  "conta": {
    "id": 1,
    "permalink": "sindicato-exemplo",
    "nome": "Sindicato Exemplo",
    "logo_url": "https://app.afsys.com.br/rails/active_storage/blobs/redirect/.../logo.png",
    "logo_fundo_branco": true,
    "tipo_competencia": "mensal"
  },
  "tema": {
    "nome": "padrao",
    "cor_primaria": "#243c5a",
    "cor_secundaria": "#1f2d4f",
    "cor_marca": "#1f2d4f"
  },
  "modulos": ["gestao", "gerar_boleto", "quadro_social"],
  "permissoes": {
    "ver_valores": true,
    "consultar_boletos": true,
    "gerar_boleto": true,
    "cobrar": false,
    "ver_quadro_social": true
  },
  "suporte": {
    "whatsapp": "(99) 9 9132-2358",
    "whatsapp_url": "https://wa.me/5599991322358",
    "email": "suporte@afsys.com.br"
  }
}
```

Devolve o que o aplicativo precisa para montar as telas do usuário do token: quem ele é, a entidade em que está, as cores, os módulos contratados e o que o perfil dele permite fazer.

Tudo vem da entidade atual do usuário. A rota não aceita entidade por parâmetro: um `conta_id` enviado é ignorado. Quando o usuário troca de entidade no sistema, a próxima consulta já traz a nova.

Uma função do aplicativo só deve aparecer quando o módulo estiver em `modulos` **e** a permissão correspondente for `true`.

### HTTP Request

`GET https://webapi.afsys.com.br/v2/app/config`

### Campos da resposta

Campo | Tipo | Descrição
----- | ---- | ---------
usuario.id | integer | Identificador do usuário do token
usuario.nome | string | Nome do usuário
usuario.email | string | E-mail de login do próprio usuário. A resposta não traz e-mail, documento, telefone nem endereço da entidade
usuario.quantidade_de_contas | integer | Quantas entidades o usuário acessa: as vinculadas a ele que estão ativas, mais a atual, sem repetir. Entidade desativada não conta. Só o número; a lista não vem nesta rota
conta.id | integer | Identificador da entidade atual
conta.permalink | string | Endereço da entidade no portal
conta.nome | string | Nome da entidade no portal
conta.logo_url | string, null | Endereço do arquivo original da logo do portal da entidade, no tamanho em que foi enviado. `null` quando não há logo
conta.logo_fundo_branco | boolean | Se a logo deve ser mostrada sobre fundo branco
conta.tipo_competencia | string | `mensal` ou `anual`
tema.nome | string | Nome do tema do portal, ou `padrao`
tema.cor_primaria | string | Cor principal, em hexadecimal
tema.cor_secundaria | string | Cor secundária, em hexadecimal
tema.cor_marca | string | Cor da marca, em hexadecimal
modulos | array | Módulos do aplicativo ligados na entidade: `gestao`, `gerar_boleto`, `cobrar`, `chat` e `quadro_social`
permissoes.ver_valores | boolean | Pode ver valores financeiros
permissoes.consultar_boletos | boolean | Pode consultar boletos
permissoes.gerar_boleto | boolean | Pode gerar boletos
permissoes.cobrar | boolean | Pode cobrar
permissoes.ver_quadro_social | boolean | Pode ver o quadro social
suporte.whatsapp | string | WhatsApp do suporte da AFSYS, para exibição
suporte.whatsapp_url | string | Endereço para abrir a conversa no WhatsApp
suporte.email | string | E-mail do suporte da AFSYS

Os contatos do suporte são os mesmos para todas as entidades. O aplicativo pode guardá-los no aparelho para usar antes do login.

### Erros

Código | Quando
------ | ------
401 | Sem token, ou token inválido ou vencido. Também com token válido quando o usuário está bloqueado ou desativado, a entidade dele está desativada, o acesso está fora do horário permitido para o usuário ou ele usa verificação em duas etapas, que a API ainda não aceita. A mensagem da resposta diz o motivo
403 | Token de associado

## Quadro social

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/app/quadro_social?mes=2026-12" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "data_referencia": "2026-12-12",
  "quadro": {
    "sindicalizado": 1248,
    "nao_sindicalizado": 686,
    "opositor": 40,
    "aposentado": 122,
    "socio_usuario": 19,
    "desfiliacao_sindical": 10,
    "desligado": 70,
    "pre_cadastro": 28
  },
  "taxa_sindicalizacao": 63.2,
  "movimento": {
    "mes": "2026-12",
    "filiacoes": 8,
    "saidas": 10,
    "novas_oposicoes": 3,
    "filiacoes_por_tipo": {
      "nova": 6,
      "reativacao": 1,
      "voltou_apos_oposicao": 1
    },
    "saidas_por_motivo": {
      "inativados": 3,
      "desligados": 1,
      "opositores": 1,
      "desfiliados": 1,
      "aposentados": 1,
      "socios_usuarios": 1,
      "desmarcados": 2,
      "outros": 0
    }
  },
  "movimento_desde": "2026-09"
}
```

Devolve só números do quadro social da entidade do usuário, sem nomes nem identificadores de pessoas.

Exige o módulo **Quadro social** do aplicativo ligado na entidade e a permissão de visualizar associados. O `GET /v2/app/config` informa os dois: `modulos` contém `quadro_social` e `permissoes.ver_quadro_social` é `true`.

### HTTP Request

`GET https://webapi.afsys.com.br/v2/app/quadro_social`

### Query Parameters

Parametro | Tipo   | Exemplo   | Descrição
--------- | ------ | --------- | ------------------------------------------------------------------
mes       | string | 2026-12   | Mês do movimento, no formato AAAA-MM. Padrão: mês atual no horário de Brasília. Não pode ser posterior ao mês atual

### Quem entra na contagem

Só cadastros ativos e com cadastro completo (`cadastrado` ou `autorizado`) ou com pedido de exclusão ou revogação em andamento. Cadastros inativos, pendentes de aprovação, excluídos e revogados ficam de fora.

O usuário com sub-sedes vinculadas vê só os trabalhadores com vínculo admitido em empresa dessas sub-sedes ou em empresa sem sub-sede. Por isso, para ele, `desligado` e `pre_cadastro`, que não têm vínculo admitido, ficam em zero. O movimento segue a mesma regra, pela empresa registrada no histórico.

### Campos da resposta

Campo                  | Descrição
---------------------- | -------------------------------------------------------------------------------------------
data_referencia        | Data de hoje no horário de Brasília (AAAA-MM-DD)
quadro                 | Quantidade de trabalhadores em cada status sindical (veja o campo `status_sindical` em Associados)
taxa_sindicalizacao    | Percentual com uma casa decimal: sindicalizados ÷ (sindicalizados + contribuintes + opositores). É `0.0` quando a soma é zero
movimento.mes          | Mês do movimento (AAAA-MM)
movimento.filiacoes    | Pessoas cujo status sindical passou a `sindicalizado` no mês. É a soma de `filiacoes_por_tipo`
movimento.saidas       | Pessoas cujo status sindical deixou de ser `sindicalizado` no mês. É a soma de `saidas_por_motivo`
movimento.novas_oposicoes | Pessoas que passaram a opositoras no mês
movimento.filiacoes_por_tipo | Filiações separadas pelo status anterior: `reativacao` (vinha de fora da base, isto é, cadastro reativado), `voltou_apos_oposicao` (era opositor) e `nova` (os demais). Todas as chaves vêm sempre, mesmo com zero
movimento.saidas_por_motivo | Saídas separadas pelo novo status: `inativados` (fora da base), `desligados` (desligado), `opositores`, `desfiliados` (desfiliação sindical), `aposentados`, `socios_usuarios`, `desmarcados` (contribuinte) e `outros` (os demais, como pré-cadastro). Todas as chaves vêm sempre, mesmo com zero
movimento_desde        | Primeiro mês (AAAA-MM) com histórico de status sindical gravado na entidade, ou `null`

#### Regra do movimento

O movimento compara o status sindical anterior e o novo, registrados no histórico. A marcação de sindicalizado sozinha não conta: a mudança só da marcação, sem mudar o status (por exemplo, o vencimento da carta de um opositor ou do evento de um sócio usuário que continuam no mesmo status), não é filiação nem saída. A inativação de um sindicalizado é saída e a reativação é filiação.

Datas usadas:

* **Filiação:** a data de sindicalização registrada; sem ela, a data em que a mudança foi gravada. Um lançamento retroativo cai no mês da data de sindicalização informada, mesmo que seja anterior a `movimento_desde`. Na reativação de um cadastro inativo que continua marcado como sindicalizado, o AFSYS troca a data de sindicalização pelo dia da reativação (horário de Brasília), então a reativação conta no mês em que aconteceu. A data anterior fica guardada no histórico do status sindical e na auditoria do cadastro.
* **Saída:** a data de inativação (inativados), a de demissão (desligados) ou a de início da carta (opositores). Nos demais motivos, a data em que a mudança foi gravada, porque o histórico de aposentado e de sócio usuário guarda a data da admissão ou do evento, e não a da mudança.
* **Nova oposição:** a data de início da carta.

Cada pessoa conta uma vez em cada indicador no mês. Quem teve mais de uma filiação (ou mais de uma saída) no mês entra pelo tipo (ou motivo) da última, de modo que o detalhe soma exatamente o total. Não entram no movimento a reclassificação em lote do status sindical nem a correção de vínculo (vínculo excluído por ter sido lançado errado).

### Erros

Código | Situação
------ | ----------------------------------------------------------------
403    | Token de associado, módulo Quadro social desligado ou usuário sem permissão de visualizar associados
422    | `mes` fora do formato AAAA-MM ou posterior ao mês atual

## Avisos

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/app/avisos?situacao=nao_lidos&_page=1&_limit=20" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta (o total vem no cabeçalho `X-Total-Count`):

```json
[
  {
    "id": 9,
    "codigo": "M003.2026",
    "titulo": "Recibo de quitação de boletos",
    "tipo": "melhoria",
    "publicado_em": "2026-08-19T14:59:00.000-03:00",
    "resumo": "Agora é possível emitir o recibo de quitação diretamente na tela do boleto...",
    "lido": false,
    "lido_em": null,
    "interesse": false,
    "interesse_em": null,
    "pode_ter_interesse": false,
    "quantidade_de_anexos": 1
  }
]
```

Avisos da AFSYS para os usuários dos sindicatos: novidades, melhorias, correções e instabilidades. São os mesmos avisos que aparecem no sistema, com as mesmas regras de quem vê cada um.

O usuário vê os avisos publicados para todos e os direcionados ao cargo dele. Rascunhos nunca aparecem. A equipe AFSYS vê todos os publicados, e a quantidade de não lidos dela é sempre `0`, como no sistema. Para ela, `situacao=nao_lidos` lista os avisos que ela ainda não leu, mas `quantidade` e o `nao_lidos` da marcação de leitura continuam `0`.

Leitura e interesse são sempre os do próprio usuário do token. A resposta não traz quem mais leu, os totais nem os cargos de destino.

### Rotas

Rota | O que faz
---- | ---------
`GET /v2/app/avisos` | Lista os avisos, do mais recente ao mais antigo, com paginação
`GET /v2/app/avisos/nao_lidos` | Quantidade de avisos não lidos, para o número no sino
`GET /v2/app/avisos/:id` | O aviso completo. Abrir o aviso **não** o marca como lido
`POST /v2/app/avisos/:id/leitura` | Marca como lido. Repetir não dá erro nem duplica
`DELETE /v2/app/avisos/:id/leitura` | Marca como não lido
`POST /v2/app/avisos/:id/interesse` | Registra interesse. Só em aviso do tipo `novo`. Repetir não dá erro nem duplica
`DELETE /v2/app/avisos/:id/interesse` | Remove o interesse

### Query Parameters da lista

Parametro | Tipo    | Exemplo   | Descrição
--------- | ------- | --------- | ------------------------------------------------------------------
situacao  | string  | nao_lidos | `nao_lidos` ou `todos`. Padrão: `todos`
tipo      | string  | novo      | `novo`, `melhoria`, `correcao` ou `instabilidade`
_page     | integer | 1         | Página. Padrão: 1
_limit    | integer | 20        | Avisos por página. Padrão: 30, máximo: 100

### Campos da lista

Campo | Tipo | Descrição
----- | ---- | ---------
id | integer | Identificador do aviso
codigo | string | Código do aviso, como no sistema: letra do tipo (N, M, C ou I), número sequencial no ano e ano. Exemplo: `N001.2026`
titulo | string | Título
tipo | string | `novo`, `melhoria`, `correcao` ou `instabilidade`
publicado_em | string | Data e hora da publicação (ISO 8601)
resumo | string | Começo do texto, sem formatação, com até 160 caracteres
lido | boolean | Se o usuário já leu
lido_em | string, null | Quando o usuário marcou como lido
interesse | boolean | Se o usuário registrou interesse
interesse_em | string, null | Quando o usuário registrou interesse
pode_ter_interesse | boolean | `true` só nos avisos do tipo `novo`
quantidade_de_anexos | integer | Quantos anexos o aviso tem

### Aviso completo

> Exemplo de resposta de `GET /v2/app/avisos/6`:

```json
{
  "id": 6,
  "codigo": "N002.2026",
  "titulo": "Novo módulo: Posição da Cobrança",
  "tipo": "novo",
  "publicado_em": "2026-06-23T00:36:11.000-03:00",
  "resumo": "O módulo Posição da Cobrança foi criado para permitir que o sindicato registre...",
  "lido": false,
  "lido_em": null,
  "interesse": false,
  "interesse_em": null,
  "pode_ter_interesse": true,
  "quantidade_de_anexos": 1,
  "descricao_html": "<h2>Novo módulo: Posição da Cobrança</h2><p>O módulo <strong>Posição da Cobrança</strong> ...</p><img src=\"https://afsys.com.br/imagens/avisos/image.png\" alt=\"Tela de cadastro da empresa\">",
  "descricao_texto": "Novo módulo: Posição da Cobrança\n\nO módulo Posição da Cobrança ...",
  "anexos": [
    {
      "nome": "image.png",
      "tipo": "image/png",
      "tamanho": 84956,
      "url": "https://app.afsys.com.br/rails/active_storage/blobs/redirect/.../image.png"
    }
  ]
}
```

Traz os campos da lista e mais:

Campo | Tipo | Descrição
----- | ---- | ---------
descricao_html | string | Texto do aviso em HTML simplificado para o aplicativo. Só vêm títulos, parágrafos, listas, negrito, itálico, citações, links e imagens. Não vem estilo, classe, script nem tabela (o texto das células continua). Links e imagens só com endereço `https://`: link com outro endereço vira texto, e imagem com outro endereço é retirada
descricao_texto | string | O mesmo texto sem formatação, com linhas em branco entre os parágrafos e `•` nos itens de lista
anexos | array | Arquivos do aviso (imagens e PDF): `nome`, `tipo`, `tamanho` em bytes e `url`

`titulo`, `resumo` e `descricao_texto` são texto puro e podem conter `<` e `>`. Mostre esses campos sempre como texto, nunca os insira como HTML (por exemplo, numa WebView). Só o `descricao_html` é para ser exibido como HTML.

### Respostas das marcações

> Exemplo de resposta de `POST /v2/app/avisos/9/leitura`:

```json
{ "id": 9, "lido": true, "lido_em": "2026-12-29T10:15:00.000-03:00", "nao_lidos": 4 }
```

> Exemplo de resposta de `POST /v2/app/avisos/8/interesse`:

```json
{ "id": 8, "interesse": true, "interesse_em": "2026-12-29T10:16:00.000-03:00" }
```

A leitura devolve também `nao_lidos`, a quantidade nova de não lidos, para o aplicativo atualizar o sino sem outra chamada. Ao marcar como não lido, `lido` vem `false` e `lido_em` vem `null`. Ao remover o interesse, `interesse` vem `false` e `interesse_em` vem `null`.

### Erros

Código | Quando
------ | ------
400 | `situacao` ou `tipo` com valor desconhecido
401 | Sem token, ou token inválido ou vencido, como na Configuração do aplicativo
403 | Token de associado
404 | Aviso inexistente, rascunho ou direcionado a outro cargo
422 | Interesse em aviso que não é do tipo `novo`. A resposta traz `"codigo": "interesse_somente_em_novidade"`

# Associados Interessados

Os associados interessados são pessoas que desejam se associar ao sindicato. Esses recurso gerará um pré-cadastro de associados que poderá aprovado ou reprovado dentro do sistema.

## Criar associado interessado

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/associado_interessado" \
     -d "associado_interessado[status]=A" \
     -d "associado_interessado[funcao]=Atendente" \
     -d "associado_interessado[cpf]=11111111111" \
     -d "associado_interessado[rg]=11.111.11-X" \
     -d "associado_interessado[data_expedicao]=2021-01-01" \
     -d "associado_interessado[nome]=Jose da Silva" \
     -d "associado_interessado[data_nascimento]=1990-01-01" \
     -d "associado_interessado[sexo]=masculino" \
     -d "associado_interessado[email]=email@dominio.com.br" \
     -d "associado_interessado[nome_pai]=" \
     -d "associado_interessado[nome_mae]=" \
     -d "associado_interessado[naturalizacao]=São Paulo" \
     -d "associado_interessado[estado_civil]=Casado(a)" \
     -d "associado_interessado[telefone_area]=11" \
     -d "associado_interessado[telefone_numero]=999999999" \
     -d "associado_interessado[celular_area]=11" \
     -d "associado_interessado[celular_numero]=999999999" \
     -d "associado_interessado[cep]=04843425" \
     -d "associado_interessado[endereco]=Viela 16" \
     -d "associado_interessado[numero]=123" \
     -d "associado_interessado[complemento]=Casa" \
     -d "associado_interessado[bairro]=Parque São José" \
     -d "associado_interessado[cidade]=São Paulo" \
     -d "associado_interessado[uf]=SP" \
     -d "associado_interessado[tipo_vinculo]=empregado" \
     -d "associado_interessado[cnpj]=12345678901234" \
     -d "associado_interessado[carteira_trabalho]=" \
     -d "associado_interessado[salario_base]=1200"
```

### Query Parameters

Parametro          | Tipo    | Exemplo
------------------ | ------- | ----------------------------------------
status             | string  | A ou D
funcao             | string  | até 255 caracteres
cpf                | string  | 12345678911
rg                 | string  | 12.222.333-X
data_expedicao     | date    | 2021-01-01
nome               | string  | até 60 caracteres
data_nascimento    | date    | 2021-01-01
sexo               | string  | masculino, feminino ou nao_declarado
email              | string  | até 160 caracteres
nome_pai           | string  | até 60 caracteres
nome_mae           | string  | até 60 caracteres
naturalizacao      | string  | até 160 caracteres
estado_civil       | string  | Casado(a), Solteiro(a), Divorciado(a), Viúvo(a), Separado(a), Companheiro(a)
telefone_area      | string  | 11
telefone_numero    | string  | 999999999
celular_area       | string  | 11
celular_numero     | string  | 999999999
cep                | string  | 11111-000
endereco           | string  | até 255 caracteres
numero             | string  | até 15 caracteres
complemento        | string  | até 255 caracteres
bairro             | string  | até 255 caracteres
cidade             | string  | até 60 caracteres
uf                 | string  | até 2 caracteres
tipo_vinculo       | string  | empregado, aposentado, sem_vinculo, autonomo
cnpj               | string  | 11111111111111
carteira_trabalho  | string  | até 40 caracteres
salario_base       | float   | 111111.11

### HTTP Request

`POST https://webapi.afsys.com.br/v2/associado_interessado`

### Campo `status`

Status | Descrição
-------|-----------------
A      | Ativado
D      | Desativado

### Campo `tipo_vinculo`

Valor         | Descrição
------------- | ------------------------------------------------------
empregado     | Trabalhador empregado (com CNPJ da empresa)
aposentado    | Aposentado
sem_vinculo   | Sem vínculo empregatício
autonomo      | Autônomo

### Campo `sexo`

Valor          | Descrição
-------------- | -----------------
masculino      | Masculino
feminino       | Feminino
nao_declarado  | Não declarado

### Campo `estado_civil`

Valor           | Descrição
--------------- | -----------------
Casado(a)       | Casado(a)
Solteiro(a)     | Solteiro(a)
Divorciado(a)   | Divorciado(a)
Viúvo(a)        | Viúvo(a)
Separado(a)     | Separado(a)
Companheiro(a)  | União estável


# Associados

Os associados são pessoas associadas ao sindicato.

## Obter token de acesso do associado

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/autenticar/associado" \
     -d "conta_id=20" \
     -d "cpf=12345678910" \
     -d "senha=Ab123456"
```

> Exemplo de resposta:

```json
{
  "auth_token": "[JWT-TOKEN-ASSOCIADO]"
}
```

### Query Parameters

Parametro          | Tipo    | Exemplo
------------------ | ------- | ----------------------------------------
conta_id           | integer | 20
cpf                | string  | 12345678910
senha              | string  | Ab123456

### HTTP Request

`POST https://webapi.afsys.com.br/v2/autenticar/associado`


## Consultar associado por login

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/associado/login" \
     -d "conta_id=1" \
     -d "cpf=11111111111"
```

> Exemplo de resposta:

```json
{
  "status": true,
  "sindicalizado": true,
  "status_cadastro": "cadastrado",
  "status_sindical": "sindicalizado",
  "nome": "LUIZ GOMES FAVERO DANIEL",
  "cpf": "12345678901",
  "celular_area": "",
  "celular_numero": "",
  "data_nascimento": "1985-02-26",
  "empresas": [
    {
      "status": "admitido",
      "descricao": "EMPRESA CONHECIDA LTDA",
      "tipo_vinculo": "empregado",
      "data_admissao": "2022-04-11",
      "data_demissao": null
    }
  ]
}
```

### Query Parameters

Parametro          | Tipo    | Exemplo
------------------ | ------- | ----------------------------------------
conta_id           | integer | 20
cpf                | string  | 12345678910

### HTTP Request

`POST https://webapi.afsys.com.br/v2/associado/login`

### Campo `status_cadastro`

Valor           | Descrição
--------------- | ------------------------------------------------------------
cadastrado      | Cadastro completo no sindicato
autorizado      | Cadastro autorizado pelo associado mas ainda não confirmado
nao_cadastrado  | Não há cadastro no sindicato

### Campo `status_sindical`

Valor                    | Descrição
------------------------ | ---------------------------------
sindicalizado            | Sindicalizado
nao_sindicalizado        | Não sindicalizado
opositor                 | Opositor
socio_usuario            | Sócio usuário
desfiliacao_sindical     | Desfiliação sindical
aposentado               | Aposentado
desligado                | Desligado da empresa
pre_cadastro             | Pré-cadastro
fora_da_base             | Fora da base (cadastro inativo)

### Campo `empresas[].status`

Valor      | Descrição
---------- | -----------------
admitido   | Admitido
demitido   | Demitido
cancelado  | Vínculo cancelado

### Campo `empresas[].tipo_vinculo`

Valor         | Descrição
------------- | ----------------------------
empregado     | Trabalhador empregado
aposentado    | Aposentado
sem_vinculo   | Sem vínculo empregatício
autonomo      | Autônomo


## Obter associado logado

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/associado" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "id": 6,
  "conta_id": 15,
  "cliente_id": null,
  "grupo_id": null,
  "associado_funcao_id": 1,
  "sub_sede_id": null,
  "posto_trabalho_id": null,
  "ferias": false,
  "sindicalizado": true,
  "aposentado": false,
  "socio_remido": false,
  "cancelado": false,
  "oposicao_contribuicao": false,
  "status_cadastro": "cadastrado",
  "status": "A",
  "tipo_vinculo": "",
  "matricula": "0000000001",
  "matricula_trabalhador": "T000000003",
  "titulo_eleitor": "",
  "cpf": "11111111111",
  "rg": "",
  "nome": "ASSOCIADO AFSYS TESTE",
  "sexo": "masculino",
  "email": "email@dominio.com",
  "nome_pai": "PAI",
  "nome_mae": "MÃE",
  "naturalizacao": "",
  "estado_civil": "",
  "telefone_area": "",
  "telefone_numero": "",
  "celular_area": "",
  "celular_numero": "",
  "carteira_trabalho": "",
  "pis": "",
  "empresa": "",
  "funcao": "",
  "salario_base": "0.00",
  "cep": "14030-570",
  "endereco": "Rua Gonçalves de Magalhães",
  "numero": "0",
  "complemento": "",
  "bairro": "Jardim Piratininga",
  "cidade": "Ribeirão Preto",
  "uf": "SP",
  "data_nascimento": "1984-05-24",
  "data_expedicao": null,
  "data_admissao": null,
  "data_demissao": null,
  "data_homologacao": null,
  "data_sindicalizacao": "2016-06-29",
  "notas": "",
  "senha": null,
  "carta_oposicao": false,
  "carteirinha_entregue": false,
  "validade_carteirinha": null,
  "afastamento_medico": false,
  "desconto_folha": false,
  "participa_votacao": true,
  "data_debito": null,
  "demitido": true,
  "data_obito": null,
  "cartao_convenio": false,
  "utiliza_convenio": false,
  "limite_convenio": "",
  "revisao_cadastro": null,
  "local_votacao": "empresa",
  "codigo_convenio": null,
  "autorizado": false,
  "recuperar_senha_token": null,
  "foto_updated_at": null,
  "foto_file_size": null,
  "foto_content_type": null,
  "foto_file_name": null,
  "created_at": "2016-06-29T18:58:50.000-03:00",
  "updated_at": "2021-03-16T12:11:03.000-03:00"
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/associado`

### Campo `status`

Status | Descrição
-------|-----------------
A      | Ativado
D      | Desativado

### Campo `status_cadastro`

Valor           | Descrição
--------------- | ------------------------------------------------------------
cadastrado      | Cadastro completo no sindicato
autorizado      | Cadastro autorizado pelo associado mas ainda não confirmado
nao_cadastrado  | Não há cadastro no sindicato

### Campo `sexo`

Valor          | Descrição
-------------- | -----------------
masculino      | Masculino
feminino       | Feminino
nao_declarado  | Não declarado

### Campo `tipo_vinculo`

Valor         | Descrição
------------- | -------------------------
empregado     | Trabalhador empregado
aposentado    | Aposentado
sem_vinculo   | Sem vínculo empregatício
autonomo      | Autônomo

<aside class="notice">
Em registros mais antigos o campo <code>tipo_vinculo</code> pode estar armazenado em formato de letra única: <strong>F</strong> = Empregado, <strong>A</strong> = Aposentado, <strong>S</strong> = Sem vínculo, <strong>I</strong> = Autônomo.
</aside>

### Campo `local_votacao`

Valor       | Descrição
----------- | ----------------------------------
empresa     | Vota na empresa
sindicato   | Vota na sede do sindicato
sub_sede    | Vota em uma subsede
posto       | Vota em um posto de trabalho

### Campos booleanos relevantes

Campo                        | Descrição
---------------------------- | ----------------------------------------------------------
sindicalizado                | Associado é sindicalizado
aposentado                   | Associado está aposentado
socio_remido                 | Sócio remido (isento de mensalidades)
cancelado                    | Cadastro cancelado
oposicao_contribuicao        | Possui oposição às contribuições
ferias                       | Em férias
afastamento_medico           | Em afastamento médico
desconto_folha               | Mensalidade descontada em folha
participa_votacao            | Participa de votações sindicais
demitido                     | Foi demitido da empresa atual
cartao_convenio              | Possui cartão de convênio
utiliza_convenio             | Utiliza convênio
carta_oposicao               | Manifestou carta de oposição
carteirinha_entregue         | Carteirinha já foi entregue
autorizado                   | Cadastro foi autorizado pelo associado


# Parceiros

## Listar parceiros

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/parceiros" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
[
  {
    "id": 123456,
    "conta_id": 8,
    "aitvo": true,
    "pessoa_juridica": true,
    "nome": null,
    "razao_social": "RAZAO SOCIAL",
    "nome_fantasia": "NOME FANTASIA",
    "created_at": "2018-07-30T14:34:22.000-03:00",
    "updated_at": "2018-07-30T14:34:22.000-03:00",
    "imagens" : [
      "https://webapi.afsys.com.br/imagem-1.png",
      "https://webapi.afsys.com.br/imagem-2.png"
    ]
  },
  ...
]
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/parceiros`

### Query Parameters

Você poderá filtrar os parceiros pelo parâmetro abaixo:

Parametro  | Tipo    | Exemplo
---------- | ------- | ----------------------------------------------
s          | string  | Pesquisa pelo CPF, CNPJ, Nome ou Razão Social

## Obter parceiro por ID

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/parceiros/:id" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "id": 87,
  "conta_id": 8,
  "ativo": true,
  "pessoa_juridica": true,
  "nome": "",
  "cpf": "",
  "razao_social": "RAZAO SOCIAL DO PARCEIRO",
  "nome_fantasia": "NOME FANTASIA DO PARCEIRO",
  "cnae": "94.20-1-00",
  "cnae_descricao": "Atividades de organizações sindicais",
  "site": "",
  "cnpj": "02971036000148",
  "crc": "",
  "contato": "",
  "telefone_area": "16",
  "telefone_numero": "8261113",
  "celular_area": "",
  "celular_numero": "",
  "email": "",
  "email_secundario": "",
  "cep": "14620-000",
  "endereco": "AVENIDA NOVE",
  "numero": "507",
  "complemento": "",
  "bairro": "CENTRO",
  "cidade": "ORLANDIA",
  "uf": "SP",
  "notas": "",
  "aplicacao_desconto": "ate",
  "tipo_desconto": "porcentagem",
  "valor_desconto": "0.0",
  "descricao_produto": null,
  "created_at": "2019-05-14T15:11:08.000-03:00",
  "updated_at": "2022-09-07T22:05:39.000-03:00",
  "imagens": [
    "http://localhost:3005/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBdFFIIiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--8cfbc52c2475fe722bf9a27c644826cbdae1bd17/Eduardo_Azevedo.jpg",
    "http://localhost:3005/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBdFVIIiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--86a0b6259f6fe6c0ea47c29252c0151e1dba38b7/eduardo.jpeg"
  ]
}
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/parceiros/:id`

### Query Parameters

Parametro  | Tipo    | Exemplo
---------- | ------- | ----------------------------------------------
id         | integer | Identificador do parceiro, ex: 123

### Campo `ativo`

Valor   | Descrição
------- | ---------------
true    | Parceiro ativo
false   | Parceiro inativo

### Campo `aplicacao_desconto`

Valor   | Descrição
------- | -------------------------------------------------
ate     | Aplicar desconto de até X (limite máximo)
de      | Aplicar desconto a partir de X (valor fixo)

### Campo `tipo_desconto`

Valor        | Descrição
------------ | -------------------------
porcentagem  | Desconto em porcentagem (%)
valor        | Desconto em valor monetário (R$)

### Campo `pessoa_juridica`

Tipo    | Descrição
------- | ---------------------------------------------------------
true    | Pessoa jurídica — usa `cnpj`, `razao_social`, `nome_fantasia`
false   | Pessoa física — usa `cpf` e `nome`


# Agendas

## Listar agendamentos

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/agendas" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
[
  {
    "id": 41885,
    "conta_id": 63,
    "servico_id": 420,
    "associado_id": null,
    "associado_dependente_id": null,
    "cliente_id": null,
    "parceiro_id": null,
    "servico_atendente_id": 56,
    "tipo_servico": "servico",
    "tipo_vinculo": "sem_cadastro",
    "status": "falta",
    "protocolo": "JLRDUYEM",
    "associado_nome": "não ",
    "cliente_nome": "Nenhum registro encontrado",
    "dependente_nome": null,
    "solicitante": "Jardel Martins ",
    "data": "2023-07-17",
    "horario": "2000-01-01T15:00:00.000-02:00",
    "observacao": "Jardel Martins - MP",
    "motivo_cancelamento": null,
    "created_at": "2023-07-17T14:11:11.000-03:00",
    "updated_at": "2023-07-17T16:07:56.000-03:00"
  },
  ...
]
```

### HTTP Request

`GET https://webapi.afsys.com.br/v2/agendas`

### Query Parameters

Parametro          | Tipo    | Exemplo
------------------ | ------- | ----------------------------------------
status             | string  | agendado, concluido, cancelado, falta
servico_id         | integer | 123
parceiro_id        | integer | 123
associado_id       | integer | 123
cliente_id         | integer | 123
data               | date    | 2025-01-30

### Campo `status`

Valor       | Descrição
----------- | ----------------
agendado    | Agendado
concluido   | Concluído
cancelado   | Cancelado
falta       | Falta (associado/cliente não compareceu)

### Campo `tipo_servico`

Valor      | Descrição
---------- | ----------------------------------------
servico    | Atendimento de serviço próprio do sindicato (exige `servico_id` e `servico_atendente_id`)
convenio   | Atendimento via parceiro/convênio (exige `parceiro_id`)

### Campo `tipo_vinculo`

Valor          | Descrição
-------------- | ---------------------------------------
sem_cadastro   | Solicitante não cadastrado no sistema
empregado      | Trabalhador empregado
sem_vinculo    | Sem vínculo empregatício
aposentado     | Aposentado
autonomo       | Autônomo
cliente        | Atendimento de contribuinte (PJ)


## Obter agendamento por ID

### HTTP Request

`GET https://webapi.afsys.com.br/v2/agendas/123`

> Exemplo de requisição:

```shell
curl -X GET "https://webapi.afsys.com.br/v2/agendas/123" \
     -H "Authorization: Bearer SEU-TOKEN"
```

> Exemplo de resposta:

```json
{
  "id": 41885,
  "conta_id": 63,
  "servico_id": 420,
  "associado_id": null,
  "associado_dependente_id": null,
  "cliente_id": null,
  "parceiro_id": null,
  "servico_atendente_id": 56,
  "tipo_servico": "servico",
  "tipo_vinculo": "sem_cadastro",
  "status": "falta",
  "protocolo": "JLRDUYEM",
  "associado_nome": "não ",
  "cliente_nome": "Nenhum registro encontrado",
  "dependente_nome": null,
  "solicitante": "Jardel Martins ",
  "data": "2023-07-17",
  "horario": "2000-01-01T15:00:00.000-02:00",
  "observacao": "Jardel Martins - MP",
  "motivo_cancelamento": null,
  "created_at": "2023-07-17T14:11:11.000-03:00",
  "updated_at": "2023-07-17T16:07:56.000-03:00"
}
```

## Criar agendamento

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/agendas" \
     -H "Authorization: Bearer SEU-TOKEN" \
     -d "agenda[servico_id]=123" \
     -d "agenda[associado_id]=123" \
     -d "agenda[associado_dependente_id]=123" \
     -d "agenda[cliente_id]=123" \
     -d "agenda[parceiro_id]=123" \
     -d "agenda[servico_atendente_id]=123" \
     -d "agenda[tipo_servico]=servico" \
     -d "agenda[tipo_vinculo]=empregado" \
     -d "agenda[status]=agendado" \
     -d "agenda[associado_nome]=José da Silva" \
     -d "agenda[cliente_nome]=José da Silva" \
     -d "agenda[solicitante]=Luiz Felipe" \
     -d "agenda[data]=2025-01-30" \
     -d "agenda[horario]=10:30" \
     -d "agenda[observacao]=Nada consta" \
     -d "agenda[motivo_cancelamento]=Test"
```

### HTTP Request

`POST https://webapi.afsys.com.br/v2/agendas`

### Parâmetros e tipagem

Parametro               | Tipo    | Exemplo
----------------------- | ------- | ----------------------------------------
status                  | string  | agendado, concluido, cancelado, falta
tipo_servico            | string  | servico, convenio
tipo_vinculo            | string  | sem_cadastro, empregado, sem_vinculo, aposentado, autonomo, cliente
servico_id              | integer | 123
parceiro_id             | integer | 123
associado_id            | integer | 123
cliente_id              | integer | 123
associado_dependente_id | integer | 123
servico_atendente_id    | integer | 123
data                    | date    | 2025-01-30
horario                 | time    | 10:30
associado_nome          | string  | José da Silva
cliente_nome            | string  | José da Silva
observacao              | text    | Texto descritivo
motivo_cancelamento     | text    | Texto descritivo

> Exemplo de resposta:

```json
{
  "id": 41885,
  "conta_id": 63,
  "servico_id": 420,
  "associado_id": null,
  "associado_dependente_id": null,
  "cliente_id": null,
  "parceiro_id": null,
  "servico_atendente_id": 56,
  "tipo_servico": "servico",
  "tipo_vinculo": "sem_cadastro",
  "status": "falta",
  "protocolo": "JLRDUYEM",
  "associado_nome": "não ",
  "cliente_nome": "Nenhum registro encontrado",
  "dependente_nome": null,
  "solicitante": "Jardel Martins ",
  "data": "2023-07-17",
  "horario": "2000-01-01T15:00:00.000-02:00",
  "observacao": "Jardel Martins - MP",
  "motivo_cancelamento": null,
  "created_at": "2023-07-17T14:11:11.000-03:00",
  "updated_at": "2023-07-17T16:07:56.000-03:00"
}
```


# Usuários

## Verificar credenciais

Verifica se um usuário e senha são válidos no AFSYS, retornando os dados do usuário autenticado. Útil para integrações que precisam confirmar credenciais antes de gerar token.

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/usuarios/verificar" \
     -d "email=usuario@dominio.com.br" \
     -d "senha=Ab123456"
```

> Exemplo de resposta:

```json
{
  "id": 123,
  "conta_id": 8,
  "nome": "José da Silva",
  "email": "usuario@dominio.com.br"
}
```

### Query Parameters

Parametro | Tipo    | Exemplo
--------- | ------- | ----------------------------------
email     | string  | usuario@dominio.com.br
senha     | string  | Ab123456

### HTTP Request

`POST https://webapi.afsys.com.br/v2/usuarios/verificar`


# Webhooks

Endpoints destinados ao recebimento de notificações de sistemas externos.

## Conciliação de boletos (Banking Gateway)

Endpoint para recebimento de notificações de conciliação de boletos enviadas pelo gateway bancário (AFPAY). A autenticação ocorre via assinatura HMAC SHA256 enviada no header `X-Signature`.

> Exemplo de requisição:

```shell
curl -X POST "https://webapi.afsys.com.br/v2/webhooks/banking_gateway/CODIGO-DA-CONTA" \
     -H "Content-Type: application/json" \
     -H "X-Signature: HMAC-SHA256-DO-PAYLOAD" \
     -d '{
       "billing": {
         "reference_code": "115-2257282",
         "status": "paid",
         "paid_at": "2025-01-30T10:00:00-03:00",
         "amount": 163.92
       }
     }'
```

> Exemplo de resposta:

```json
{
  "message": "Webhook recebido com sucesso"
}
```

### Cabeçalhos da requisição

Header        | Descrição
------------- | ----------------------------------------------------------------
X-Signature   | Assinatura HMAC SHA256 do corpo da requisição usando o `webhook_secret` configurado na conta corrente do convênio

### Path Parameters

Parametro       | Tipo    | Descrição
--------------- | ------- | ----------------------------------------------------
conta_codigo    | string  | Código (`codigo`) da conta destinatária do webhook

### Body (JSON)

O parâmetro `billing.reference_code` deve seguir o formato `<conta_id>-<boleto_id>`, identificando unicamente o boleto a ser conciliado. Os demais campos do objeto `billing` são repassados ao job `BankingGateway::ProcessarWebhookBoletoJob` para processamento assíncrono.

### Códigos de retorno

Status | Descrição
-------|----------------------------------------------------------------------
202    | Webhook aceito e enfileirado para processamento
401    | `X-Signature` ausente, inválida ou `webhook_secret` não configurado
404    | Conta ou boleto não encontrado a partir do `reference_code` informado

### HTTP Request

`POST https://webapi.afsys.com.br/v2/webhooks/banking_gateway/:conta_codigo`
