# Sistema de pontuação

## Resultados de pesquisa

Temos um método chamado `FindWebSites` que realiza uma busca de sites com base em um ID, uma consulta (query), a página atual e o número de itens por página. Aqui está uma descrição simplificada do funcionamento desse método:

1. Criação do objeto `SearchResult`: É criada uma instância do objeto `SearchResult` passando o ID fornecido como parâmetro.

2. Normalização da consulta: A consulta é normalizada removendo caracteres especiais e convertendo para letras minúsculas.

3. Divisão e filtragem dos termos: A consulta é dividida em termos, removendo espaços extras e duplicados. Os termos são filtrados com base em seu tamanho, sendo mantidos aqueles com comprimento maior que 3 caracteres se a consulta tiver mais de 2 caracteres, ou maior que 1 caracter caso contrário.

4. Busca paralela de eventos: Para cada termo na lista de termos, é realizada uma busca paralela nos eventos (`collectionEvents`). A busca é feita com base em várias condições, incluindo a verificação se o termo está contido nas propriedades do evento, como `Terms`, `Title`, `Url`, `Description`, `Name` e `Body`.

5. Cálculo dos pontos (Pts): Para cada evento encontrado, são calculados os pontos (`Pts`) com base em uma fórmula que considera a presença do termo nas várias propriedades do evento. Quanto mais relevante o termo em uma propriedade, maior será a pontuação atribuída.

6. Preparação da descrição: Se a descrição do evento estiver vazia, é utilizado o conteúdo do corpo (`Body`) para gerar uma descrição limitada ao redor do termo encontrado.

7. Adição dos resultados de pesquisa: Os resultados de pesquisa são adicionados ao objeto `result`, incluindo informações como nome, link, favicon, título, descrição, tipo, imagem, localidade e pontuação (`Pts`) do evento.

8. Ordenação e remoção de duplicatas: A lista de resultados de pesquisa é ordenada por pontuação (`Pts`) em ordem decrescente e, em seguida, são removidos os resultados duplicados com base no título do site.

9. Retorno dos resultados: O objeto `result` com os resultados de pesquisa é retornado.

Além disso, o código apresenta um método auxiliar chamado `NormalizeString` que normaliza uma string removendo caracteres especiais e convertendo para letras minúsculas.

Em resumo, o método `FindWebSites` realiza uma busca paralela em uma lista de eventos com base em uma consulta e retorna os resultados de pesquisa ordenados por relevância.

## Equação

```
f(x, term) = 
  { 0,                           se IsNullOrEmpty(x.Name) }
  { term.Length * 20,            se NormalizeString(x.Name).Contains(term) }
  { term.Length * -0.1,          caso contrário }
```

## Pré-Pontuação

Ocorre em tempo de persistência.

A pré-pontuação apresentada é calculada com base em várias condições relacionadas às propriedades `description`, `favicon`, `image`, `locale`, `type` e `name`. Cada condição verifica se a propriedade correspondente não é nula nem vazia e atribui um valor específico à pré-pontuação.

Aqui está uma descrição detalhada das condições e valores atribuídos:

- Se a propriedade `description` não for nula nem vazia, a pré-pontuação é aumentada em 20. Caso contrário, a pré-pontuação é reduzida em 30.
- Se a propriedade `favicon` não for nula nem vazia, a pré-pontuação é aumentada em 6. Caso contrário, a pré-pontuação é reduzida em 1.
- Se a propriedade `image` não for nula nem vazia, a pré-pontuação é aumentada em 7. Caso contrário, a pré-pontuação é reduzida em 4.
- Se a propriedade `locale` não for nula nem vazia, a pré-pontuação é aumentada em 1.
- Se a propriedade `type` não for nula nem vazia, a pré-pontuação é aumentada em 1.
- Se a propriedade `name` não for nula nem vazia, a pré-pontuação é aumentada em 15. Caso contrário, a pré-pontuação é reduzida em 5.

A pré-pontuação total, representada por `Pts`, é a soma dos valores atribuídos em cada uma das condições mencionadas acima.

Essa pré-pontuação pode ser usada como uma medida inicial para avaliar a importância ou relevância de um objeto com base nas propriedades fornecidas. No entanto, é importante notar que essa é apenas uma pré-pontuação e pode ser refinada ou ajustada com outros fatores relevantes, dependendo do contexto e dos critérios específicos de avaliação.

## Pós-Pontuação

Ocorre tem tempo de pesquisa.

Vamos considerar as seguintes variáveis:

- `x`: objeto com as propriedades `Name`, `Description`, `Url`, `Title` e `Body`.
- `term`: termo de pesquisa.
- `query`: termo de busca secundário.

A pontuação, denotada por `x.Pts`, é calculada como a soma dos pesos atribuídos a cada propriedade do objeto `x`. Cada peso é calculado com base nas seguintes regras:

1. Se a propriedade `Name` estiver vazia ou nula, o peso correspondente é zero. Caso contrário:
   - Se a normalização de `x.Name` contiver o termo de pesquisa, o peso é calculado como `1 * length(term) * 20`. Caso contrário, o peso é calculado como `length(term) * -0.1`.
   - Se a normalização de `x.Name` contiver o termo de busca secundário, o peso é calculado como `1 * length(term) * 30`. Caso contrário, o peso é calculado como `length(term) * -0.3`.

2. Se a propriedade `Description` estiver vazia ou nula, o peso correspondente é zero. Caso contrário:
   - Se a normalização de `x.Description` contiver o termo de pesquisa, o peso é calculado como `1 * length(term) * 40`. Caso contrário, o peso é calculado como `length(term) * -8`.
   - Se a normalização de `x.Description` contiver o termo de busca secundário, o peso é calculado como `1 * length(term) * 50`. Caso contrário, o peso é calculado como `length(term) * -10`.

3. Se a propriedade `Url` estiver vazia ou nula, o peso correspondente é zero. Caso contrário:
   - Se a normalização de `x.Url` contiver o termo de pesquisa, o peso é calculado como `1 * length(term) * 25`. Caso contrário, o peso é calculado como `length(term) * -5`.
   - Se a normalização de `x.Url` contiver o termo de busca secundário, o peso é calculado como `1 * length(term) * 30`. Caso contrário, o peso é calculado como `length(term) * -2.5`.

4. Se a propriedade `Title` estiver vazia ou nula, o peso correspondente é zero. Caso contrário:
   - Se a normalização de `x.Title` contiver o termo de pesquisa, o peso é calculado como `1 * length(term) * 60`. Caso contrário, o peso é calculado como `length(term) * -10`.
   - Se a normalização de `x.Title` contiver o termo de busca secundário, o peso é calculado como `1 * length(term) * 70`. Caso contrário, o peso é calculado como `length(term) * -5`.

5. Se a propriedade `Body` estiver vazia ou nula, o peso correspondente é zero. Caso contrário:
   - Se a normalização de `x.Body` contiver o termo de pesquisa, o peso é calculado como `1 * length(term) * 10`. Caso contrário, o peso é calculado como `length(term) * -30`.
   - Se a normalização de `x.Body` contiver o termo de busca secundário, o peso é calculado como `1 * length(term) * 50`. Caso contrário, o peso é calculado como `length(term) * -1`.

A pontuação total, `x.Pts`, é a soma dos pesos de todas as propriedades.

Esta é a representação formal da solução, descrevendo as regras matemáticas para calcular os pesos com base nos valores das propriedades do objeto `x`.