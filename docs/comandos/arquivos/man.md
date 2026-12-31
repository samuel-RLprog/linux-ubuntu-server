# MAN — Consultando manuais no Linux

## 1. O que é o comando MAN?

O comando `man` (Manual) permite consultar a documentação oficial de comandos, ferramentas, arquivos de configuração e chamadas do sistema Linux diretamente pelo terminal.

Essas documentações são chamadas de **man pages** (páginas de manual).

Com o `man`, podemos descobrir:

- Para que serve um comando.
- Como utilizar sua sintaxe.
- Quais opções estão disponíveis.
- Quais parâmetros podem ser utilizados.
- Exemplos e informações técnicas.

É uma das ferramentas mais importantes para quem está aprendendo Linux e administrando servidores Ubuntu.

## 2. Consultando o manual de um comando

A sintaxe básica é:

```bash
man comando
```

Exemplo:

```bash
man ls
```

O terminal abrirá o manual do comando `ls`.

Para consultar o manual do comando `chmod`:

```bash
man chmod
```

Para sair da documentação, pressione:

```text
q
```

## 3. Entendendo a estrutura de uma página MAN

Uma página de manual normalmente apresenta várias seções.

As principais são:

| Seção | Conteúdo |
|---|---|
| NAME | Nome e descrição do comando. |
| SYNOPSIS | Sintaxe de utilização. |
| DESCRIPTION | Explicação detalhada. |
| OPTIONS | Opções disponíveis. |
| EXAMPLES | Exemplos de utilização, quando disponíveis. |
| SEE ALSO | Referências a outros comandos e manuais. |
| AUTHOR | Informações sobre o autor, quando disponíveis. |

Exemplo:

```bash
man ls
```

Procure a seção `SYNOPSIS` para entender como o comando pode ser executado.

Depois, consulte `DESCRIPTION` e `OPTIONS` para conhecer seu funcionamento.

**Observação:** nem todas as páginas apresentam exatamente as mesmas seções.

## 4. Conhecendo as seções do MAN

O sistema de manuais organiza a documentação em seções numeradas.

As principais são:

| Seção | Descrição | Exemplo |
|---|---|---|
| 1 | Comandos executados pelo usuário. | `ls(1)` |
| 2 | Chamadas do sistema (System Calls). | `open(2)` |
| 3 | Funções de bibliotecas. | `printf(3)` |
| 4 | Arquivos especiais e dispositivos. | `null(4)` |
| 5 | Formatos de arquivos e configurações. | `passwd(5)` |
| 6 | Jogos e programas recreativos. | `fortune(6)` |
| 7 | Visão geral e convenções diversas. | `regex(7)` |
| 8 | Comandos administrativos do sistema. | `mount(8)` |

### Consultando uma seção específica

Podemos informar o número da seção antes do nome:

```bash
man 5 passwd
```

Esse comando consulta a documentação da seção 5 sobre o formato do arquivo `passwd`.

Já:

```bash
man 1 passwd
```

Consulta a documentação do comando `passwd`, na seção 1.

**Importante:** o mesmo nome pode existir em mais de uma seção. Por isso, especificar a seção ajuda a encontrar a documentação correta.

## 5. Pesquisando manuais disponíveis

Para descobrir quais páginas de manual estão relacionadas a determinado assunto, utilize:

```bash
man -k network
```

Esse comando pesquisa descrições de manuais que contenham o termo informado.

Outra forma é utilizar:

```bash
apropos network
```

O `apropos` realiza uma pesquisa semelhante à opção `-k` do `man`.

### Pesquisa pelo nome exato

```bash
man -f ls
```

Exibe uma descrição resumida das páginas encontradas para `ls`.

O comando equivalente é:

```bash
whatis ls
```

## 6. Navegando dentro de um manual

Quando abrimos uma página de manual, normalmente ela é exibida utilizando o programa `less`.

Por isso, podemos utilizar as teclas de navegação desse programa.

| Tecla | Função |
|---|---|
| `↑` | Sobe uma linha. |
| `↓` | Desce uma linha. |
| `Page Up` | Volta uma página. |
| `Page Down` | Avança uma página. |
| `Space` | Avança uma página. |
| `b` | Volta uma página. |
| `g` | Vai para o início. |
| `G` | Vai para o final. |
| `/palavra` | Pesquisa uma palavra. |
| `n` | Próxima ocorrência. |
| `N` | Ocorrência anterior. |
| `q` | Fecha o manual. |

### Exemplo de pesquisa

Abra:

```bash
man ls
```

Dentro do manual, pressione:

```text
/-l
```

Pressione `Enter` para localizar a opção `-l`.

Utilize `n` para encontrar a próxima ocorrência.

## 7. Opções importantes do comando MAN

