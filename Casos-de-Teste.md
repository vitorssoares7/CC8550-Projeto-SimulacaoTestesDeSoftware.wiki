# 1. Testes de Casos de Uso

Para cada Caso de Uso documentado neste projeto, existe um documento tratando os testes realizados para assegurar a correta implementação dos requisitos do produto. Para cada Caso de Uso, são detalhadas Tabelas de cenário, Tabelas de decisão e Roteiros de teste.

## 1.1 E1 - Adicionar Aluno

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de Decisão

| Cenário            | 01 | 02 | 03 |
|--------------------|----|----|----|
| Nome               | Válido | Válido | Válido |
| Registro CBJ       | Válido | Válido | Válido |
| CPF                | Válido | Inválido | Válido |
| E-mail             | Válido | Válido | Válido |
| Data de Nascimento | Válido | Válido | Válido |
| RG                 | Válido | Válido | Não preenchido |
| Órgão Expedidor    | Válido | Válido | Válido |
| Fone 1             | Válido | Inválido | Válido |
| Fone 2             | Válido | Válido | Válido |
| Rua                | Válido | Válido | Válido |
| Número             | Válido | Válido | Válido |
| Bairro             | Válido | Válido | Válido |
| Cidade             | Válido | Válido | Válido |
| Estado             | Válido | Válido | Válido |
| CEP                | Válido | Válido | Válido |
| Professor          | Válido | Válido | Não preenchido |
| Entidade           | Válido | Válido | Válido |
| **Resultado**       | Aluno Cadastrado e carteira emitida | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |

### Roteiro de Teste

Considerar que há pelo menos um cadastro de Professor e um cadastro de Entidade nos roteiros de teste:

Professor: 
* Nome = Kleginaldo Rossi 
* Registro CBJ = 108 

Entidade: 
* Nome = Arbos 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos professor e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Aluno” do sistema
4. Após o formulário de cadastro de aluno abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Vitorio Lotto 
    * Digitar Registro CBJ = 164 
    * Digitar CPF = 841.572.150-10 
    * Digitar E-mail = vitorio.lotto@gmail.com 
    * Digitar Data de Nascimento = 15/12/2022 
    * Digitar RG = 18.889.037-3 
    * Digitar Órgão Expedidor = SSP 
    * Digitar Fone 1 = 11 992366841 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
    * Selecionar Professor = Kleginaldo 
    * Selecionar Entidade = Arbos 
5. Verificar se foi retornado mensagem de sucesso juntamente à carteirinha do aluno.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos professor e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Aluno” do sistema
4. Após o formulário de cadastro de aluno abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Vitorio Lotto 
    * Digitar Registro CBJ = 164 
    * Digitar CPF = 453.452.345-23 
    * Digitar E-mail = vitorio.lotto@gmail.com 
    * Digitar Data de Nascimento = 15/12/2022 
    * Digitar RG = 18.889.037-3 
    * Digitar Órgão Expedidor = SSP 
    * Digitar Fone 1 = 11 a92E66841 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
    * Selecionar Professor = Kleginaldo 
    * Selecionar Entidade = Arbos 
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.



#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos professor e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Aluno” do sistema
4. Após o formulário de cadastro de aluno abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Vitorio Lotto 
    * Digitar Registro CBJ = 164 
    * Digitar CPF = 841.572.150-10 
    * Digitar E-mail = vitorio.lotto@gmail.com 
    * Digitar Data de Nascimento = 15/12/2022 
    * Digitar RG = "" 
    * Digitar Órgão Expedidor = SSP 
    * Digitar Fone 1 = 11 992366841 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
    * Selecionar Professor = "" 
    * Selecionar Entidade = Arbos 
5. Verificar se foi retornada mensagem de erro com dados faltantes e pedido de inserção.








## 1.2 E2 - Buscar Aluno

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de Decisão

| Cenário            | 01 | 02 |
|--------------------|----|----|
| Nome               | Válido | Válido |
| Registro CBJ       | Não Preenchido | Não Preenchido |
| **Resultado**       | Aluno encontrado | Erro: Informa que nenhum aluno foi encontrado com os dados |

