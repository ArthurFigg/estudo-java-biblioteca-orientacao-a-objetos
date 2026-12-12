# Estudo de Java: sistema de biblioteca no terminal

Projeto de estudo em **Java** com menu no terminal que simula uma biblioteca: cadastro de livros, autores e clientes, empréstimo e devolução. Os dados ficam só na memória.

## Funcionalidades

O menu oferece:

1. Adicionar livro (com dados do autor)
2. Listar livros
3. Emprestar livro (informando o ID do livro e o ID do cliente)
4. Devolver livro (informando o ID do empréstimo)
5. Adicionar cliente
6. Sair
7. Listar clientes
8. Listar autores

Regras que o código aplica:

- Não aceita livro com o mesmo ID ou com o mesmo título (sem diferenciar maiúsculas) de um já cadastrado.
- Se o autor já existe pelo nome (sem diferenciar maiúsculas), o livro usa o autor existente.
- Só empresta livro disponível e para cliente cadastrado.
- O ID do empréstimo é gerado em sequência (1, 2, 3...), e a devolução registra a data e libera o livro.

## Estrutura

```text
app/src/
├── App.java          # menu e leitura dos dados
├── Biblioteca.java   # regras: livros, clientes, autores e empréstimos
├── Livro.java        # título, autor, disponibilidade, datas de cadastro e atualização
├── Autor.java        # nome, nacionalidade, data de nascimento
├── Cliente.java      # id, nome, e-mail, telefone
└── Emprestimo.java   # livro, cliente, datas de empréstimo e devolução
```

## Como executar

Com o JDK instalado, a partir da raiz do repositório:

```bash
cd app/src
javac *.java
java App
```

Os comandos foram inferidos da estrutura (as classes não usam pacote) e não foram executados. A data de nascimento do autor é digitada no formato `AAAA-MM-DD`.

## Conceitos praticados

Orientação a objetos com classes separadas por responsabilidade, encapsulamento, composição (um `Livro` tem um `Autor`, um `Emprestimo` tem um `Livro` e um `Cliente`), listas (`ArrayList`), `LocalDate`, `switch` e `Scanner`.

## Limitações

- Sem persistência: ao fechar o programa, tudo se perde.
- A entrada não é validada: texto onde se espera número ou uma data fora do formato `AAAA-MM-DD` encerra o programa com exceção.
- A verificação de cliente repetido usa `contains` sem `equals` na classe `Cliente`, então dois clientes com o mesmo ID podem ser cadastrados; a busca por ID usa o primeiro.
- O menu mostra a opção 7 depois da 6 e a 8 por último, fora de ordem; o método `ListarAutores` começa com maiúscula, fora da convenção.
- Há arquivos `.class` versionados e um `README` padrão do VS Code em `app/README.md`.
- O código foi lido, mas não compilado nem executado.
