# Comando `grep` — Pesquisa de textos no Linux

## 1. O que é o comando grep?

O comando `grep` (Global Regular Expression Print) permite pesquisar palavras, frases e padrões dentro de arquivos de texto no Linux.

É uma ferramenta muito utilizada por administradores de sistemas para localizar informações em arquivos de configuração, logs, relatórios e saídas de outros comandos.

Com ele, podemos encontrar rapidamente mensagens de erro, registros de autenticação, processos específicos e informações importantes.

## 2. Para que serve o grep?

O comando `grep` permite:

- Pesquisar palavras dentro de arquivos.
- Localizar mensagens de erro em logs.
- Ignorar diferenças entre letras maiúsculas e minúsculas.
- Pesquisar padrões utilizando expressões regulares.
- Pesquisar recursivamente em diretórios.
- Exibir números das linhas encontradas.
- Filtrar a saída de outros comandos.

## 3. Sintaxe básica

```bash
grep [opções] "padrão" arquivo
```

Exemplo:

```bash
grep "erro" sistema.log
```

Pesquisa a palavra `erro` dentro do arquivo `sistema.log`.

## 4. Principais parâmetros

| Parâmetro | Descrição |
|---|---|
| `-i` | Ignora diferenças entre maiúsculas e minúsculas. |
| `-n` | Exibe o número da linha encontrada. |
| `-v` | Exibe linhas que não correspondem à pesquisa. |
| `-r` | Pesquisa recursivamente em diretórios. |
| `-R` | Pesquisa recursivamente, seguindo links simbólicos. |
| `-l` | Exibe somente os nomes dos arquivos que possuem correspondências. |
| `-c` | Conta as linhas que correspondem à pesquisa em cada arquivo. |
| `-w` | Pesquisa uma palavra inteira. |
| `-x` | Exige que a linha inteira corresponda ao padrão. |
| `-o` | Exibe somente a parte correspondente ao padrão. |
| `-E` | Utiliza expressões regulares estendidas. |
| `-A N` | Exibe N linhas após a correspondência. |
| `-B N` | Exibe N linhas antes da correspondência. |
| `-C N` | Exibe N linhas antes e depois da correspondência. |

## 5. Exemplos práticos

### 5.1 Pesquisar uma palavra em um arquivo

```bash
grep "erro" sistema.log
```

Exibe as linhas que contêm a palavra `erro`.

### 5.2 Ignorar maiúsculas e minúsculas

```bash
grep -i "erro" sistema.log
```

Localiza ocorrências como:

- erro
- ERRO
- Erro
- ErRo

### 5.3 Exibir o número das linhas

```bash
grep -n "erro" sistema.log
```

Exibe as correspondências acompanhadas do número das linhas.

### 5.4 Pesquisar uma palavra inteira

```bash
grep -w "root" /etc/passwd
```

Pesquisa a palavra inteira `root`, evitando correspondências dentro de outras palavras.

### 5.5 Exibir linhas que não correspondem à pesquisa

```bash
grep -v "erro" sistema.log
```

Exibe as linhas que não contêm o padrão informado.

### 5.6 Contar linhas correspondentes

```bash
grep -c "erro" sistema.log
```

Apresenta a quantidade de linhas que possuem correspondência.

Atenção: o resultado representa linhas encontradas, não necessariamente o total de ocorrências da palavra.

### 5.7 Pesquisar em vários arquivos

```bash
grep "erro" *.log
```

Pesquisa a palavra `erro` em todos os arquivos com extensão `.log` do diretório atual.

### 5.8 Pesquisar recursivamente em diretórios

```bash
grep -r "erro" /var/log/
```

Pesquisa o padrão nos arquivos encontrados dentro do diretório e seus subdiretórios.

Em diretórios protegidos, pode ser necessário utilizar `sudo`.

### 5.9 Exibir somente os nomes dos arquivos

```bash
grep -rl "erro" /var/log/
```

Apresenta os nomes dos arquivos que possuem correspondências.

### 5.10 Exibir linhas próximas à correspondência

```bash
grep -C 3 "erro" sistema.log
```

Exibe três linhas antes e três depois de cada correspondência, quando disponíveis.

## 6. Utilizando grep com outros comandos

Uma das funcionalidades mais importantes do `grep` é trabalhar em conjunto com outros comandos utilizando o pipe (`|`).

O pipe encaminha a saída de um comando para a entrada de outro.

### 6.1 Pesquisar processos específicos

```bash
ps aux | grep nginx
```

Pesquisa processos relacionados ao Nginx na saída do comando `ps`.

Observação: o próprio comando `grep nginx` também pode aparecer no resultado.

### 6.2 Pesquisar mensagens de erro em logs

```bash
sudo tail -f /var/log/syslog | grep -i error
```

