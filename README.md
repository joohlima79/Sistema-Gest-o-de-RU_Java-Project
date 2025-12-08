# Sistema de Restaurante Universitário

## 📋 Sobre o Projeto

Sistema de gerenciamento completo para automatizar as operações de um Restaurante Universitário (RU), desenvolvido como projeto avaliativo da disciplina de Programação Orientada a Objetos (POO). O sistema implementa os principais conceitos de POO como encapsulamento, herança, polimorfismo e interfaces.

**Autor:** Joanderson Borges de Lima  
**Disciplina:** Programação Orientada a Objetos  
**Versão:** 1.0  
**Data:** Novembro 2025

---

## 📋 Requisitos do Sistema

### Requisitos Funcionais (RF)

| ID | Descrição | Prioridade |
|----|-----------|------------|
| **RF01** | O sistema deve permitir autenticação de usuários com login e senha | Alta |
| **RF02** | O sistema deve realizar vendas com aplicação automática de descontos para alunos e cálculo de bônus para servidores | Alta |
| **RF03** | O sistema deve controlar o estoque de produtos, atualizando automaticamente após cada venda | Alta |
| **RF04** | O sistema deve processar pagamentos através de PIX, Dinheiro, Cartão de Crédito e Débito | Alta |
| **RF05** | O sistema deve gerar relatórios gerenciais de vendas, estoque e fluxo de clientes | Média |

### Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|----|-----------|-----------|
| **RNF01** | O sistema deve ser desenvolvido seguindo os princípios de Programação Orientada a Objetos (encapsulamento, herança, polimorfismo e abstração) | Manutenibilidade |
| **RNF02** | O sistema deve validar todos os dados de entrada (CPF com 11 dígitos, senhas com mínimo 6 caracteres, números de cartão com 16 dígitos) | Confiabilidade |
| **RNF03** | O sistema deve ser executado em qualquer ambiente com Java JDK 25 ou superior | Portabilidade |
| **RNF04** | O sistema deve fornecer feedback imediato ao usuário sobre o sucesso ou falha de cada operação | Usabilidade |
| **RNF05** | O código deve estar organizado em pacotes bem definidos (modelos, serviços, interfaces e view) seguindo boas práticas de arquitetura | Manutenibilidade |

---

## 🎯 Funcionalidades Principais

### 👥 Gestão de Usuários
- Cadastro e autenticação de usuários (Aluno, Servidor, Administrador)
- Sistema de permissões por tipo de usuário
- Alteração de senha
- Gerenciamento de perfis

### 🛒 Sistema de Compras
- Carrinho de compras com múltiplos itens
- Aplicação automática de descontos para alunos
- Cálculo de bônus para servidores
- Histórico completo de compras

### 💳 Formas de Pagamento
- **PIX:** Pagamento instantâneo com chave PIX
- **Dinheiro:** Cálculo automático de troco
- **Cartão de Crédito:** Parcelamento em até 12x com juros
- **Cartão de Débito:** Pagamento à vista

### 📦 Controle de Estoque
- Cadastro de produtos (Comestíveis e Bebidas)
- Controle de validade com ajuste automático de preços
- Atualização de estoque em tempo real
- Busca por categoria

### 📊 Relatórios Gerenciais
- Relatório de vendas (faturamento, ticket médio)
- Relatório de estoque (disponibilidade, produtos esgotados)
- Relatório de fluxo de clientes (visitantes, acessos)
- Relatório gerencial completo

### 🚪 Controle de Fluxo
- Registro de entrada de visitantes (CPF e nome)
- Histórico de acessos por visitante
- Identificação de clientes frequentes
- Limpeza automática de registros antigos

---

## 🏗️ Arquitetura do Sistema

### Estrutura de Pacotes

