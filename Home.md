# 1 - Introdução

## 1.1 - Propósito

Este documento define os requisitos específicos para o Sistema para a Federação Piauiense de Judô e detalha as especificações das funcionalidades, capacidades, atributos críticos e outras características do sistema proposto.

## 1.2 - Escopo

O Sistema prosposto irá ajudar na parte adminstrativa da Federação Piauiense de Judô (FPIJ), sendo responsável por manter dados cadastrais de alunos e professores filiados à mesma, bem como das entidades e outras entidades que oferecem prática de Judô no estado do Piauí. Será responsável também por gerenciar e emitir a carteira de filiado da Federação.  

Atualmente a FPIJ já utiliza um pequeno banco de dados desenvolvido com a tecnologia Microsoft Access que armazena do registro dos filiados da federação. Este projeto visa realizar uma remodelagem do sistema existente e a migração dos dados já existentes, minimizando a inconsistência e a redundância de dados do sistema atual.

## 1.3 - Stakeholders Principais

Durante as entrevistas foram encontrados os seguites Stakeholders:  

* Presidente da Federação Piauiense de Judô; 

* Secretário da Federação Piauiense de Judô; 

* Os atletas e professores filiados à Federação;

## 1.4 Acrônimos e Abreviações

| Acrônimos/Abreviação     | Termo Expandido                                                                   |
|--------------------------|-----------------------------------------------------------------------------------|
| FPIJ                     | Federação Piauiense de Judô do Piauí                                              |
| SGBD                     | Sistema Gerenciador de Banco de Dados                                             |
| RF                       | Requisito Funcional                                                               |
| RNF                      | Requisito Não Funcional                                                           |
| Banco de Dados Embarcado | Banco de dados embutido na aplicação, sem a necessidade de uma instalação à parte |
| GUI                      | Interface Gráfica de Usuário (Graphic User Interface)                             |

# 2 - RESTRIÇÕES 

## 2.1 - Restrições de Equipe e Processo de Desenvolvimento

Uma restrição é o fato de a equipe ser formada por apenas dois desenvolvedores, que ficaram responsáveis tanto pela parte de projeto do sistema, quanto pela administração do banco de dados e pela implementação do sistema. 

## 2.2 - Restrições Ambientais e de Tecnologia

Pelo fato de a Federação não poder bancar os custos da compra de ambientes integrados para desenvolvimento e sistemas de gerenciamento de banco de dados proprietários, a implementação do sistema proposto deverá ser baseada em software livre. 

## 2.3 - Restrições de Entrega e Implantação

Deve-se preferencialmente optar pela utilização de um SGBD embarcado, evitando assim que o usuário tenha necessidade de instalar e configurar o mesmo além da própria instalação da aplicação.