Acompanha o arquivo em tempo real e apresenta as linhas que contêm `error`.

### 6.3 Pesquisar configurações

```bash
grep -n "PermitRootLogin" /etc/ssh/sshd_config
```

Localiza a configuração relacionada à permissão de acesso SSH do usuário root.

### 6.4 Pesquisar endereços IP

```bash
ip addr | grep "inet "
```

Filtra as linhas que apresentam endereços IPv4 na saída do comando.

## 7. Expressões regulares

O `grep` também permite realizar pesquisas mais avançadas utilizando expressões regulares.

### 7.1 Pesquisar linhas que começam com determinado texto

```bash
grep "^root" /etc/passwd
```

O caractere `^` indica o início da linha.

### 7.2 Pesquisar linhas que terminam com determinado texto

```bash
grep "bash$" /etc/passwd
```

O caractere `$` indica o final da linha.

### 7.3 Pesquisar várias palavras

```bash
grep -E "erro|falha|warning" sistema.log
```

Pesquisa linhas que contenham qualquer um dos padrões informados.

### 7.4 Pesquisar linhas que contenham números

```bash
grep -E "[0-9]+" arquivo.txt
```

Localiza linhas que possuem um ou mais números consecutivos.

## 8. Laboratório prático

### Objetivo

Aprender a pesquisar informações, filtrar mensagens e identificar erros em arquivos de texto.

### Etapa 1 — Criar um arquivo de teste

```bash
nano laboratorio.log
```

Insira o seguinte conteúdo:

```text
Servidor Linux iniciado
Usuario root autenticado
Servico SSH iniciado
Erro de autenticacao
Conexao estabelecida
Falha de conexao
Servico Apache iniciado
WARNING: memoria elevada
ERRO: servico indisponivel
Sistema operacional Ubuntu
```

Salve o arquivo e saia do editor.

### Etapa 2 — Pesquisar a palavra erro

```bash
grep "erro" laboratorio.log
```

Observe que a pesquisa diferencia maiúsculas e minúsculas por padrão.

### Etapa 3 — Ignorar maiúsculas e minúsculas

```bash
grep -i "erro" laboratorio.log
```

Agora as ocorrências de `erro` e `ERRO` serão encontradas.

### Etapa 4 — Exibir os números das linhas

```bash
grep -in "erro" laboratorio.log
```

Observe os números das linhas que possuem correspondências.

### Etapa 5 — Pesquisar várias palavras

```bash
grep -Ei "erro|falha|warning" laboratorio.log
```

Localiza mensagens que contenham qualquer um dos três termos.

### Etapa 6 — Exibir linhas que não possuem erro

```bash
grep -iv "erro" laboratorio.log
```

Exibe as linhas que não correspondem à palavra pesquisada.

### Etapa 7 — Contar as linhas com erro

```bash
grep -ic "erro" laboratorio.log
```

Apresenta a quantidade de linhas que contêm o termo.

## 9. Exercícios

1. Qual é a finalidade do comando `grep`?
2. Como pesquisar uma palavra ignorando maiúsculas e minúsculas?
3. Qual parâmetro exibe o número das linhas?
4. Como pesquisar recursivamente em diretórios?
5. Qual é a diferença entre `-i` e `-v`?
6. Como contar as linhas que possuem uma correspondência?
7. Para que serve o caractere `^` em uma expressão regular?
8. Como pesquisar duas ou mais palavras utilizando uma única expressão?
9. Como filtrar processos relacionados ao SSH?
10. Como pesquisar mensagens de erro em tempo real utilizando `tail` e `grep`?

## 10. Resumo

| Comando | Finalidade |
|---|---|
| `grep "erro" arquivo.log` | Pesquisa uma palavra. |
| `grep -i "erro" arquivo.log` | Ignora maiúsculas e minúsculas. |
| `grep -n "erro" arquivo.log` | Exibe números das linhas. |
| `grep -v "erro" arquivo.log` | Exibe linhas sem correspondência. |
| `grep -r "erro" /var/log/` | Pesquisa recursivamente. |
| `grep -c "erro" arquivo.log` | Conta linhas correspondentes. |
| `grep -w "root" arquivo.txt` | Pesquisa palavra inteira. |
| `grep -l "erro" *.log` | Exibe nomes dos arquivos encontrados. |
| `grep -E "erro\|falha" arquivo.log` | Pesquisa múltiplos padrões. |
| `tail -f arquivo.log \| grep -i error` | Filtra mensagens em tempo real. |

---

**Conclusão**

O comando `grep` é uma ferramenta essencial para pesquisa e análise de informações no Linux.

Sua capacidade de localizar padrões em arquivos e filtrar a saída de outros comandos facilita atividades de diagnóstico, monitoramento e administração de servidores.

É especialmente importante para profissionais de suporte técnico, infraestrutura, redes e administração de sistemas.