### Roteiro de Teste

Considerar que há pelo menos um cadastro de aluno nos roteiros de teste:

Aluno: 
* Nome = Jefferson Tomiatti 
* Registro CBJ = 103 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Buscar Aluno” do sistema
4. Após o formulário de busca de aluno abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Jefferson Tomiatti 
    * Digitar Registro CBJ = "" 
5. Verificar se foi retornado mensagem de sucesso juntamente aos dados do Aluno.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Buscar Aluno” do sistema
4. Após o formulário de busca de aluno abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Jeffinha 
    * Digitar Registro CBJ = "" 
5. Verificar se foi retornado mensagem de erro informando aluno não encontrado.


## 1.3 E4 - Atualizar Aluno

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 04 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de Decisão

| Cenário            | 01 | 02 | 03 | 04 |
|--------------------|----|----|----|----|
| Nome               | Válido           | Válido           | Válido   | Não preenchido |
| Registro CBJ       | Válido           | Não preenchido   | Inválido | Válido         |
| **Resultado**       | Aluno atualizado | Aluno atualizado | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |


### Roteiro de Teste

Considerar que há pelo menos um cadastro de aluno nos roteiros de teste:

Aluno: 
* Nome = Jefferson Tomiatti 
* Registro CBJ = 103 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Jefferson Tomiatti 
    * Digitar Registro CBJ = 103 
5. Verificar se foi retornada mensagem confirmando atualização do aluno

#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir: 
    *  Verificar se os campos estão vazios 
    *  Selecionar opção "Buscar Aluno" 
        * Após o formulário de busca de aluno abrir: 
        * Verificar se os campos estão vazios 
        * Digitar Nome = Jefferson Tomiatti 
        * Verificar se o aluno está na lista retornada 
        * Selecionar aluno encontrado 
    * Após o formuário de atualização abrir: 
    * Digitar Nome = Jefferson Tomiatti 
    * Selecionar opção "Atualizar Dados" 
5. Verificar se foi retornada mensagem confirmando atualização do aluno


#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir:
    *  Verificar se os campos estão vazios 
    *  Digitar Nome = Jefferson Tomiatti 
    *  Digitar Registro CBJ = aa343f 
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.



#### Cenário 04

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir:
    *  Verificar se os campos estão vazios
    *  Digitar Nome = "" 
    *  Digitar Registro CBJ = 103
5. Verificar se foi retornada mensagem de erro com dados faltantes e pedido de inserção.





## 1.4 E5 - Adicionar Professor

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                         |
|------------|-----------------|-------------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 4.4.a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 7.a   | 
| Cenário 04 | Fluxo Principal | Fluxo Alternativo 7.b   |


### Tabela de Decisão

| Cenário                                 | 01  | 02  | 03  | 04  |
|-----------------------------------------|-----|-----|-----|-----|
| Professor já possui registro como Aluno | Sim | Não | Não | Não |
| Nome               | Válido | Válido | Válido | Válido |
| Registro CBJ       | Válido | Válido | Válido | Válido |
| CPF                | Válido | Válido | Inválido | Válido |
| E-mail             | Válido | Válido | Válido | Válido |
| Data de Nascimento | Válido | Válido | Válido | Válido |
| RG                 | Válido | Válido | Válido | Não preenchido |
| Órgão Expedidor    | Válido | Válido | Válido | Válido |
| Fone 1             | Válido | Válido | Inválido | Válido |
| Fone 2             | Válido | Válido | Válido | Válido |
| Rua                | Válido | Válido | Válido | Válido |
| Número             | Válido | Válido | Válido | Válido |
| Bairro             | Válido | Válido | Válido | Válido |
| Cidade             | Válido | Válido | Válido | Válido |
| Estado             | Válido | Válido | Válido | Válido |
| CEP                | Válido | Válido | Válido | Válido |
| Entidade           | Válido | Válido | Válido | Não preenchido |
| **Resultado**       | Professor Cadastrado | Professor Cadastrado | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |


### Roteiro de Teste

