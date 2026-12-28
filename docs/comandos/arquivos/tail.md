# Comando `tail` — Monitoramento de arquivos e logs no Linux

## 1. O que é o comando tail?

O comando `tail` permite visualizar as últimas linhas de um arquivo de texto diretamente pelo terminal Linux.

É muito utilizado por administradores de sistemas para acompanhar registros de eventos (*logs*), identificar erros e monitorar serviços em execução.

Uma das funcionalidades mais importantes é o acompanhamento em tempo real de arquivos que recebem novas informações.

## 2. Para que serve o tail?

O comando `tail` permite:

- Visualizar as últimas linhas de um arquivo.
- Acompanhar atualizações em arquivos de log.
- Identificar mensagens de erro.
- Monitorar atividades de serviços.
- Consultar registros recentes do sistema.
- Analisar arquivos grandes sem exibir todo o conteúdo.

## 3. Sintaxe básica

```bash
tail [opções] arquivo
```

Exemplo:

```bash
tail /var/log/syslog
```

Exibe as últimas dez linhas do arquivo, caso ele exista e você tenha permissão de leitura.

## 4. Principais parâmetros

| Parâmetro | Descrição |
|---|---|
| `-n` | Define a quantidade de linhas exibidas. |
| `-c` | Define a quantidade de bytes exibidos. |
| `-f` | Acompanha novas informações adicionadas ao arquivo. |
| `-F` | Acompanha o arquivo mesmo após rotação ou recriação, tentando reabri-lo. |
| `-q` | Não exibe cabeçalhos com nomes dos arquivos. |
| `-v` | Exibe cabeçalhos com nomes dos arquivos. |
| `--pid` | Encerra o acompanhamento quando o processo informado termina. |

## 5. Exemplos práticos

### 5.1 Visualizar as últimas linhas

```bash
tail arquivo.txt
```

Por padrão, apresenta as últimas dez linhas.

### 5.2 Exibir uma quantidade específica de linhas

```bash
tail -n 20 arquivo.txt
```

Exibe somente as últimas vinte linhas.

Outro exemplo:

```bash
tail -n 50 /var/log/syslog
```

Exibe as cinquenta linhas mais recentes do log do sistema.

### 5.3 Acompanhar um arquivo em tempo real

```bash
tail -f arquivo.log
```

O comando permanece em execução e mostra novas linhas conforme elas são adicionadas ao arquivo.

Para interromper o acompanhamento, pressione:

```text
Ctrl + C
```

### 5.4 Monitorar logs do sistema

```bash
sudo tail -f /var/log/syslog
```

Permite acompanhar novos registros do sistema em tempo real.

A disponibilidade desse arquivo depende da configuração da distribuição. Em sistemas que utilizam principalmente o journal do systemd, também é possível consultar:

```bash
journalctl -f
```

### 5.5 Acompanhar arquivos após rotação de logs

```bash
tail -F /var/log/syslog
```

A opção `-F` tenta acompanhar o arquivo mesmo quando ele é renomeado, removido ou recriado durante a rotação de logs.

É especialmente útil em servidores que utilizam ferramentas de gerenciamento de logs.

### 5.6 Exibir as últimas informações de vários arquivos

```bash
tail -n 5 arquivo1.log arquivo2.log
```

Mostra as últimas cinco linhas de cada arquivo, identificando os respectivos nomes.

### 5.7 Exibir uma quantidade específica de bytes

```bash
tail -c 100 arquivo.txt
```

Exibe os últimos cem bytes do arquivo.

## 6. Utilizando tail com outros comandos

O comando `tail` pode ser combinado com outras ferramentas para facilitar a análise de informações.

### Exemplo 1 — Filtrar mensagens de erro

```bash
tail -f /var/log/syslog | grep -i error
```

Acompanha o arquivo e apresenta somente as linhas que contêm a palavra `error`, sem diferenciar maiúsculas e minúsculas.

