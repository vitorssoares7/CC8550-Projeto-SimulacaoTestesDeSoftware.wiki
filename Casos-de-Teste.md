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
| **Resultado**      | Aluno Cadastrado e carteira emitida | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |

### Roteiro de Teste

Considerar que há pelo menos um cadastro de Professor e um cadastro de Entidade nos roteiros de teste:

Professor: <br />
&nbsp;&nbsp; - Nome = Kleginaldo Rossi <br />
&nbsp;&nbsp; - Registro CBJ = 108 <br /><br />

Entidade: <br />
&nbsp;&nbsp; - Nome = Arbos <br />

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos professor e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Aluno” do sistema
4. Após o formulário de cadastro de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = Vitorio Lotto <br />
&nbsp;&nbsp; - Digitar Registro CBJ = 164 <br />
&nbsp;&nbsp; - Digitar CPF = 841.572.150-10 <br />
&nbsp;&nbsp; - Digitar E-mail = vitorio.lotto@gmail.com <br />
&nbsp;&nbsp; - Digitar Data de Nascimento = 15/12/2022 <br />
&nbsp;&nbsp; - Digitar RG = 18.889.037-3 <br />
&nbsp;&nbsp; - Digitar Órgão Expedidor = SSP <br />
&nbsp;&nbsp; - Digitar Fone 1 = 11 992366841 <br />
&nbsp;&nbsp; - Digitar Fone 2 = 11 941773398 <br />
&nbsp;&nbsp; - Digitar Rua = Rua Professora Maria Losangeles Navarro <br />
&nbsp;&nbsp; - Digitar Número = 491 <br />
&nbsp;&nbsp; - Digitar Bairro = Parque Marajoara <br />
&nbsp;&nbsp; - Digitar Cidade= Santo André <br />
&nbsp;&nbsp; - Digitar Estado = São Paulo <br />
&nbsp;&nbsp; - Digitar CEP = 09112-280 <br />
&nbsp;&nbsp; - Digitar Professor = Kleginaldo <br />
&nbsp;&nbsp; - Digitar Entidade = Arbos <br />
5. Verificar se foi retornado mensagem de sucesso juntamente à carteirinha do aluno.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos professor e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Aluno” do sistema
4. Após o formulário de cadastro de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = Vitorio Lotto <br />
&nbsp;&nbsp; - Digitar Registro CBJ = 164 <br />
&nbsp;&nbsp; - Digitar CPF = 453.452.345-23 <br />
&nbsp;&nbsp; - Digitar E-mail = vitorio.lotto@gmail.com <br />
&nbsp;&nbsp; - Digitar Data de Nascimento = 15/12/2022 <br />
&nbsp;&nbsp; - Digitar RG = 18.889.037-3 <br />
&nbsp;&nbsp; - Digitar Órgão Expedidor = SSP <br />
&nbsp;&nbsp; - Digitar Fone 1 = 11 a92E66841 <br />
&nbsp;&nbsp; - Digitar Fone 2 = 11 941773398 <br />
&nbsp;&nbsp; - Digitar Rua = Rua Professora Maria Losangeles Navarro <br />
&nbsp;&nbsp; - Digitar Número = 491 <br />
&nbsp;&nbsp; - Digitar Bairro = Parque Marajoara <br />
&nbsp;&nbsp; - Digitar Cidade= Santo André <br />
&nbsp;&nbsp; - Digitar Estado = São Paulo <br />
&nbsp;&nbsp; - Digitar CEP = 09112-280 <br />
&nbsp;&nbsp; - Digitar Professor = Kleginaldo <br />
&nbsp;&nbsp; - Digitar Entidade = Arbos <br />
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.



