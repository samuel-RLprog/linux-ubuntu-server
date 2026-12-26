# Comando `top` — Monitoramento de processos Linux

**Nível:** Iniciante

## 1. O que é o comando top?

O comando `top` é uma ferramenta de monitoramento que permite acompanhar, em tempo real, os processos em execução no Linux.

Ele apresenta informações sobre:

- Utilização da CPU.
- Consumo de memória RAM.
- Memória disponível.
- Processos em execução.
- Identificação dos processos (PID).
- Usuários responsáveis pelos processos.

É uma ferramenta muito utilizada por administradores de servidores Linux para identificar problemas de desempenho.

## 2. Para que serve?

O comando `top` permite:

- Monitorar o consumo de CPU.
- Identificar processos que utilizam muita memória.
- Acompanhar processos em execução.
- Identificar processos que estão consumindo muitos recursos.
- Investigar lentidão no servidor.
- Acompanhar o comportamento dos serviços Linux.

## 3. Sintaxe básica

```bash
top [opções]
```

Para iniciar o monitoramento, basta executar:

```bash
top
```

A tela será atualizada periodicamente enquanto o comando estiver aberto.

Para sair, pressione:

```text
q
```

## 4. Entendendo a tela do top

A interface apresenta diferentes áreas de informações.

### 4.1 Informações gerais do sistema

Na parte superior são apresentadas informações como:

| Campo | Significado |
|---|---|
| up | Tempo desde a inicialização do sistema |
| users | Quantidade de usuários conectados |
| load average | Média de carga do sistema |
| Tasks | Informações sobre os processos e tarefas |
| %Cpu(s) | Distribuição da utilização da CPU |
| MiB Mem | Informações sobre memória RAM |
| MiB Swap | Informações sobre memória swap |

### 4.2 Informações sobre a CPU

O campo `%Cpu(s)` apresenta a distribuição do tempo de processamento.

| Campo | Significado |
|---|---|
| us | Tempo utilizado por processos de usuários |
| sy | Tempo utilizado pelo kernel |
| ni | Tempo utilizado por processos com NICE ajustado |
| id | Tempo em que a CPU ficou ociosa |
| wa | Tempo aguardando operações de entrada e saída |
| hi | Interrupções de hardware |
| si | Interrupções de software |
| st | Tempo de CPU retirado pela camada de virtualização |

**Dica:** um valor elevado em `wa` pode indicar espera por operações de entrada e saída. É importante investigar o contexto antes de concluir que existe um problema de disco.

### 4.3 Informações sobre memória

O comando apresenta informações sobre:

- Memória total.
- Memória livre.
- Memória utilizada.
- Memória disponível.
- Memória swap.

Não confunda memória livre com memória disponível. O Linux utiliza memória para cache e buffers, que podem ser liberados quando necessário.

## 5. Entendendo a tabela de processos

A parte inferior apresenta uma tabela com os processos.

| Campo | Significado |
|---|---|
| PID | Identificador do processo |
| USER | Usuário responsável |
| PR | Prioridade de escalonamento apresentada pelo top |
| NI | Valor NICE |
| VIRT | Memória virtual |
| RES | Memória residente |
| SHR | Memória compartilhada |
| S | Estado do processo |
| %CPU | Utilização da CPU |
| %MEM | Utilização da memória |
| TIME+ | Tempo acumulado de CPU |
| COMMAND | Nome do comando ou processo |

## 6. Principais teclas de utilização

Enquanto o `top` estiver aberto, você pode utilizar teclas para modificar a visualização.

| Tecla | Função |
|---|---|
| q | Sair |
| P | Ordenar por utilização de CPU |
| M | Ordenar por utilização de memória |
| T | Ordenar por tempo de CPU |
| k | Enviar um sinal para um processo |
| r | Alterar o valor NICE de um processo |
| 1 | Alternar a visualização das CPUs individuais |
| h | Exibir ajuda |

**Atenção:** as teclas `k` e `r` podem modificar processos. Utilize-as somente quando compreender a operação.

## 7. Exemplos práticos

### 7.1 Iniciar o monitoramento

```bash
top
```

Abre a interface interativa.

### 7.2 Atualizar as informações a cada 2 segundos

```bash
top -d 2
```

O intervalo de atualização será de dois segundos.

### 7.3 Monitorar um processo específico

```bash
top -p 1234
```

Substitua `1234` pelo PID desejado.

### 7.4 Executar o top em modo de lote

```bash
top -b -n 1
```

Apresenta uma atualização e encerra o comando.

### 7.5 Salvar uma captura de informações em arquivo

```bash
top -b -n 1 > monitoramento.txt
```

O resultado será gravado no arquivo `monitoramento.txt`.

## 8. Laboratório prático

Vamos observar o comportamento de um processo de teste.

### Etapa 1 — Criar um processo

```bash
sleep 300 &
```

### Etapa 2 — Identificar o PID

```bash
echo $!
```

Anote o PID apresentado.

### Etapa 3 — Monitorar o processo

```bash
top -p PID
```

Substitua PID pelo identificador encontrado.

### Etapa 4 — Encerrar o monitoramento

Pressione:

```text
q
```

### Etapa 5 — Encerrar o processo de teste

```bash
kill PID
```

Substitua PID pelo identificador correto.

## 9. Cuidados importantes

- O `top` é uma ferramenta de monitoramento em tempo real.
- O consumo de CPU pode variar constantemente.
- Um processo com alto consumo de CPU nem sempre representa um problema.
- A memória utilizada deve ser analisada considerando cache e memória disponível.
- Não encerre processos desconhecidos apenas porque apresentam consumo elevado.
- Para análises históricas, utilize ferramentas específicas de monitoramento e coleta de métricas.

## 10. Exercícios práticos

1. Execute o comando `top`.
2. Identifique o tempo de atividade do servidor.
3. Observe a utilização da CPU.
4. Identifique a quantidade de memória disponível.
5. Ordene os processos por CPU utilizando a tecla P.
6. Ordene os processos por memória utilizando a tecla M.
7. Identifique um processo pelo PID.

## 11. Resumo

O comando `top` é uma ferramenta essencial para monitoramento de servidores Linux.

Ele permite acompanhar o comportamento dos processos e identificar possíveis problemas relacionados à utilização de CPU e memória.

**Próximo tutorial:** comando `kill` — gerenciamento de sinais e encerramento de processos.

---

**Aprenda. Pratique. Evolua.**