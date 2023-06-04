# Sistema de pontuação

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