#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Garantir que ambos professor e entidade estejam cadastrados corretamente
3. Selecionar a opção “Cadastrar Aluno” do sistema
4. Após o formulário de cadastro de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = Vitorio Lotto <br />
&nbsp;&nbsp; - Digitar Registro CBJ = 164 <br />
&nbsp;&nbsp; - Digitar CPF = 841.572.150-10 <br />
&nbsp;&nbsp; - Digitar E-mail = vitorio.lotto@gmail.com <br />
&nbsp;&nbsp; - Digitar Data de Nascimento = 15/12/2022 <br />
&nbsp;&nbsp; - Digitar RG = "" <br />
&nbsp;&nbsp; - Digitar Órgão Expedidor = SSP <br />
&nbsp;&nbsp; - Digitar Fone 1 = 11 992366841 <br />
&nbsp;&nbsp; - Digitar Fone 2 = 11 941773398 <br />
&nbsp;&nbsp; - Digitar Rua = Rua Professora Maria Losangeles Navarro <br />
&nbsp;&nbsp; - Digitar Número = 491 <br />
&nbsp;&nbsp; - Digitar Bairro = Parque Marajoara <br />
&nbsp;&nbsp; - Digitar Cidade= Santo André <br />
&nbsp;&nbsp; - Digitar Estado = São Paulo <br />
&nbsp;&nbsp; - Digitar CEP = 09112-280 <br />
&nbsp;&nbsp; - Digitar Professor = "" <br />
&nbsp;&nbsp; - Digitar Entidade = Arbos <br />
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
| **Resultado**      | Aluno Cadastrado e carteira emitida | Erro: Informa que nenhum aluno foi encontrado com os dados |

### Roteiro de Teste

Considerar que há pelo menos um cadastro de aluno nos roteiros de teste:

Aluno: <br />
&nbsp;&nbsp; - Nome = Jefferson Tomiatti <br />
&nbsp;&nbsp; - Registro CBJ = 103 <br /><br />

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Buscar Aluno” do sistema
4. Após o formulário de busca de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = Jefferson Tomiatti <br />
&nbsp;&nbsp; - Digitar Registro CBJ = "" <br />
5. Verificar se foi retornado mensagem de sucesso juntamente aos dados do Aluno.



#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Buscar Aluno” do sistema
4. Após o formulário de busca de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = Jeffinha <br />
&nbsp;&nbsp; - Digitar Registro CBJ = "" <br />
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
| **Resultado**      | Aluno atualizado | Aluno atualizado | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |


### Roteiro de Teste

Considerar que há pelo menos um cadastro de aluno nos roteiros de teste:

Aluno: <br />
&nbsp;&nbsp; - Nome = Jefferson Tomiatti <br />
&nbsp;&nbsp; - Registro CBJ = 103 <br /><br />

#### Cenário 01

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = Jefferson Tomiatti <br />
&nbsp;&nbsp; - Digitar Registro CBJ = 103 <br />
5. Verificar se foi retornada mensagem confirmando atualização do aluno

#### Cenário 02

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Selecionar opção "Buscar Aluno" <br />
&nbsp;&nbsp;&nbsp;&nbsp; - Após o formulário de busca de aluno abrir: <br />
&nbsp;&nbsp;&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp;&nbsp;&nbsp; - Digitar Nome = Jefferson Tomiatti <br />
&nbsp;&nbsp;&nbsp;&nbsp; - Verificar se o aluno está na lista retornada <br />
&nbsp;&nbsp;&nbsp;&nbsp; - Selecionar aluno encontrado <br />
&nbsp;&nbsp; - Após o formuário de atualização abrir: <br />
&nbsp;&nbsp; - Digitar Nome = Jefferson Tomiatti <br />
&nbsp;&nbsp; - Selecionar opção "Atualizar Dados" <br />
5. Verificar se foi retornada mensagem confirmando atualização do aluno


#### Cenário 03

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = Jefferson Tomiatti <br />
&nbsp;&nbsp; - Digitar Registro CBJ = aa343f <br />
5. Verificar se foi retornada mensagem de erro com dados inválidos e pedido de correção.



#### Cenário 04

1. Garantir que o sistema esteja na tela inicial
2. Garantir que aluno está cadastrado no sistema
3. Selecionar a opção “Atualizar Aluno” do sistema
4. Após o formulário de atualização de aluno abrir: <br />
&nbsp;&nbsp; - Verificar se os campos estão vazios <br />
&nbsp;&nbsp; - Digitar Nome = "" <br />
&nbsp;&nbsp; - Digitar Registro CBJ = 103 <br />
5. Verificar se foi retornada mensagem de erro com dados faltantes e pedido de inserção.





## 1.5 E5 - Adicionar Professor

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
| **Resultado**      | Professor Cadastrado | Professor Cadastrado | Erro: Informa dados inválidos e requere correção | Erro: Informa dados faltantes e requere inserção |


### Roteiro de Teste

Considerar que há pelo menos um cadastro de Entidade nos roteiros de teste:

Entidade: <br />
&nbsp;&nbsp; - Nome = Arbos <br />