# VOCAB

Trabalho prático de Estruturas de Dados II.

## Descrição
Implementação de estruturas de dados avançadas para gerenciamento de vocabulário Inglês-Português e alocação de memória.

## Funcionalidades

### 1. Sistema de Vocabulário (Árvore 2-3)
- Conversão de vocabulários Inglês-Português para Português-Inglês
- Lista as palavras de uma unidade, com os equivalentes em inglês
- Busca as palavras em inglês equivalentes a uma palavra em português
- Remove uma palavra em inglês ou em português de uma unidade
- Mede o tempo médio de 30 buscas (`src/timers/`)

### 2. Sistema de Vocabulário (Árvore Rubro-Negra)
- Mesmas funcionalidades da implementação com Árvore 2-3
- Mesma medição de tempo, para comparar com a 2-3

### 3. Gerenciador de Memória (Árvore 2-3)
Fica em `src/trees/block/`, em três programas separados:
- `a.c`: cadastro de blocos livres e ocupados
- `b.c`: alocação de blocos
- `c.c`: liberação de blocos

Limitação conhecida: a união de blocos adjacentes ainda falha em alguns casos, como ao alocar um bloco livre inteiro ao lado de um ocupado.

## Estrutura do Projeto
- `src/`: código fonte (`trees/`, `parser/`, `timers/`, `utils/`)
- `src/parser/vocabulary.txt`: vocabulário lido pelo programa
- `tests/`: programas de teste
- `docs/`: documentação

## Execução
Requer GCC e bash. Os scripts compilam em `bin/` e já executam:

```bash
./src/run_main_23.sh   # árvore 2-3
./src/run_main_rb.sh   # árvore rubro-negra
```

Os outros programas são compilados à mão, a partir de `src/`:

```bash
cd src
mkdir -p ../bin

# gerenciador de memória (a.c, b.c ou c.c)
gcc -o ../bin/block trees/block/b.c trees/block/block.c

# tempo de busca na 2-3
gcc -o ../bin/timer_23 timers/timer_23.c trees/tree_23/tree_23.c trees/binary_tree/binary.c utils/aux.c

# um dos testes
gcc -o ../bin/teste ../tests/insert_remove_test.c trees/tree_23/tree_23.c trees/binary_tree/binary.c parser/parser.c utils/aux.c
```

Execute sempre a partir de `src/` (por exemplo, `../bin/teste`), porque o caminho do vocabulário é relativo a essa pasta.

## Autores
Alef Cauan e Gabriel Alves

## Licença
[MIT](../LICENSE)