```
src/sistema/
├── Main.java                          # Classe principal
├── interfaces/                        # Interfaces do sistema
│   ├── Autenticavel.java             # Autenticação de usuários
│   ├── Avaliavel.java                # Sistema de avaliações
│   ├── Gerenciavel.java              # Operações CRUD genéricas
│   └── Pagavel.java                  # Processamento de pagamentos
├── modelos/                          # Modelos de dados
│   ├── pessoa/
│   │   ├── Pessoa.java               # Classe abstrata base
│   │   ├── Cliente.java              # Visitante do RU
│   │   └── usuario/
│   │       ├── Usuario.java          # Classe abstrata de usuário
│   │       ├── Aluno.java            # Usuário tipo Aluno
│   │       ├── Servidor.java         # Usuário tipo Servidor
│   │       └── Administrador.java    # Usuário tipo Admin
│   ├── produto/
│   │   ├── Produto.java              # Classe abstrata de produto
│   │   ├── Comestivel.java           # Produtos comestíveis
│   │   ├── Bebida.java               # Bebidas
│   │   └── NotaFiscal.java           # Documento fiscal
│   ├── compra/
│   │   ├── Compra.java               # Pedido de compra
│   │   ├── ItemCompra.java           # Item individual
│   │   └── StatusCompra.java         # Enum de status
│   ├── pagamento/
│   │   ├── FormaPagamento.java       # Classe abstrata
│   │   ├── Pix.java                  # Pagamento via PIX
│   │   ├── Dinheiro.java             # Pagamento em dinheiro
│   │   └── Cartao.java               # Pagamento com cartão
│   └── feedback/
│       └── Feedback.java             # Sistema de avaliações
├── servicos/                         # Camada de serviços
│   ├── UsuarioServicos.java          # Gerenciamento de usuários
│   ├── EstoqueServicos.java          # Gerenciamento de estoque
│   ├── CompraServicos.java           # Gerenciamento de compras
│   ├── FluxoClienteServicos.java     # Controle de fluxo
│   └── RelatorioServicos.java        # Geração de relatórios
└── view/                             # Interface com usuário
    ├── MenuPrincipal.java            # Menu inicial
    ├── MenuAluno.java                # Menu do aluno
    ├── MenuServidor.java             # Menu do servidor
    └── MenuAdministrador.java        # Menu do administrador
```

---

## 🔑 Conceitos de POO Implementados

### 1. **Encapsulamento**
- Atributos privados com getters e setters
- Validação de dados nos métodos
- Proteção de informações sensíveis (senhas)

### 2. **Herança**
```
Pessoa (abstrata)
├── Cliente
└── Usuario (abstrata)
    ├── Aluno
    ├── Servidor
    └── Administrador

Produto (abstrata)
├── Comestivel
├── Bebida
└── NotaFiscal

FormaPagamento (abstrata)
├── Pix
├── Dinheiro
└── Cartao
```

### 3. **Polimorfismo**
- Sobrescrita de métodos (`calcularPrecoFinal()`, `exibirMenu()`)
- Sobrecarga de métodos (`calcularBonus()`, `calcularPrecoFinal()`)
- Uso de interfaces para comportamentos comuns

### 4. **Abstração**
- Classes abstratas (`Pessoa`, `Usuario`, `Produto`, `FormaPagamento`)
- Métodos abstratos para comportamentos específicos
- Interfaces para contratos de comportamento

### 5. **Interfaces**
- `Autenticavel`: Autenticação de usuários
- `Gerenciavel<T>`: Operações CRUD genéricas
- `Pagavel`: Processamento de pagamentos
- `Avaliavel`: Sistema de avaliações

---

## 🚀 Como Executar

### Pré-requisitos
- Java JDK 25 ou superior
- IDE Java (IntelliJ IDEA, Eclipse, NetBeans ou VS Code)

### Passos para Execução

1. **Clone o repositório**
```bash
git clone <url-do-repositorio>
cd SistemaDeRestauranteUniversitario
```

2. **Abra o projeto na sua IDE**
    - IntelliJ IDEA: File > Open > Selecione a pasta do projeto
    - Eclipse: File > Import > Existing Projects into Workspace
    - VS Code: File > Open Folder

3. **Execute a classe Main**
    - Navegue até `src/sistema/Main.java`
    - Execute o método `main()`

4. **Use as credenciais de teste** (veja seção abaixo)

---

## 🔐 Credenciais de Teste

### 👨‍🎓 Aluno
```
Login: joao.silva
Senha: senha123
Benefícios:
  - Desconto base: 10%
  - Desconto adicional: 1% por semestre cursado
  - Desconto total atual: 11% (3º semestre)
  - Desconto máximo: 20%
```

