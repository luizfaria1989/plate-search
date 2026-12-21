# Busca de placas veiculares

Busca de veículos por placa combinando **Tabela Hash** com redimensionamento automático e **Árvore Binária de Busca** em cada bucket.

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
[![Apresentação](https://img.shields.io/badge/Apresenta%C3%A7%C3%A3o-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/zzuJoWIiFSc)

## Destaques

- **O(1) no caso médio:** a tabela mantém o fator de carga abaixo de 0,75, então cada bucket guarda, em média, menos de um veículo.
- **Redimensionamento automático** para o primeiro primo a partir do dobro da capacidade, com inserção em O(1) amortizado.
- **Duas estruturas combinadas:** a tabela hash encontra o bucket, e a árvore binária de busca mantém as placas em ordem dentro dele.

## Sobre

O projeto implementa um sistema eficiente de busca de veículos por placa, combinando duas estruturas de dados: **Tabela Hash** e **Árvore Binária de Busca**.

A Tabela Hash distribui os veículos em buckets usando uma função hash baseada na placa do veículo. Dentro de cada bucket, uma Árvore Binária de Busca organiza os veículos em ordem alfabética de placa, permitindo buscas eficientes.

O sistema é composto por 4 classes principais:

- **Veiculo:** armazena os dados do veículo (placa, cor e ano)
- **NoArvore:** nó da árvore binária, com ponteiros para os filhos esquerdo e direito
- **ArvoreBinaria:** organiza os veículos dentro de cada bucket, ordenados pela placa
- **TabelaHash:** classe principal que gerencia os buckets e delega as operações para as árvores

A tabela hash também implementa **redimensionamento automático**: quando o fator de carga (veículos por bucket) ultrapassa 75%, a capacidade passa para o primeiro número primo a partir do dobro da atual, e todos os veículos são redistribuídos pelos novos buckets.

Como o fator de carga fica sempre abaixo de 0,75, cada bucket guarda, em média, menos de um veículo. Por isso, inserir, buscar e deletar levam **O(1) no caso médio**: a função hash calcula o bucket em tempo constante, porque a placa tem sempre 7 caracteres, e a árvore do bucket tem poucos nós. No **pior caso**, quando muitas placas caem no mesmo bucket, a árvore binária desse bucket, que não é balanceada, pode degenerar numa lista, e a operação passa a custar **O(n)**. A [análise completa](#complexidade) está mais abaixo.

## Screenshots

![Main](assets/screenshot_main.png)
![NoArvore](assets/screenshot_noArvore.png)
![TabelaHash](assets/screenshot_tabelaHash.png)

## Instalação

Linguagem: **C++ 17**<br>
Build system: **CMake**<br>

### Pré-requisitos

- CMake 3.26 ou superior
- Compilador C++ (GCC, Clang ou MSVC)

### Passos

**1. Clone o repositório:**
```bash
git clone https://github.com/luizfaria1989/plate-search.git
cd plate-search
```

**2. Crie a pasta de build e configure:**
```bash
mkdir build
cd build
cmake ..
```

**3. Compile:**
```bash
make
```

## Uso

Após compilar, execute o projeto com:

```bash
./G5_Busca_EDA2_2026_1
```

O programa irá:
1. Inserir veículos na tabela hash
2. Buscar um veículo pela placa
3. Deletar um veículo
4. Confirmar a deleção buscando novamente

Saída esperada:
```
Veículos inseridos!
Encontrado: DEF2G34 - Preto
Veículo DEF2G34 deletado com sucesso.
Veículo não encontrado (deletado com sucesso).
```

## Outros

### Documentações do projeto

* [Diagrama de Classes do projeto](docs/diagrama-de-classes.md)
* [Testes Realizados no projeto](docs/testando-a-tabela-hash.md)

### Complexidade

Sejam n o número de veículos, m o número de buckets e α = n/m o fator de carga, que o redimensionamento mantém em α ≤ 0,75.

| Operação | Caso médio | Pior caso |
|---|---|---|
| Calcular o hash | O(1) | O(1) |
| Buscar | O(1) | O(n) |
| Deletar | O(1) | O(n) |
| Inserir | O(1) amortizado | O(n) |
| Redimensionar | O(n) | O(n) |

- **Caso médio.** Supondo que a função hash espalhe as placas de maneira uniforme, cada bucket tem em média α veículos, menos de um. A árvore de um bucket com k veículos custa O(k) no pior caso, e o custo esperado de uma operação fica em O(1 + α) = O(1).
- **Pior caso.** Se muitas placas caem no mesmo bucket, a árvore desse bucket concentra quase todos os veículos. Como ela não se rebalanceia, inserir placas em ordem alfabética a transforma numa lista, e buscar, inserir ou deletar passam a percorrer até n nós.
- **Redimensionamento.** Redistribuir todos os veículos custa O(n), mas a capacidade dobra a cada vez. Até chegar a n veículos, a soma de todos os redimensionamentos é O(n), então cada inserção custa O(1) amortizado. A inserção que dispara um redimensionamento, sozinha, custa O(n).
- **Deletar** faz duas descidas na árvore do bucket, uma para confirmar que a placa existe e outra para remover o nó. Isso dobra a constante, mas não muda a ordem de complexidade.

### Possíveis melhorias

- Substituir a Árvore Binária por uma **Árvore AVL**, que se rebalanceia automaticamente e reduz o pior caso de O(n) para O(log n)
- Carregar os dados diretamente de um arquivo CSV com o `GeradorDePlacas.h` já implementado no projeto

## Contexto acadêmico

Trabalho em dupla da disciplina **Estruturas de Dados e Algoritmos 2** (FCTE/UnB, 2026.1), no conteúdo de **Algoritmos de Busca**. O desenvolvimento aconteceu no repositório [`eda2-2026/G5_Busca_EDA2-2026.1`](https://github.com/eda2-2026/G5_Busca_EDA2-2026.1), da organização da disciplina; este repositório é um fork dele.

**Autores**: Luiz Guilherme Morais da Costa Faria e Henrique F G Passos<br>
**Apresentação em vídeo**: [https://youtu.be/zzuJoWIiFSc](https://youtu.be/zzuJoWIiFSc)