### Exemplo 2 — Monitorar eventos de autenticação

```bash
sudo tail -f /var/log/auth.log
```

Permite acompanhar novos registros de autenticação em sistemas que utilizam esse arquivo.

### Exemplo 3 — Consultar as últimas linhas de um serviço

```bash
journalctl -u ssh -n 20
```

Exibe as últimas vinte mensagens registradas pelo serviço SSH no journal do systemd.

## 7. Diferença entre tail e less

Embora os dois comandos permitam visualizar arquivos, possuem finalidades diferentes.

| Característica | tail | less |
|---|---|---|
| Visualizar últimas linhas | Sim | Sim, com navegação até o final |
| Navegar para trás | Não diretamente | Sim |
| Pesquisar palavras | Combinando com grep | Sim |
| Acompanhar atualizações | `-f` ou `-F` | `+F` |
| Navegar por arquivos grandes | Limitado | Sim |

**Resumo:** utilize `less` para navegar e pesquisar arquivos. Utilize `tail` para acompanhar informações recentes e monitorar logs.

## 8. Laboratório prático

### Objetivo

Aprender a consultar arquivos e acompanhar atualizações em tempo real.

### Etapa 1 — Criar um arquivo de teste

```bash
nano laboratorio.log
```

Insira algumas linhas:

```text
Servidor iniciado
Servico SSH iniciado
Usuario autenticado
Erro de conexao
Servico de rede iniciado
Falha de autenticacao
Sistema operacional Linux
```

Salve o arquivo e saia do editor.

### Etapa 2 — Consultar as últimas linhas

```bash
tail laboratorio.log
```

Observe o resultado.

### Etapa 3 — Exibir somente três linhas

```bash
tail -n 3 laboratorio.log
```

Observe que somente as três últimas linhas serão apresentadas.

### Etapa 4 — Acompanhar alterações

Execute:

```bash
tail -f laboratorio.log
```

Mantenha o comando em execução.

Abra outro terminal e execute:

```bash
echo "Novo evento registrado" >> laboratorio.log
```

Observe que a nova mensagem aparecerá automaticamente no primeiro terminal.

Pressione `Ctrl + C` para encerrar o acompanhamento.

### Etapa 5 — Filtrar mensagens de erro

```bash
tail -n 20 laboratorio.log | grep -i erro
```

O comando apresenta as linhas que correspondem ao termo pesquisado.

## 9. Exercícios

1. Qual é a finalidade do comando `tail`?
2. Quantas linhas são exibidas por padrão?
3. Qual parâmetro permite acompanhar um arquivo em tempo real?
4. Qual é a diferença entre `-f` e `-F`?
5. Como exibir somente as últimas cinquenta linhas?
6. Como interromper o acompanhamento de um arquivo?
7. Como filtrar mensagens de erro utilizando `grep`?
8. Qual é a diferença entre `tail` e `less`?

## 10. Resumo

| Comando | Finalidade |
|---|---|
| `tail arquivo.txt` | Exibe as últimas dez linhas. |
| `tail -n 20 arquivo.txt` | Exibe as últimas vinte linhas. |
| `tail -f arquivo.log` | Acompanha novas linhas. |
| `tail -F arquivo.log` | Acompanha o arquivo após rotação ou recriação. |
| `tail -c 100 arquivo.txt` | Exibe os últimos cem bytes. |
| `tail -f arquivo.log \| grep -i error` | Filtra mensagens de erro. |
| `tail -n 20 arquivo.log` | Exibe as últimas vinte linhas. |

---

**Conclusão**

O comando `tail` é uma ferramenta essencial para monitoramento e diagnóstico de servidores Linux.

Sua capacidade de acompanhar arquivos em tempo real permite identificar eventos, falhas e mensagens de erro com rapidez, tornando-o especialmente útil para profissionais de infraestrutura, suporte técnico e administração de sistemas.