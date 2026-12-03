# CadastroPOO — Sistema de Cadastro de Pessoas em Java

![Java](https://img.shields.io/badge/Java-11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![NetBeans](https://img.shields.io/badge/NetBeans-Ant%20Project-1B6AC6?style=for-the-badge&logo=apache-netbeans-ide&logoColor=white)
![Estácio](https://img.shields.io/badge/Est%C3%A1cio-DGT2811-0055A4?style=for-the-badge)

Projeto desenvolvido para a disciplina **DGT2811 — Programação Back-end Com Java** (Estácio, turma 9001 — 2024.5).  
Trata-se de uma aplicação de console orientada a objetos para gerenciamento de cadastros de **Pessoas Físicas** e **Pessoas Jurídicas**, com operações completas de CRUD em memória e **persistência em arquivos binários** via serialização nativa do Java.

---

## Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Conceitos e Arquitetura](#-conceitos-e-arquitetura)
- [Estrutura do Repositório](#-estrutura-do-reposit%C3%B3rio)
- [Funcionalidades do Menu](#-funcionalidades-do-menu)
- [Como Executar](#-como-executar)
- [Relatório Técnico](#-relat%C3%B3rio-t%C3%A9cnico)
- [Autor](#-autor)

---

## Sobre o Projeto

O **CadastroPOO** foi dividido em dois procedimentos principais dentro da classe [`CadastroPOO`](src/cadastropoo/CadastroPOO.java):

1. **1º Procedimento (Validação das Entidades e Persistência):** instancia objetos de `PessoaFisica` e `PessoaJuridica`, armazena nos respectivos repositórios, persiste os dados nos arquivos binários `pessoas_fisicas.bin` e `pessoas_juridicas.bin`, recupera os dados em novas instâncias de repositório e exibe o resultado no console.
2. **2º Procedimento (Cadastro em Modo Texto):** disponibiliza um menu interativo via `Scanner` para incluir, alterar, excluir, consultar, salvar e recuperar registros utilizando um prefixo definido pelo usuário (`<prefixo>.fisica.bin` e `<prefixo>.juridica.bin`).

---

## Conceitos e Arquitetura

O código separa as **entidades de domínio** das **classes de repositório**, concentrando no pacote `model` toda a modelagem e manipulação dos dados:

| Classe | Pacote | Responsabilidade |
| :--- | :--- | :--- |
| [`Pessoa`](src/model/Pessoa.java) | `model` | Superclasse base que implementa `Serializable`, contendo `id`, `nome`, construtores, *getters/setters* e `exibir()`. |
| [`PessoaFisica`](src/model/PessoaFisica.java) | `model` | Subclasse de `Pessoa` com `cpf` e `idade`, sobrescrevendo `exibir()` (`@Override`). |
| [`PessoaJuridica`](src/model/PessoaJuridica.java) | `model` | Subclasse de `Pessoa` com `cnpj`, sobrescrevendo `exibir()` (`@Override`). |
| [`PessoaFisicaRepo`](src/model/PessoaFisicaRepo.java) | `model` | Gerencia uma lista (`ArrayList<PessoaFisica>`) com CRUD (`inserir`, `alterar`, `excluir`, `obter`, `obterTodos`) e persistência (`persistir`, `recuperar`). |
| [`PessoaJuridicaRepo`](src/model/PessoaJuridicaRepo.java) | `model` | Gerencia uma lista (`ArrayList<PessoaJuridica>`) com CRUD (`inserir`, `alterar`, `excluir`, `obter`, `obterTodos`) e persistência (`persistir`, `recuperar`). |
| [`CadastroPOO`](src/cadastropoo/CadastroPOO.java) | `cadastropoo` | Ponto de entrada (`main`), execução inicial dos repositórios e loop do menu interativo em modo texto. |

### Pilares aplicados

- **Herança e Polimorfismo:** `PessoaFisica` e `PessoaJuridica` herdam atributos e métodos de `Pessoa` e especializam o método `exibir()`.
- **Encapsulamento:** atributos protegidos/privados acessados por meio de *getters* e *setters*.
- **Persistência Binária:** uso de `Serializable`, `ObjectOutputStream` e `ObjectInputStream` para gravar e restaurar coleções de objetos em disco.
- **Tratamento de Exceções:** propagação (`throws Exception`) nos métodos de I/O dos repositórios e captura com `try/catch` nas opções de salvar e recuperar dados no menu.

---

## Estrutura do Repositório

```text
DGT2811-Programacao-Back-end-Com-Java/
├── nbproject/                          # Configurações do projeto Ant no NetBeans (JDK 11)
├── src/
│   ├── cadastropoo/
│   │   └── CadastroPOO.java            # Classe principal e menu interativo
│   └── model/
│       ├── Pessoa.java                 # Superclasse serializável
│       ├── PessoaFisica.java           # Entidade Pessoa Física
│       ├── PessoaFisicaRepo.java       # Repositório e persistência de Pessoa Física
│       ├── PessoaJuridica.java         # Entidade Pessoa Jurídica
│       └── PessoaJuridicaRepo.java     # Repositório e persistência de Pessoa Jurídica
├── build.xml                           # Script de build Apache Ant
├── manifest.mf                         # Manifesto do pacote JAR
└── Relatorio_missao_pratica_program_backend_java - JOÃO VICTOR DE AMORIM MARTINS.pdf
```

---

## Funcionalidades do Menu

Ao iniciar a aplicação, após a execução automática de demonstração, o seguinte menu é exibido no console:

```text
=========================
1 - Incluir Pessoa
2 - Alterar Pessoa
3 - Excluir Pessoa
4 - Exibir pelo ID
5 - Exibir Todos
6 - Salvar Dados
7 - Recuperar Dados
0 - Finalizar Programa
========================
Escolhar uma opção:
```

- **Opções 1 a 5:** solicitam o tipo de pessoa (`F` para Física ou `J` para Jurídica) e executam a operação correspondente no repositório em memória.
- **Opção 6 (Salvar Dados):** solicita um prefixo e gera os arquivos `<prefixo>.fisica.bin` e `<prefixo>.juridica.bin`.
- **Opção 7 (Recuperar Dados):** solicita o prefixo e restaura os dados a partir de `<prefixo>.fisica.bin` e `<prefixo>.juridica.bin`.

---

## Como Executar

### Pré-requisitos

- **Java Development Kit (JDK) 11** ou superior (`javac.source=11` / `javac.target=11`).
- *(Opcional)* **Apache NetBeans** ou **Apache Ant** para usar o projeto configurado em `build.xml`.

### Via NetBeans

1. Clone o repositório:
   ```bash
   git clone https://github.com/ViktorAmorim/DGT2811-Programacao-Back-end-Com-Java.git
   ```
2. No NetBeans, acesse **File → Open Project...** e selecione a pasta do projeto.
3. Execute o projeto (**F6** ou botão **Run Project**).

### Via Terminal (`javac` / `java`)

Na raiz do repositório, compile os fontes e execute a classe principal:

```bash
mkdir -p build/classes
javac -encoding UTF-8 -d build/classes src/model/*.java src/cadastropoo/CadastroPOO.java
java -cp build/classes cadastropoo.CadastroPOO
```

> No **PowerShell** (Windows), crie o diretório com `New-Item -ItemType Directory -Force build/classes | Out-Null` antes de rodar o `javac`.

---

## Relatório Técnico

A documentação detalhada da prática, capturas de execução e respostas às questões teóricas propostas na disciplina estão disponíveis no arquivo:

- [Relatorio_missao_pratica_program_backend_java - JOÃO VICTOR DE AMORIM MARTINS.pdf](Relatorio_missao_pratica_program_backend_java%20-%20JO%C3%83O%20VICTOR%20DE%20AMORIM%20MARTINS.pdf)

---

## Autor

**João Victor de Amorim Martins**  
GitHub: [@ViktorAmorim](https://github.com/ViktorAmorim)