Considerar que há pelo menos um cadastro de aluno e um cadastro de Entidade nos roteiros de teste:

Aluno: 
* Nome = Jefferson Tomiatti 
* Registro CBJ = 103 

Entidade: 
* Nome = Arbos 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos aluno e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Professor” do sistema
4. Após o formulário de cadastro de professor abrir: 
    * Verificar pergunta se o novo professor já tem cadastro de Aluno
    * Selecionar opção "Sim"
    * Selecionar opção "Buscar Aluno" 
        * Após o formulário de busca de aluno abrir: 
        * Verificar se os campos estão vazios 
        * Digitar Nome = Jefferson Tomiatti 
        * Verificar se o aluno está na lista retornada 
        * Selecionar aluno encontrado 
    * Após o formulário de cadastro de professor abrir: 
    * Verificar se os campos estão preenchidos com os dados do Aluno selecionado
    * Selecionar Entidade = Arbos 
    * Finalizar Cadastro
5. Verificar se foi retornado mensagem de sucesso juntamente à carteirinha do professor.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos aluno e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Professor” do sistema
4. Após o formulário de cadastro de professor abrir: 
    * Verificar pergunta se o novo professor já tem cadastro de Aluno
    * Selecionar opção "Não"
    * Digitar Nome = Kleber Moura
    * Digitar Registro CBJ = 123 
    * Digitar CPF = 841.572.150-10 
    * Digitar E-mail = kleber.moura@gmail.com 
    * Digitar Data de Nascimento = 15/12/2022 
    * Digitar RG = 18.889.037-3 
    * Digitar Órgão Expedidor = SSP 
    * Digitar Fone 1 = 11 992366841 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
    * Selecionar Entidade = Arbos 
5. Verificar se foi retornado mensagem de sucesso juntamente à carteirinha do professor.

#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos aluno e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Professor” do sistema
4. Após o formulário de cadastro de professor abrir: 
    * Verificar pergunta se o novo professor já tem cadastro de Aluno
    * Selecionar opção "Não"
    * Digitar Nome = Kleber Moura
    * Digitar Registro CBJ = 123 
    * Digitar CPF = 1234.424.432-012
    * Digitar E-mail = kleber.moura@gmail.com 
    * Digitar Data de Nascimento = 15/12/2022 
    * Digitar RG = 18.889.037-3 
    * Digitar Órgão Expedidor = SSP 
    * Digitar Fone 1 = 11 99236abcd
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
    * Selecionar Entidade = Arbos 
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.


#### Cenário 04

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos aluno e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Professor” do sistema
4. Após o formulário de cadastro de professor abrir: 
    * Verificar pergunta se o novo professor já tem cadastro de Aluno
    * Selecionar opção "Não"
    * Digitar Nome = Kleber Moura
    * Digitar Registro CBJ = 123 
    * Digitar CPF = 841.572.150-10 
    * Digitar E-mail = kleber.moura@gmail.com 
    * Digitar Data de Nascimento = 15/12/2022 
    * Digitar RG = ""
    * Digitar Órgão Expedidor = SSP 
    * Digitar Fone 1 = 11 992366841 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
    * Selecionar Entidade = "" 
5. Verificar se foi retornada mensagem de erro com dados faltantes e pedido de inserção.



## 1.5 E6 - Atualizar Professor

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6.a | 
| Cenário 04 | Fluxo Principal | Fluxo Alternativo 6.b |


### Tabela de Decisão

| Cenário                                 | 01  | 02  | 03  | 04  |
|-----------------------------------------|-----|-----|-----|-----|
| Nome          | Válido | Válido         | Válido   | Não preenchido |
| Registro CBJ  | Válido | Não preenchido | Inválido | Válido         |
| **Resultado** | Professor atualizado | Professor atualizado | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |


### Roteiro de Teste

Considerar que há pelo menos um cadastro de professor nos roteiros de teste:

Professor: 
* Nome = Kleber Moura
* Registro CBJ = 123 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que professor está cadastrado no sistema
3. Selecionar a opção “Atualizar Professor do sistema
4. Após o formulário de atualização de professor abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Kleber Moura
    * Digitar Registro CBJ = 123 
