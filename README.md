# Sistema de Cadastro de Pessoas

Programa de terminal em Java para cadastrar, listar e remover pessoas. Foi feito para praticar programação orientada a objetos e coleções, sem framework e sem banco de dados: os cadastros ficam na memória enquanto o programa roda.

![Menu do sistema e o cadastro de uma pessoa](docs/img/cadastro.png)

<details>
<summary>Mais telas</summary>

![Listagem das pessoas cadastradas](docs/img/listagem.png)

![Erro ao informar um e-mail sem arroba](docs/img/validacao.png)

</details>

## Stack

Java puro, com `ArrayList` para guardar os cadastros e `Scanner` para ler o teclado.

## Funcionalidades

- Cadastrar pessoa, sem aceitar CPF repetido
- Listar as pessoas cadastradas
- Remover pessoa pelo CPF
- Validar os campos: nome, CPF e telefone não podem ficar vazios, o e-mail precisa ter `@` e a idade precisa ser maior que zero

## Estrutura

```
src/
  Model/Pessoa.java       a pessoa e as validações nos setters
  SistemaCadastro.java    a lista e as regras de cadastro, busca e remoção
  Main.java               o menu no terminal
```

## Como rodar localmente

Você precisa do JDK.

```bash
git clone https://github.com/vsalescode/sistema-cadastro-poo-java.git
cd sistema-cadastro-poo-java
javac -d out src/Main.java src/SistemaCadastro.java src/Model/Pessoa.java
java -cp out Main
```

## Limitações e próximos passos

- A opção 3 (buscar por CPF) encontra a pessoa, mas ainda não imprime os dados dela
- Salvar os cadastros em arquivo ou banco de dados
- Validar o CPF de verdade
- Interface gráfica
