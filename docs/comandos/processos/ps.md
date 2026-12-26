# Comando `ps` — Visualização de processos no Linux

<badge> Nível: Iniciante </badge>

## 1. O que é o comando ps?

O comando `ps` (Process Status) é utilizado para visualizar informações sobre os processos em execução no sistema operacional Linux.

Um processo é um programa que está sendo executado pelo sistema.

Por exemplo:
- Um servidor web.
- Um serviço SSH.
- Um banco de dados.
- Um programa executado pelo usuário.

O comando `ps` permite identificar esses processos e consultar informações importantes sobre eles.

## 2. Para que serve?

O comando `ps` é utilizado principalmente para:

- Identificar processos em execução.
- Consultar o PID de um processo.
- Identificar o usuário responsável pelo processo.
- Consultar o consumo de CPU e memória.
- Investigar problemas em servidores Linux.
- Auxiliar na administração de serviços.

## 3. Sintaxe básica

```bash
ps [opções]
```

As opções permitem modificar a forma como as informações dos processos são apresentadas.

## 4. Principais exemplos

### 4.1 Visualizar processos do terminal atual

```bash
ps
```

Apresenta os processos associados ao terminal atual.

### 4.2 Visualizar todos os processos

```bash
ps aux
```

Apresenta uma listagem detalhada dos processos do sistema.

### 4.3 Visualizar processos em formato padrão Unix

```bash
ps -ef
```

Apresenta os processos em um formato alternativo, com informações como usuário, PID e PPID.

### 4.4 Consultar um processo específico pelo PID

```bash
ps -p 1234
```

Substitua `1234` pelo identificador real do processo.

### 4.5 Consultar informações específicas

```bash
ps -p 1234 -o pid,ppid,user,%cpu,%mem,cmd
```

Apresenta somente as colunas selecionadas.

### 4.6 Pesquisar um processo pelo nome

```bash
pgrep -a nginx
```

O comando `pgrep` é uma ferramenta complementar que permite pesquisar processos pelo nome.

## 5. Entendendo a saída do comando

Ao executar:

```bash
ps aux
```

Você encontrará colunas semelhantes às seguintes:

| Campo | Significado |
|---|---|
| USER | Usuário responsável pelo processo |
| PID | Identificador do processo |
| %CPU | Percentual de utilização da CPU |
| %MEM | Percentual de utilização da memória |
| VSZ | Memória virtual utilizada, em KB |
| RSS | Memória física residente, em KB |
| STAT | Estado atual do processo |
| START | Momento em que o processo iniciou |
| TIME | Tempo acumulado de CPU |
| COMMAND | Comando responsável pelo processo |

## 6. O que é PID?

PID significa Process ID.

É um número único utilizado pelo sistema operacional para identificar cada processo em execução.

Exemplo:

```text
USER       PID  %CPU %MEM COMMAND
root         1   0.0  0.2 /sbin/init
www-data  1234   1.5  2.1 nginx
```

Nesse exemplo:

- O processo `init` possui PID 1.
- O processo `nginx` possui PID 1234.

O PID é muito importante para administrar processos, inclusive quando precisamos enviar sinais utilizando o comando `kill`.

## 7. Estados dos processos

A coluna `STAT` apresenta informações sobre o estado do processo.

Alguns estados importantes:

| Código | Significado |
|---|---|
| R | Executando ou pronto para executar |
| S | Dormindo, aguardando algum evento |
| D | Aguardando operação de entrada ou saída não interrompível |
| T | Processo interrompido ou suspenso |
| Z | Processo zumbi |

Esses estados ajudam a identificar o comportamento dos processos no sistema.

## 8. Exemplo de utilização em um servidor

Imagine que você administra um servidor Ubuntu e deseja verificar se o serviço Nginx está em execução.

Execute:

```bash
pgrep -a nginx
```

Se houver processos correspondentes, serão apresentados seus identificadores e comandos.

Outra possibilidade é:

```bash
ps aux | grep nginx
```

Atenção: o resultado do `grep` também pode aparecer na listagem. Para uma pesquisa mais específica, prefira `pgrep`.

## 9. Cuidados importantes

- O comando `ps` é utilizado para consulta.
- Ele não encerra processos.
- O consumo apresentado é uma fotografia do momento da consulta, não um monitoramento contínuo.
- Para acompanhar processos em tempo real, utilize o comando `top`.
- Não confunda PID com PPID: PID identifica o processo; PPID identifica seu processo pai.

## 10. Exercícios práticos

Experimente executar os seguintes comandos no Ubuntu Server:

**Exercício 1:** liste os processos do terminal atual.

**Exercício 2:** liste todos os processos do sistema.

**Exercício 3:** identifique o PID de um processo.

**Exercício 4:** consulte o consumo de CPU e memória de um processo.

**Exercício 5:** pesquise se existe algum processo chamado SSH.

## 11. Resumo

O comando `ps` é uma das ferramentas fundamentais para administração Linux.

Ele permite visualizar processos, identificar seus usuários, consultar seus identificadores e analisar informações importantes para a manutenção de servidores.

**Próximo tutorial:** comando `renice` — alteração da prioridade de processos.

---

**Aprenda. Pratique. Evolua.**


## adicionado por mim
## Resultado real no Ubuntu Server

![Resultado real do comando ps](../../imagens/processos/ps-terminal.png)