5. Verificar se foi retornada mensagem confirmando atualização do professor

#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que professor está cadastrado no sistema
3. Selecionar a opção “Atualizar Professor” do sistema
4. Após o formulário de atualização de professor abrir: 
    *  Verificar se os campos estão vazios 
    *  Selecionar opção "Buscar Professor" 
        * Após o formulário de busca de professor abrir: 
        * Verificar se os campos estão vazios 
        * Digitar Nome = Kleber Moura
        * Verificar se o professor está na lista retornada 
        * Selecionar professor encontrado 
    * Após o formuário de atualização abrir: 
    * Digitar Nome = Kleber Moura
    * Selecionar opção "Atualizar Dados" 
5. Verificar se foi retornada mensagem confirmando atualização do professor


#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Garantir que professor está cadastrado no sistema
3. Selecionar a opção “Atualizar Professor do sistema
4. Após o formulário de atualização de professor abrir:
    *  Verificar se os campos estão vazios 
    *  Digitar Nome = Kleber Moura
    *  Digitar Registro CBJ = aa343f 
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.



#### Cenário 04

1. Garantir que o sistema esteja na tela inicial
2. Garantir que professor está cadastrado no sistema
3. Selecionar a opção “Atualizar Professor” do sistema
4. Após o formulário de atualização de professor abrir:
    *  Verificar se os campos estão vazios
    *  Digitar Nome = "" 
    *  Digitar Registro CBJ = 123
5. Verificar se foi retornada mensagem de erro com dados faltantes e pedido de inserção.







## 1.6 E8 - Buscar Professor

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de Decisão

| Cenário            | 01 | 02 |
|--------------------|----|----|
| Nome               | Válido | Válido |
| Registro CBJ       | Não Preenchido | Não Preenchido |
| **Resultado**      | Professor encontrado | Erro: Informa que nenhum professor foi encontrado com os dados |

### Roteiro de Teste

Considerar que há pelo menos um cadastro de professor nos roteiros de teste:

Professor: 
* Nome = Kleber Moura
* Registro CBJ = 123 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que professor está cadastrado no sistema
3. Selecionar a opção “Buscar Professor” do sistema
4. Após o formulário de busca de professor abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Kleber Moura
    * Digitar Registro CBJ = "" 
5. Verificar se foi retornado mensagem de sucesso juntamente aos dados do Professor.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que professor está cadastrado no sistema
3. Selecionar a opção “Buscar Professor” do sistema
4. Após o formulário de busca de professor abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Klebinha
    * Digitar Registro CBJ = "" 
5. Verificar se foi retornado mensagem de erro informando professor não encontrado.


## 1.7 E9 - Adicionar Entidade

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 5.a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 5.b |

### Tabela de Decisão

| Cenário            | 01 | 02 | 03 |
|--------------------|----|----|----|
| Nome               | Válido | Válido | Válido |
| CPNJ               | Válido | Inválido | Não preenchido|
| Fone 1             | Válido | Inválido | Válido |
| Fone 2             | Válido | Válido | Válido |
| Rua                | Válido | Válido | Não preenchido |
| Número             | Válido | Válido | Válido |
| Bairro             | Válido | Válido | Válido |
| Cidade             | Válido | Válido | Válido |
| Estado             | Válido | Válido | Válido |
| CEP                | Válido | Válido | Válido |
| **Resultado**       | Entidade cadastrada | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |

### Roteiro de Teste

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Selecionar a opção “Cadastrar Entidade" do sistema
3. Após o formulário de cadastro de entidade abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Arbos
    * Digitar CNPJ = 26.457.545/0001-15
    * Digitar Fone 1 = 11 992366841 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
4. Verificar se foi retornado mensagem de sucesso de cadastro de entidade.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Selecionar a opção “Cadastrar Entidade" do sistema
3. Após o formulário de cadastro de entidade abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Arbos
    * Digitar CNPJ = 26.457.545/000dfd1-15asdf
    * Digitar Fone 1 = 11 abcd45345 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = Rua Professora Maria Losangeles Navarro 
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.