| Opção | Descrição |
|---|---|
| `-k` | Pesquisa por palavras nas descrições dos manuais. |
| `-f` | Exibe uma descrição resumida das páginas. |
| `-a` | Exibe todas as páginas correspondentes, uma após outra. |
| `-w` | Mostra a localização do arquivo da página de manual. |
| `-P` | Define o programa utilizado para visualizar o manual. |
| `-M` | Define um caminho alternativo para procurar manuais. |

### Exibindo a localização de um manual

```bash
man -w ls
```

O comando informa o caminho do arquivo de manual correspondente.

### Exibindo todas as páginas correspondentes

```bash
man -a passwd
```

Caso existam várias páginas chamadas `passwd`, o comando permite consultá-las sequencialmente.

## 8. Diferença entre MAN, HELP e --HELP

No Linux, existem diferentes maneiras de consultar a documentação.

### MAN

Consulta as páginas de manual instaladas no sistema.

```bash
man ls
```

### HELP

O comando `help` apresenta informações sobre comandos internos do Bash.

```bash
help cd
```

### --HELP

Muitos programas disponibilizam uma opção para apresentar uma ajuda resumida.

```bash
ls --help
```

### Comparação

| Recurso | Utilização |
|---|---|
| `man` | Manual detalhado de comandos e recursos. |
| `help` | Ajuda dos comandos internos do Bash. |
| `--help` | Ajuda resumida oferecida pelo próprio programa. |

**Dica:** nem todos os comandos oferecem `--help`, especialmente os comandos internos do shell. Nesses casos, consulte `help` ou `man`, conforme a documentação disponível.

## 9. Instalando páginas de manual no Ubuntu

Em algumas instalações mínimas do Ubuntu Server, determinados manuais podem não estar disponíveis.

Para instalar a documentação básica:

```bash
sudo apt update
sudo apt install man-db manpages
```

Para consultar manuais relacionados ao desenvolvimento e às bibliotecas do sistema, também existem pacotes específicos.

Exemplo:

```bash
sudo apt install manpages-dev
```

Depois da instalação, tente novamente:

```bash
man ls
```

**Observação:** a disponibilidade de páginas específicas depende dos pacotes instalados e da versão do Ubuntu.

## 10. Laboratório prático

Vamos praticar a consulta de documentação no Ubuntu Server.

### Etapa 1 — Consultando o manual do LS

```bash
man ls
```

Identifique as seções `NAME`, `SYNOPSIS` e `DESCRIPTION`.

Saia pressionando `q`.

### Etapa 2 — Consultando o manual do CHMOD

```bash
man chmod
```

Procure a opção `-R`.

Identifique para que ela serve.

### Etapa 3 — Consultando uma seção específica

```bash
man 5 passwd
```

Observe a documentação relacionada ao arquivo `/etc/passwd`.

### Etapa 4 — Pesquisando um assunto

```bash
man -k network
```

Observe os manuais encontrados relacionados a redes.

### Etapa 5 — Consultando uma descrição resumida

```bash
whatis ls
```

Observe a descrição apresentada.

### Etapa 6 — Consultando a localização do manual

```bash
man -w ls
```

Identifique onde a página de manual está armazenada.

## 11. Exercícios

**1. Qual é a principal função do comando `man`?**

- A) Instalar programas.
- B) Consultar documentação de comandos e recursos do Linux.
- C) Alterar permissões.
- D) Monitorar processos.

**2. Qual comando abre o manual do `chmod`?**

- A) `help chmod`
- B) `chmod man`
- C) `man chmod`
- D) `ls chmod`

**3. Qual tecla fecha uma página de manual?**

- A) `Enter`
- B) `Space`
- C) `q`
- D) `g`

**4. Qual seção do manual apresenta formatos de arquivos e configurações?**

- A) Seção 1.
- B) Seção 3.
- C) Seção 5.
- D) Seção 8.

**5. Qual comando pesquisa manuais relacionados a uma palavra?**

- A) `man -k network`
- B) `man -w network`
- C) `chmod network`
- D) `ls network`

**6. Qual comando apresenta a ajuda dos comandos internos do Bash?**

- A) `man -R`
- B) `help`
- C) `chown`
- D) `apropos -R`

## 12. Resumo

O comando `man` é uma ferramenta fundamental para consultar a documentação disponível no Linux.

Principais comandos:

| Comando | Finalidade |
|---|---|
| `man ls` | Consulta o manual do LS. |
| `man chmod` | Consulta o manual do CHMOD. |
| `man 5 passwd` | Consulta a seção 5 do manual PASSWD. |
| `man -k network` | Pesquisa manuais por assunto. |
| `man -f ls` | Exibe descrição resumida. |
| `man -w ls` | Mostra a localização do manual. |
| `apropos network` | Pesquisa manuais por assunto. |
| `whatis ls` | Exibe descrição resumida. |

**Dica final:** aprenda a utilizar o `man`. A documentação instalada no próprio servidor é uma das melhores ferramentas para aprender Linux e resolver problemas sem depender de pesquisas externas.