**Aluno Secundário:**
```
Login: pedro.santos
Senha: senha456
Curso: Ciência da Computação
```

### 👔 Servidor
```
Login: carlos.souza
Senha: admin123
Benefícios:
  - Bônus base: 10% do salário
  - Bônus adicional: 1% por ano de serviço
  - Bônus total atual: 15% (5 anos)
  - Salário: R$ 5.000,00
  - Bônus calculado: R$ 750,00
```

### 👨‍💼 Administrador
```
Login: ana.admin
Senha: admin456
Permissões:
  - Nível de acesso: MASTER
  - Gerenciamento completo do sistema
  - Acesso a todos os relatórios
  - Backup e configurações
```

### 👥 Cliente/Visitante
```
Acesso sem login
Registro via CPF e Nome completo
Exemplo:
  CPF: 11111111111
  Nome: Maria Eduarda Oliveira Costa
```

---

## 📊 Dados Pré-carregados

### Produtos no Estoque

| Código | Produto | Categoria | Preço | Estoque |
|--------|---------|-----------|-------|---------|
| P001 | Sanduíche Natural | Lanche | R$ 12,50 | 50 un |
| P002 | Suco de Laranja Natural | Bebida | R$ 6,00 | 100 un |
| P003 | Bolo de Chocolate | Doce | R$ 15,00 | 20 un |
| P004 | Refrigerante Cola | Bebida | R$ 5,50 | 150 un |
| P005 | Pizza Marguerita | Refeição | R$ 35,00 | 15 un |

### Visitantes Registrados

| CPF | Nome | Acessos |
|-----|------|---------|
| 11111111111 | Maria Eduarda Oliveira Costa | 3 |
| 22222222222 | José Silva Santos | 1 |
| 33333333333 | Ana Paula Rodrigues | 1 |

---

## 🎮 Guia de Uso

### Para Alunos

1. **Fazer Login**
    - Use as credenciais de aluno
    - O sistema registra automaticamente sua entrada

2. **Comprar Ticket**
    - Selecione produtos disponíveis digitando o código
    - Adicione a quantidade desejada
    - Digite 'F' para finalizar ou 'C' para cancelar
    - Seu desconto será aplicado automaticamente
    - Escolha a forma de pagamento

3. **Consultar Histórico**
    - Visualize todas as suas compras anteriores
    - Veja detalhes de cada pedido

4. **Alterar Senha**
    - Digite a senha atual
    - Digite a nova senha (mínimo 6 caracteres)

### Para Servidores

1. **Gerenciar Estoque**
    - Adicionar novos produtos
    - Remover produtos
    - Atualizar preços e quantidades
    - Listar produtos disponíveis

2. **Processar Vendas**
    - Interface para vendas no caixa

3. **Consultar Relatórios**
    - Relatório de estoque
    - Visualizar seu bônus calculado

4. **Alterar Senha**
    - Atualizar credenciais de acesso

### Para Administradores

1. **Gerenciar Usuários**
    - Visualizar todos os usuários cadastrados
    - Ver informações por tipo (Aluno, Servidor)

2. **Gerenciar Produtos**
    - Controle completo do estoque
    - Adicionar, editar, remover produtos

3. **Relatórios Gerenciais**
    - **Vendas:** Faturamento, ticket médio, total de vendas
    - **Estoque:** Produtos disponíveis, esgotados, total de itens
    - **Fluxo:** Visitantes únicos, acessos totais, frequentes
    - **Completo:** Consolidação de todos os relatórios

4. **Registrar Visitante**
    - Cadastro rápido via CPF e nome
    - Sistema registra automaticamente o acesso

5. **Consultar Fluxo**
    - Ver todos os visitantes
    - Buscar por CPF
    - Limpar registros antigos (por dias de inatividade)

6. **Configurações e Backup**
    - Visualizar configurações do sistema
    - Realizar backup dos dados

---

## 💰 Sistema de Descontos e Bônus

### Descontos para Alunos

```java
Desconto Base: 10%
Desconto por Semestre: 0,5% por semestre cursado
Desconto Máximo: 20%

Exemplo:
- Aluno no 1º semestre: 10%
- Aluno no 3º semestre: 11% (10% + 1,5%)
- Aluno no 8º semestre: 13,5% (10% + 3,5%)
- Aluno no 20º semestre: 20% (limite máximo)
```

