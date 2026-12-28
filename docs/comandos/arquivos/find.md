# Comando `find` — Localização de arquivos e diretórios no Linux

## 1. O que é o comando find?

O comando `find` permite localizar arquivos e diretórios dentro de uma estrutura de pastas no Linux.

É uma ferramenta muito utilizada por administradores de sistemas para encontrar arquivos de configuração, logs, scripts, arquivos grandes e documentos específicos.

O `find` permite realizar pesquisas utilizando diferentes critérios, como nome, extensão, tamanho, data de modificação, proprietário e permissões.

## 2. Para que serve o find?

O comando `find` permite:

- Localizar arquivos pelo nome.
- Pesquisar diretórios específicos.
- Encontrar arquivos por extensão.
- Localizar arquivos por tamanho.
- Pesquisar arquivos por data de modificação.
- Identificar arquivos de determinado proprietário.
- Localizar arquivos por permissões.
- Executar comandos sobre os resultados encontrados.

## 3. Sintaxe básica

```bash
find [caminho] [expressão]
```

Exemplo:

```bash
find /home -name "arquivo.txt"
```

Pesquisa o arquivo `arquivo.txt` dentro do diretório `/home` e seus subdiretórios.

## 4. Principais parâmetros

| Parâmetro | Descrição |
|---|---|
| `-name` | Pesquisa pelo nome, diferenciando maiúsculas e minúsculas. |
| `-iname` | Pesquisa pelo nome, ignorando maiúsculas e minúsculas. |
| `-type f` | Pesquisa somente arquivos regulares. |
| `-type d` | Pesquisa somente diretórios. |
| `-type l` | Pesquisa links simbólicos. |
| `-size` | Pesquisa por tamanho. |
| `-mtime` | Pesquisa pela data de modificação em dias. |
| `-mmin` | Pesquisa pela data de modificação em minutos. |
| `-user` | Pesquisa arquivos pertencentes a determinado usuário. |
| `-group` | Pesquisa arquivos pertencentes a determinado grupo. |
| `-perm` | Pesquisa arquivos por permissões. |
| `-empty` | Localiza arquivos e diretórios vazios. |
| `-maxdepth` | Limita a profundidade da pesquisa. |
| `-exec` | Executa um comando sobre os resultados encontrados. |

## 5. Exemplos práticos

### 5.1 Localizar um arquivo pelo nome

```bash
find /home -name "relatorio.txt"
```

Pesquisa arquivos com o nome exato `relatorio.txt` dentro de `/home`.

### 5.2 Ignorar maiúsculas e minúsculas

```bash
find /home -iname "relatorio.txt"
```

Também encontra nomes como:

- relatorio.txt
- Relatorio.txt
- RELATORIO.TXT

### 5.3 Localizar todos os arquivos de uma extensão

```bash
find /home -type f -name "*.pdf"
```

Localiza arquivos com extensão `.pdf`.

Outro exemplo:

```bash
find /var/log -type f -name "*.log"
```

Localiza arquivos com extensão `.log` dentro de `/var/log`.

### 5.4 Localizar somente diretórios

```bash
find /home -type d
```

Exibe os diretórios encontrados dentro do caminho informado.

### 5.5 Localizar arquivos por tamanho

```bash
find /var/log -type f -size +100M
```

Localiza arquivos maiores que 100 MB.

Outros exemplos:

```bash
find /home -type f -size -10k
```

Localiza arquivos menores que 10 KiB.

```bash
find /home -type f -size 50M
```

Localiza arquivos cujo tamanho corresponde ao intervalo de 50 MiB, conforme a unidade utilizada pelo `find`.

### 5.6 Localizar arquivos modificados recentemente

```bash
find /var/log -type f -mtime -1
```

Localiza arquivos modificados há menos de um dia.

Outro exemplo:

```bash
find /home -type f -mmin -30
```

Localiza arquivos modificados nos últimos trinta minutos.

### 5.7 Localizar arquivos vazios

```bash
find /home -type f -empty
```

Localiza arquivos sem conteúdo.

Para localizar diretórios vazios:

```bash
find /home -type d -empty
```

### 5.8 Limitar a profundidade da pesquisa

```bash
find /home -maxdepth 2 -type f
```

Limita a pesquisa a dois níveis de profundidade a partir do diretório informado.

### 5.9 Localizar arquivos de determinado usuário

```bash
find /home -type f -user samuel
```

Localiza arquivos pertencentes ao usuário `samuel`, caso ele exista no sistema.

### 5.10 Localizar arquivos por permissão

```bash
find /home -type f -perm 644
```

Localiza arquivos com exatamente as permissões indicadas.

Outro exemplo:

```bash
find /home -type f -perm -4000
```

Localiza arquivos que possuem o bit SUID ativado.

## 6. Utilizando find com -exec

Uma das funcionalidades mais importantes do `find` é executar comandos sobre os arquivos encontrados.

O parâmetro `-exec` permite realizar ações automatizadas.

### 6.1 Exibir informações dos arquivos encontrados

```bash
find /var/log -type f -name "*.log" -exec ls -lh {} \;
```

Executa `ls -lh` para cada arquivo encontrado.

Entendendo a sintaxe:

