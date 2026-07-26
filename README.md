# LAB04 OSA — registros binários com índice em árvore

Laboratório acadêmico de Organização de Sistemas de Arquivos. O programa grava livros em um arquivo binário, guarda pares `id → offset` em uma árvore binária de busca (BST) em memória e usa o índice para recuperar registros sem varrer o arquivo inteiro.

## Estado

Implementação educacional funcional para entradas válidas. O código demonstra bem a relação entre serialização, endereço físico e índice, mas o formato em disco e a validação de entrada ainda não são adequados para produção.

## Conceitos demonstrados

- TAD `Book` para representar o registro lógico;
- serialização com descritor de tamanho;
- acesso direto por `seekg`/`seekp`;
- índice secundário em BST;
- alocação dinâmica de nós com destruição recursiva;
- separação entre registro, índice e gerenciador de arquivo.

## Fluxo

```text
Book → serialização → arquivo de dados
  └── id + offset → BST em memória → busca → seek → desserialização
```

## Complexidade

| Operação | Caso médio | Pior caso |
| --- | ---: | ---: |
| inserir/buscar no índice | `O(log n)` | `O(n)` |
| recuperar registro após localizar offset | `O(1)` + leitura do registro | igual |
| memória do índice | `O(n)` | `O(n)` |

A BST não é balanceada. IDs já ordenados podem transformá-la em uma lista, degradando inserção e busca e aprofundando a recursão.

## Memória, persistência e limitações

- `BSTree` é dona dos nós alocados com `new` e seu destrutor chama `deleteTree`; no ciclo de vida normal, a árvore libera os nós.
- A árvore usa ponteiros crus e não define política de cópia. Copiar a estrutura por valor pode causar dupla liberação; o TAD deveria proibir cópia ou implementar a Regra dos Cinco.
- O tamanho lido do arquivo é usado para redimensionar uma `string` sem limite máximo nem verificação robusta de arquivo truncado. Um arquivo corrompido pode provocar alocação excessiva.
- `IndexEntry` é persistido como bytes nativos. Tamanho de `long`, padding e endianness variam entre plataformas, portanto o arquivo não é portável.
- A BST existe apenas em memória. Ao reiniciar, o índice precisa ser reconstruído ou persistido em um formato versionado.
- `main.cpp` contém um caminho absoluto do computador original para o CSV. A compilação funciona, mas a execução em outra máquina exige substituir esse caminho por argumento de linha de comando.

## Compilar e executar

Requer `g++` com C++11:

```bash
make
./projeto_lab04
make clean
```

Para procurar acessos inválidos durante o estudo:

```bash
make clean
make CFLAGS="-Wall -Wextra -g -std=c++11 -fsanitize=address,undefined"
./projeto_lab04
```

## Próximos passos

1. validar comprimentos e estado do stream antes de alocar;
2. definir um formato binário explícito, versionado e com endianness conhecida;
3. substituir a BST por AVL/B-Tree quando a altura previsível for requisito;
4. adicionar testes de arquivo vazio, truncado, duplicidade de ID e ordem crescente;
5. explicitar a propriedade dos nós com `std::unique_ptr` ou bloquear cópia.

## Contexto no portfólio

Este módulo faz parte do hub [OSA-projects](https://github.com/jotavsevla/OSA-projects). Ele conecta a serialização de registros aos laboratórios de packing, Árvore B e índice invertido.