### Bônus para Servidores

```java
Bônus Base: 10% do salário
Bônus por Ano: 1% adicional por ano de serviço

Exemplo (Salário: R$ 5.000,00):
- Servidor com 0 anos: R$ 500,00 (10%)
- Servidor com 5 anos: R$ 750,00 (15%)
- Servidor com 10 anos: R$ 1.000,00 (20%)
```

### Descontos Automáticos por Validade

```java
Produtos Comestíveis:
- Vencido: Indisponível para venda (R$ 0,00)
- 1-2 dias: 50% de desconto
- 3-5 dias: 30% de desconto
- 6-10 dias: 10% de desconto
- 11+ dias: Preço normal
```

### Acréscimos para Bebidas

```java
Bebida Gelada: +15% no preço
Volume > 500ml: +5% no preço

Exemplo (Suco R$ 6,00):
- Natural 500ml: R$ 6,00
- Gelado 500ml: R$ 6,90
- Natural 600ml: R$ 6,30
- Gelado 600ml: R$ 7,24
```

---

## 💳 Formas de Pagamento Detalhadas

### PIX
- Pagamento instantâneo
- Aceita chave: CPF, telefone, e-mail ou chave aleatória
- Sem taxas adicionais
- Comprovante com data/hora

### Dinheiro
- Cálculo automático de troco
- Validação de valor insuficiente
- Comprovante com valores detalhados

### Cartão de Crédito
- Parcelamento em até 12x
- Taxa de juros: 2% ao mês
- Validação de número (16 dígitos)
- Validação de CVV (3 dígitos)

**Exemplo de Parcelamento:**
```
Valor: R$ 100,00
- 1x: R$ 100,00 (sem juros)
- 3x: R$ 34,00 (total: R$ 102,00)
- 6x: R$ 17,33 (total: R$ 104,00)
- 12x: R$ 9,17 (total: R$ 110,00)
```

### Cartão de Débito
- Pagamento à vista (sem parcelamento)
- Validação de número (16 dígitos)
- Validação de CVV (3 dígitos)
- Sem taxas adicionais

---

## 📈 Relatórios Disponíveis

### 1. Relatório de Vendas
```
- Total de vendas realizadas
- Faturamento total acumulado
- Ticket médio por compra
- Detalhamento por período
```

### 2. Relatório de Estoque
```
- Total de produtos cadastrados
- Produtos disponíveis em estoque
- Produtos esgotados
- Quantidade total de itens
- Alertas de validade próxima
```

### 3. Relatório de Fluxo de Clientes
```
- Total de visitantes únicos
- Total de acessos registrados
- Visitantes do dia atual
- Top 5 visitantes mais frequentes
- Histórico de acessos com horários
```

### 4. Relatório Gerencial Completo
```
- Consolidação de todos os relatórios acima
- Visão geral do restaurante
- Indicadores de performance
```

---

## 🔧 Funcionalidades Técnicas

### Validações Implementadas

**CPF:**
- Exatamente 11 dígitos numéricos
- Remoção automática de formatação

**Senha:**
- Mínimo 6 caracteres
- Validação na autenticação
- Alteração segura com verificação

**Estoque:**
- Verificação de disponibilidade antes da venda
- Atualização automática após compra
- Alertas de produtos esgotados

**Pagamento:**
- Validação de dados do cartão
- Verificação de valor suficiente (dinheiro)
- Processamento condicional

### Persistência de Dados

O sistema utiliza estruturas em memória:
- `HashMap` para acesso rápido por chave
- `ArrayList` para listas ordenadas
- Dados inicializados no método `inicializarSistema()`

**Nota:** Em uma versão futura, pode-se implementar persistência em banco de dados ou arquivos.

---

## 🎯 Diferenciais do Sistema

### 1. **Arquitetura Limpa**
- Separação clara de responsabilidades
- Padrão MVC adaptado
- Camada de serviços isolada

### 2. **Código Reutilizável**
- Interface `Gerenciavel<T>` genérica
- Herança bem estruturada
- Métodos polimórficos

### 3. **Experiência do Usuário**
- Menus intuitivos e organizados
- Mensagens claras e informativas
- Feedback imediato de ações

