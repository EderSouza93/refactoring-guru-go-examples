# Abstract Factory - Exemplo em Go

Objeto de estudo baseado no site [Refactoring Guru - Abstract Factory em Go](https://refactoring.guru/pt-br/design-patterns/abstract-factory/go/example).

## O que é o Abstract Factory?

O Abstract Factory é um **padrão de projeto criacional** que permite criar famílias inteiras de produtos relacionados sem especificar suas classes concretas. Ele define uma interface para criação de objetos, delegando a responsabilidade para fábricas concretas.

## Problema que resolve

Quando você precisa criar conjuntos de produtos relacionados que devem ser compatíveis entre si. No exemplo, ao comprar um kit esportivo (sapato + camisa) da mesma marca, os itens precisam ser consistentes — você não quer misturar um sapato Nike com uma camisa Adidas acidentalmente.

## Estrutura do exemplo

```
├── main.go              # Cliente que usa as fábricas
├── ISportsFactory.go    # Interface da fábrica abstrata + função GetSportsFactory
├── adidas.go            # Fábrica concreta: Adidas
├── nike.go              # Fábrica concreta: Nike
├── iShoe.go             # Interface do produto abstrato: IShoe
├── IShirt.go            # Interface do produto abstrato: IShirt
├── adidasShoe.go        # Produto concreto: AdidasShoe
├── adidasShirt.go       # Produto concreto: AdidasShirt
├── nikeShoe.go          # Produto concreto: NikeShoe
└── nikeShirt.go         # Produto concreto: NikeShirt
```

### Diagrama conceitual

```
ISportsFactory (interface)
├── makeShoe() IShoe
└── makeShirt() IShirt

Adidas (implements ISportsFactory)       Nike (implements ISportsFactory)
├── makeShoe() → AdidasShoe              ├── makeShoe() → NikeShoe
└── makeShirt() → AdidasShirt            └── makeShirt() → NikeShirt

IShoe (interface)                        IShirt (interface)
├── setLogo / getLogo                    ├── setLogo / getLogo
└── setSize / getSize                    └── setSize / getSize
```

## Como funciona

1. O cliente chama `GetSportsFactory("adidas")` ou `GetSportsFactory("nike")`
2. A função retorna a fábrica concreta correspondente (`&Adidas{}` ou `&Nike{}`)
3. Cada fábrica cria produtos da sua marca: sapato e camisa com o logo e tamanho corretos
4. O cliente trabalha apenas com as interfaces (`ISportsFactory`, `IShoe`, `IShirt`), sem conhecer as classes concretas

## Como rodar

```bash
go mod init abstract-factory
go run .
```

### Saída esperada

```
Logo: nike
Size: 14
Logo: nike
Size: 14
Logo: adidas
Size: 14
Logo: adidas
Size: 14
```
