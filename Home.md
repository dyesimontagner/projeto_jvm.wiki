# Máquina Virtual Java Simplificada (JVM)

**Departamento de Ciência da Computação (CIC) — Universidade de Brasília (UnB)** **Disciplina:** Software Básico  
**Semestre:** 2025/2  
**Professor:** Marcelo Ladeira

---

##  Integrantes

| Nome | Matrícula |
| :--- | :--- |
| Rebeca de Souza Coutinho | 222001430 |
| Dyesi Fernanda Montagner de Souza | 212008544 |
| Bruno Eduardo | 211066249 |
| Aluizio Oliveira Gonçalves Filho | 202042720 |
| Jonathas Wancler Borges dos Santos | 200020960 |

---

##  Sobre o Projeto

Este projeto implementa uma **Máquina Virtual Java (JVM)** capaz de carregar e executar arquivos binários `.class`. O projeto consolida o desenvolvimento do Leitor/Exibidor (Fase 1) com o Interpretador de Bytecode (Fase 2).

### Características do Projeto
* **Linguagem:** C (C99 Standard)
* **Entrada:** Arquivos `.class` (Java Bytecode)


---

##  Visão Geral da Arquitetura

O sistema opera em pipeline:

1.  **Carregamento:** O arquivo é lido byte a byte.
2.  **Parsing:** Os bytes são mapeados para a estrutura `ClassFile`.
3.  **Alocação:** As estruturas são carregadas na *Method Area*.
4.  **Execução:** A *Engine* busca o método `main` e inicia o ciclo *fetch-decode-execute*.



---

## 1. Módulo: Class Loader (Leitor/Exibidor)

A *Class Loader* converte o arquivo `.class` em estruturas de dados utilizáveis pela JVM.

### Funcionalidades
* **Leitura de Arquivo:** Abre o `.class` em modo binário (`rb`).
* **Tratamento de Endianness:** Converte *Big-Endian* para *Little-Endian* quando necessário (`u2`, `u4`).
* **Parsing:** Popula a estrutura `ClassFile`.

### Estrutura de Dados Principal (ClassFile)
```c
typedef struct {
    u4 magic;               // 0xCAFEBABE
    u2 minor_version;
    u2 major_version;
    u2 constant_pool_count;
    cp_info *constant_pool;
    u2 access_flags;
    u2 this_class;
    u2 super_class;
    u2 interfaces_count;
    u2 *interfaces;
    u2 fields_count;
    field_info *fields;
    u2 methods_count;
    method_info *methods;
    u2 attributes_count;
    attribute_info *attributes;
} ClassFile;
```
## O Leitor na Fase 2
Para que a execução ocorra, o Leitor deve:
* Ser invocado pela `method_area` quando uma nova classe for necessária.
* Manter os dados em memória durante toda a execução.
* Permitir acesso rápido ao *Constant Pool* e ao atributo *Code*.

## 2. Áreas de Memória em Tempo de Execução
A JVM gerencia a memória do sistema operacional para simular o ambiente Java.

### Method Area
* Armazena ponteiros para estruturas `ClassFile`.
* Usada pela instrução `invokestatic` para buscar bytecodes.
* Pode simular variáveis estáticas.

### Heap

Área dinâmica onde objetos e arrays são alocados.

## Java Stack (Pilha de Frames)

Cada chamada de método empilha um novo frame.

## 3. Engine de Execução

A Engine interpreta os bytecodes contidos no atributo `Code`.

### Ciclo de Execução
O interpretador utiliza despacho por tabela (*Table Dispatch*):


1.  **Fetch:** Lê `frame->pc`.
2.  **Decode:** Usa o valor como índice de `tabela_opcodes`.
3.  **Execute:** Chama a função correspondente.

### Manipulação de Pilha
As instruções utilizam a pilha de operandos. Exemplos:
* `iadd`: Desempilha dois inteiros, soma e empilha o resultado.
* `iload_1`: Carrega a variável local de índice 1.
* `invokestatic`: Cria novo frame e transfere controle para o método chamado.