### 4. **Segurança**
- Senhas protegidas (não exibidas)
- Validação de permissões
- Autenticação obrigatória

### 5. **Escalabilidade**
- Fácil adição de novos tipos de usuário
- Novos produtos através de herança
- Novas formas de pagamento extensíveis

---

## 📝 Exemplos de Uso

### Exemplo 1: Aluno Fazendo Compra

```
1. Login com joao.silva / senha123
2. Menu Aluno > Comprar ticket
3. Selecionar produtos:
   - P001 (Sanduíche) x2
   - P002 (Suco) x1
4. Finalizar (F)
5. Ver resumo com desconto de 11% aplicado
6. Escolher pagamento: PIX
7. Informar chave: joao.silva@email.com
8. Confirmar e receber comprovante
```

### Exemplo 2: Servidor Gerenciando Estoque

```
1. Login com carlos.souza / admin123
2. Menu Servidor > Gerenciar estoque
3. Adicionar produto:
   - Tipo: Bebida
   - Código: P006
   - Nome: Café Expresso
   - Preço: 4.50
   - Quantidade: 200
   - Volume: 50ml
4. Produto adicionado com sucesso
5. Consultar relatório de estoque
6. Ver bônus calculado: R$ 750,00
```

### Exemplo 3: Admin Registrando Visitante

```
1. Login com ana.admin / admin456
2. Menu Administrador > Registrar Visitante
3. Informar:
   - CPF: 44444444444
   - Nome: Carlos Eduardo Mendes
4. Sistema registra e exibe:
   - Visitante registrado
   - Número de acessos: 1
   - Data/hora do acesso
5. Consultar fluxo > Ver todos visitantes
6. Verificar novo visitante na lista
```

---

## 🐛 Tratamento de Erros

### Erros Comuns e Soluções

**Login Inválido:**
```
Erro: "Login ou senha incorretos!"
Solução: Verifique as credenciais de teste
```

**Produto Não Encontrado:**
```
Erro: "Produto não encontrado!"
Solução: Digite o código exato (ex: P001)
```

**Estoque Insuficiente:**
```
Erro: "Estoque insuficiente para [produto]"
Solução: Escolha quantidade menor ou outro produto
```

**CPF Inválido:**
```
Erro: "CPF inválido! Deve conter 11 dígitos."
Solução: Digite apenas números, sem pontos ou traços
```

**Senha Curta:**
```
Erro: "Senha deve ter no mínimo 6 caracteres!"
Solução: Crie uma senha com pelo menos 6 caracteres
```

**Pagamento Recusado:**
```
Erro: "Erro ao processar pagamento!"
Possíveis causas:
- Cartão: número inválido (não são 16 dígitos)
- Cartão: CVV inválido (não são 3 dígitos)
- Dinheiro: valor insuficiente
- PIX: chave vazia
```

---

## 🔄 Fluxos do Sistema

### Fluxo de Compra Completo

```mermaid
1. Usuário faz login
2. Acesso ao menu (Aluno/Servidor/Admin)
3. Seleciona "Comprar ticket"
4. Sistema lista produtos disponíveis
5. Usuário adiciona produtos ao carrinho
6. Usuário finaliza seleção (F)
7. Sistema calcula desconto (se aluno)
8. Sistema exibe resumo da compra
9. Usuário escolhe forma de pagamento
10. Sistema valida pagamento
11. Sistema atualiza estoque
12. Sistema registra compra
13. Sistema exibe comprovante
14. Compra concluída com sucesso
```

### Fluxo de Autenticação

```mermaid
1. Sistema inicia
2. Exibe menu principal
3. Usuário escolhe "Login"
4. Sistema solicita login e senha
5. Sistema busca usuário no banco
6. Sistema valida credenciais
   - Válido: Redireciona para menu específico
   - Inválido: Exibe erro e retorna ao menu
7. Sistema verifica tipo de usuário
8. Carrega menu apropriado
9. Registra acesso (se aplicável)
```

---

## 🎓 Conceitos Acadêmicos Demonstrados

### 1. Classes e Objetos
- Modelagem do mundo real (Pessoa, Produto, Compra)
- Instanciação e manipulação de objetos
- Estado e comportamento encapsulados

### 2. Herança
- Hierarquia de classes bem definida
- Reuso de código através de classes base
- Especialização de comportamentos

