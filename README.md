# Questões de POO II · Generics

Resolução de quatro questões práticas em Java sobre classes genéricas (*generics*), tipos limitados (`<T extends ...>`) e coleções.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Questões da disciplina **Programação Orientada a Objetos II** (Ciência da Computação, IFC Campus Rio do Sul). Cada questão é um projeto separado do IntelliJ IDEA.

## Questões

| Pasta | Classes | O que faz | Classe principal |
|---|---|---|---|
| `PrimeiraQuestao/` | `Caixa<T>`, `Produto` | Caixa genérica que guarda um `String`, um `Integer` e um `Produto` | `Main` |
| `SegundaQuestao/` | `Produto<T>` | Produto com identificador genérico (`Integer` ou `String`), valor e datas de fabricação e vencimento | `Main` |
| `TerceiraQuesta/` | `ProdutoX`, `Eletronico`, `Pedido<T extends ProdutoX>` | Pedido que aceita só `ProdutoX` e subtipos (tipo limitado) e lista os itens | `Principal` |
| `QuartaQuestao/` | `Par<T>`, `DicionarioGenerico<T>` | Dicionário chave → valor que recusa chaves repetidas (ignora maiúsculas) e busca por chave | `Main` |

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

```bash
cd QuartaQuestao
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

Na `TerceiraQuesta` a classe principal é `Principal`:

```bash
cd TerceiraQuesta
javac -encoding UTF-8 -d out src/*.java
java -cp out Principal
```

## Estrutura

```
PrimeiraQuestao/src/  Caixa.java, Produto.java, Main.java
SegundaQuestao/src/   Produto.java, Main.java
TerceiraQuesta/src/   ProdutoX.java, Pedido.java, Principal.java (inclui Eletronico)
QuartaQuestao/src/    Par.java, DicionarioGenerico.java, Main.java
```

## Status e próximos passos

Concluído. Ideias:

- Testes JUnit para `DicionarioGenerico` (inserção duplicada, busca inexistente)
- Fazer `buscar` devolver `Optional<T>` em vez de `String`
- Trocar `java.util.Date` por `java.time.LocalDate` na `SegundaQuestao`

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