| Elemento | Significado |
|---|---|
| `-exec` | Executa um comando. |
| `ls -lh` | Comando executado sobre os arquivos. |
| `{}` | Representa cada resultado encontrado. |
| `\;` | Indica o encerramento do comando executado. |

### 6.2 Alterar permissões de arquivos encontrados

```bash
find /home/samuel/scripts -type f -name "*.sh" -exec chmod 750 {} \;
```

Aplica a permissão `750` aos arquivos `.sh` encontrados.

Utilize esse tipo de operação somente quando tiver certeza de que as permissões desejadas são adequadas.

### 6.3 Executar uma ação em vários arquivos

```bash
find /var/log -type f -name "*.log" -exec ls -lh {} +
```

A forma `{}` `+` permite agrupar vários resultados em uma mesma execução do comando.

## 7. Combinar find com grep

Os comandos `find` e `grep` podem trabalhar juntos para localizar arquivos e pesquisar conteúdo.

### Exemplo 1 — Pesquisar arquivos de log

```bash
find /var/log -type f -name "*.log"
```

Localiza os arquivos de log.

### Exemplo 2 — Pesquisar mensagens de erro nos arquivos encontrados

```bash
find /var/log -type f -name "*.log" -exec grep -iH "erro" {} +
```

Pesquisa a palavra `erro` nos arquivos encontrados.

O parâmetro `-H` faz com que o nome do arquivo seja exibido junto com a correspondência.

### Exemplo 3 — Localizar scripts Python

```bash
find /home -type f -name "*.py"
```

Localiza arquivos Python dentro do diretório `/home`.

## 8. Cuidados importantes

O comando `find` pode ser utilizado para executar operações que modificam ou removem arquivos.

Antes de executar ações em massa, verifique os resultados da pesquisa.

Por exemplo, antes de excluir arquivos temporários:

```bash
find /tmp -type f -name "*.tmp"
```

Depois de conferir os resultados, caso tenha certeza de que deseja removê-los:

```bash
find /tmp -type f -name "*.tmp" -delete
```

**Atenção:** o parâmetro `-delete` remove os arquivos encontrados. Não utilize comandos de exclusão sem verificar cuidadosamente o caminho e os critérios da pesquisa.

## 9. Laboratório prático

### Objetivo

Aprender a localizar arquivos e diretórios utilizando diferentes critérios.

### Etapa 1 — Criar uma estrutura de teste

```bash
mkdir -p laboratorio/documentos
mkdir -p laboratorio/logs
mkdir -p laboratorio/scripts
```

### Etapa 2 — Criar arquivos de teste

```bash
touch laboratorio/documentos/relatorio.pdf
touch laboratorio/documentos/manual.txt
touch laboratorio/logs/sistema.log
touch laboratorio/logs/erro.log
touch laboratorio/scripts/backup.sh
```

### Etapa 3 — Localizar arquivos PDF

```bash
find laboratorio -type f -name "*.pdf"
```

Observe o resultado.

### Etapa 4 — Localizar arquivos de log

```bash
find laboratorio -type f -name "*.log"
```

### Etapa 5 — Localizar diretórios

```bash
find laboratorio -type d
```

### Etapa 6 — Localizar arquivos vazios

```bash
find laboratorio -type f -empty
```

Os arquivos criados com `touch` estarão vazios.

### Etapa 7 — Localizar scripts

```bash
find laboratorio -type f -name "*.sh"
```

### Etapa 8 — Exibir detalhes dos arquivos encontrados

```bash
find laboratorio -type f -exec ls -lh {} +
```

Observe os nomes, tamanhos e permissões dos arquivos.

## 10. Exercícios

1. Qual é a finalidade do comando `find`?
2. Qual parâmetro permite pesquisar pelo nome de um arquivo?
3. Qual é a diferença entre `-name` e `-iname`?
4. Como localizar somente diretórios?
5. Como encontrar arquivos maiores que 100 MB?
6. Como localizar arquivos modificados nos últimos trinta minutos?
7. Qual é a finalidade do parâmetro `-exec`?
8. O que representa `{}` em uma expressão com `-exec`?
9. Como localizar arquivos com extensão `.log`?
10. Por que é importante conferir os resultados antes de utilizar `-delete`?

## 11. Resumo

| Comando | Finalidade |
|---|---|
| `find /home -name "arquivo.txt"` | Localiza pelo nome. |
| `find /home -iname "arquivo.txt"` | Pesquisa sem diferenciar maiúsculas. |
| `find /home -type f` | Localiza arquivos. |
| `find /home -type d` | Localiza diretórios. |
| `find /home -type f -size +100M` | Localiza arquivos maiores que 100 MB. |
| `find /home -type f -mtime -1` | Localiza arquivos modificados no último dia. |
| `find /home -type f -empty` | Localiza arquivos vazios. |
| `find /home -maxdepth 2` | Limita a profundidade. |
| `find /home -type f -user samuel` | Pesquisa por proprietário. |
| `find /home -type f -exec ls -lh {} +` | Executa um comando sobre os resultados. |

---

**Conclusão**

O comando `find` é uma ferramenta fundamental para localizar e administrar arquivos e diretórios em sistemas Linux.

Sua flexibilidade permite realizar pesquisas simples e avançadas, automatizar tarefas e facilitar a administração de servidores.

É especialmente útil para profissionais de infraestrutura, suporte técnico, administração de sistemas e automação.