#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Selecionar a opção “Cadastrar Entidade" do sistema
3. Após o formulário de cadastro de entidade abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Arbos
    * Digitar CNPJ = ""
    * Digitar Fone 1 = 11 992366841 
    * Digitar Fone 2 = 11 941773398 
    * Digitar Rua = ""
    * Digitar Número = 491 
    * Digitar Bairro = Parque Marajoara 
    * Digitar Cidade= Santo André 
    * Digitar Estado = São Paulo 
    * Digitar CEP = 09112-280 
5. Verificar se foi retornada mensagem de erro com dados faltantes e pedido de inserção.

## 1.8 E10 - Atualizar Entidade

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 04 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de Decisão

| Cenário            | 01 | 02 | 03 | 04 |
|--------------------|----|----|----|----|
| Nome | Válido | Válido | Válido | Não preenchido |
| CNPJ | Válido | Não preenchido| Inválido | Válido |
| **Resultado** | Entidade atualizada | Entidade atualizada | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |


### Roteiro de Teste

Considerar que há pelo menos um cadastro de entidade nos roteiros de teste:

Entidade: 
* Nome = Arbos
* CNPJ = 26.457.545/0001-15 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que entidade está cadastrado no sistema
3. Selecionar a opção “Atualizar Entidade do sistema
4. Após o formulário de atualização de entidade abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Arbos
    * Digitar CNPJ = 26.457.545/0001-15 
5. Verificar se foi retornada mensagem confirmando atualização da entidade

#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que entidade está cadastrado no sistema
3. Selecionar a opção “Atualizar Entidade" do sistema
4. Após o formulário de atualização de entidade abrir: 
    *  Verificar se os campos estão vazios 
    *  Selecionar opção "Buscar Entidade" 
        * Após o formulário de busca de entidade abrir: 
        * Verificar se os campos estão vazios 
        * Digitar Nome = Arbos
        * Verificar se a entidade está na lista retornada 
        * Selecionar entidade encontrada 
    * Após o formuário de atualização abrir: 
    * Digitar Nome = Arbos
    * Selecionar opção "Atualizar Dados" 
5. Verificar se foi retornada mensagem confirmando atualização da entidade


#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Garantir que entidade está cadastrada no sistema
3. Selecionar a opção “Atualizar Entidade do sistema
4. Após o formulário de atualização de entidade abrir:
    *  Verificar se os campos estão vazios 
    *  Digitar Nome = Arbos
    *  Digitar CNPJ = asdff26.457.545/abc1-15 
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.



#### Cenário 04

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir:
    *  Verificar se os campos estão vazios
    *  Digitar Nome = "" 
    *  Digitar CNPJ = 26.457.545/0001-15 
5. Verificar se foi retornada mensagem de erro com dados faltantes e pedido de inserção.


## 1.9 E12 - Buscar Entidade

### Tabela de Cenários

| Cenário 01 | Fluxo Principal |                       |
|------------|-----------------|-----------------------|
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de Decisão

| Cenário            | 01 | 02 |
|--------------------|----|----|
| Nome               | Válido | Válido |
| CNPJ               | Não Preenchido | Não Preenchido |
| **Resultado**      | Entidade encontrada | Erro: Informa que nenhum aluno foi encontrado com os dados |

### Roteiro de Teste

Considerar que há pelo menos um cadastro de entidade nos roteiros de teste:

Entidade: 
* Nome = Arbos
* CNPJ = 26.457.545/0001-15 

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que entidade está cadastrada no sistema
3. Selecionar a opção “Buscar Entidade" do sistema
4. Após o formulário de busca de entidade abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Arbos
    * Digitar CNPJ = "" 
5. Verificar se foi retornado mensagem de sucesso juntamente aos dados da Entidade.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que entidade está cadastrada no sistema
3. Selecionar a opção “Buscar Entidade" do sistema
4. Após o formulário de busca de entidade abrir: 
    * Verificar se os campos estão vazios 
    * Digitar Nome = Arvores 
    * Digitar CNPJ = "" 
5. Verificar se foi retornado mensagem de erro informando entidade não encontrada.