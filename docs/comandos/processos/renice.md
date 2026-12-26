# Comando `renice` — Alterando a prioridade de processos

**Nível:** Iniciante

## 1. O que é o comando renice?

O comando `renice` permite alterar a prioridade de execução de um processo que já está em execução no Linux.

Ele é utilizado para controlar quanto o escalonador de CPU favorece um processo em relação aos demais processos do sistema.

Em um servidor Linux, essa funcionalidade pode ajudar a evitar que tarefas menos importantes disputem excessivamente os recursos de processamento.

## 2. Para que serve?

O comando `renice` pode ser utilizado para:

- Reduzir a prioridade de um processo.
- Aumentar a prioridade de um processo, quando permitido.
- Controlar a concorrência pelo uso da CPU.
- Ajustar processos que consomem muitos recursos.
- Melhorar a distribuição de processamento entre tarefas.

## 3. Entendendo o valor NICE

O Linux utiliza um valor chamado NICE para representar a prioridade relativa de processos comuns.

Os valores vão de -20 até 19.

| Valor NICE | Prioridade relativa |
|---|---|
| -20 | Mais alta |
| -10 | Alta |
| 0 | Padrão |
| 10 | Baixa |
| 19 | Mais baixa |

**Importante:** quanto menor o valor NICE, maior a prioridade relativa de CPU.

## 4. Sintaxe básica

```bash
renice -n VALOR -p PID
```

Onde:

- `-n`: informa o novo valor NICE.
- `VALOR`: prioridade desejada.
- `-p`: indica que será utilizado um PID.
- `PID`: identificador do processo.

## 5. Exemplos práticos

### 5.1 Identificar o processo

Primeiro, consulte os processos:

```bash
ps aux
```

Localize o processo que deseja administrar e anote seu PID.

### 5.2 Consultar a prioridade atual

```bash
ps -o pid,ni,comm -p 1234
```

Substitua `1234` pelo PID real.

A coluna `NI` apresenta o valor NICE.

### 5.3 Reduzir a prioridade de um processo

```bash
renice -n 10 -p 1234
```

O processo passará a utilizar NICE 10.

Isso reduz sua prioridade relativa de CPU.

### 5.4 Aumentar a prioridade de um processo

```bash
sudo renice -n -5 -p 1234
```

O processo passará a utilizar NICE -5.

Essa operação exige privilégios administrativos ou permissões específicas do sistema.

### 5.5 Consultar novamente a prioridade

```bash
ps -o pid,ni,comm -p 1234
```

Verifique se o valor NICE foi alterado.

## 6. Exemplo prático em laboratório

Vamos criar um processo de teste sem afetar serviços importantes.

Primeiro, execute:

```bash
sleep 300 &
```

Esse comando inicia um processo temporário que ficará aguardando durante 300 segundos.

Identifique seu PID:

```bash
echo $!
```

Guarde o número apresentado.

Consulte sua prioridade:

```bash
ps -o pid,ni,comm -p PID
```

Substitua PID pelo número identificado.

Agora altere a prioridade:

```bash
renice -n 10 -p PID
```

Consulte novamente:

```bash
ps -o pid,ni,comm -p PID
```

Você deverá encontrar o valor NICE igual a 10.

Ao terminar o exercício, encerre o processo de teste:

```bash
kill PID
```

## 7. Permissões e cuidados importantes

- Usuários comuns podem aumentar o valor NICE dos próprios processos.
- Para diminuir o valor NICE e aumentar a prioridade, normalmente são necessários privilégios administrativos.
- Não altere a prioridade de processos críticos sem entender seu funcionamento.
- Um NICE menor não garante mais CPU: o resultado depende da concorrência e da disponibilidade de processamento.
- O comando `renice` não substitui ferramentas de monitoramento.

## 8. Exercícios práticos

1. Consulte os processos em execução.
2. Identifique o PID de um processo.
3. Consulte seu valor NICE.
4. Altere o valor NICE para 10 em um processo de teste.
5. Verifique se a alteração foi aplicada.
6. Explique a diferença entre NICE -10 e NICE 10.

## 9. Resumo

O comando `renice` é utilizado para modificar a prioridade relativa de CPU de processos que já estão em execução.

É uma ferramenta importante para administradores Linux que precisam gerenciar a utilização dos recursos do servidor.

**Próximo tutorial:** comando `top` — monitoramento de processos em tempo real.

---

**Aprenda. Pratique. Evolua.**