### 3. Polimorfismo
- Sobrescrita: `calcularPrecoFinal()` em cada produto
- Sobrecarga: Múltiplas versões de `calcularBonus()`
- Substituição de Liskov: Uso de classes filhas no lugar das pais

### 4. Abstração
- Classes abstratas definem contratos
- Métodos abstratos forçam implementação
- Esconde complexidade do usuário

### 5. Encapsulamento
- Atributos privados
- Acesso controlado via getters/setters
- Validação de dados

### 6. Interfaces
- Contratos de comportamento
- Múltipla implementação
- Desacoplamento de código

### 7. Coleções Java
- `HashMap` para busca O(1)
- `ArrayList` para listas dinâmicas
- Streams para operações funcionais

### 8. Enum
- `StatusCompra` para estados
- `TipoCartao` para categorização
- Type-safety em tempo de compilação

### 9. Generics
- `Gerenciavel<T>` para tipo genérico
- Reuso de código com type-safety
- Flexibilidade sem perder tipagem

### 10. Lambda e Streams
```java
produtos.stream()
    .filter(p -> p.getQuantidadeEstoque() > 0)
    .forEach(System.out::println);
```

---

## 📚 Referências e Documentação

### Javadoc
Todas as classes possuem documentação completa:
- `@author`: Joanderson Borges de Lima
- `@version`: 1.0
- `@param`: Descrição dos parâmetros
- `@return`: Descrição do retorno
- `@since`: Data de criação

### Padrões Utilizados
- **MVC:** Model-View-Controller adaptado
- **Service Layer:** Camada de serviços
- **DAO Pattern:** Data Access Object (conceitual)
- **Strategy:** Formas de pagamento
- **Template Method:** Classes abstratas

---

## 🚧 Possíveis Melhorias Futuras

### Técnicas
- [ ] Persistência em banco de dados (MySQL, PostgreSQL)
- [ ] Serialização de objetos em arquivos
- [ ] API REST para integração externa
- [ ] Testes unitários (JUnit)
- [ ] Logs de sistema
- [ ] Criptografia de senhas (BCrypt)

### Funcionais
- [ ] Sistema de reservas de mesas
- [ ] Cardápio digital com fotos
- [ ] Programa de fidelidade
- [ ] Notificações por email/SMS
- [ ] Integração com sistemas de pagamento reais
- [ ] Dashboard com gráficos
- [ ] Aplicativo mobile
- [ ] Sistema de feedback e avaliações completo

### Interface
- [ ] Interface gráfica (JavaFX ou Swing)
- [ ] Web interface (Spring Boot + Thymeleaf)
- [ ] App mobile (Android/iOS)
- [ ] Design responsivo

---

## 📞 Contato e Suporte

**Desenvolvedor:** Joanderson Borges de Lima  
**Email:** [Seu email se desejar incluir]  
**Disciplina:** Programação Orientada a Objetos  
**Instituição:** [Sua instituição]

### Como Reportar Problemas
1. Descreva o erro detalhadamente
2. Informe os passos para reproduzir
3. Inclua mensagens de erro (se houver)
4. Especifique seu ambiente (SO, versão do Java)

---

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos como parte da disciplina de Programação Orientada a Objetos.

---

## ✅ Checklist de Funcionalidades

- [x] Sistema de autenticação multi-nível
- [x] Gestão de usuários (CRUD)
- [x] Gestão de produtos (CRUD)
- [x] Carrinho de compras
- [x] Sistema de descontos automáticos
- [x] Múltiplas formas de pagamento
- [x] Controle de estoque em tempo real
- [x] Relatórios gerenciais completos
- [x] Controle de fluxo de visitantes
- [x] Histórico de compras
- [x] Cálculo de bônus para servidores
- [x] Validação de dados
- [x] Tratamento de erros
- [x] Documentação completa

---

## 🎉 Agradecimentos

Projeto desenvolvido com dedicação para demonstrar os conceitos fundamentais de Programação Orientada a Objetos, aplicando boas práticas de desenvolvimento e arquitetura de software.

**Obrigado por utilizar o Sistema de Restaurante Universitário!** 🍽️

---

**Última atualização:** Dezembro 2025  
**Versão do README:** 1.0