# Comando `chmod` — Gerenciamento de permissões no Linux

## 1. O que é o comando chmod?

O comando `chmod` (Change Mode) permite alterar as permissões de arquivos e diretórios em sistemas Linux.

As permissões determinam quais usuários podem ler, modificar ou executar determinado arquivo.

É uma ferramenta essencial para administração de servidores, segurança da informação e controle de acesso.

## 2. Como funcionam as permissões no Linux?

O Linux utiliza três categorias principais de usuários para definir permissões:

| Categoria | Representação | Significado |
|---|---|---|
| User | `u` | Proprietário do arquivo. |
| Group | `g` | Grupo associado ao arquivo. |
| Others | `o` | Demais usuários do sistema. |
| All | `a` | Todas as categorias. |

Existem três permissões básicas:

| Permissão | Representação | Valor | Significado |
|---|---|---:|---|
| Read | `r` | 4 | Permite ler o conteúdo. |
| Write | `w` | 2 | Permite modificar o conteúdo. |
| Execute | `x` | 1 | Permite executar um arquivo ou acessar um diretório. |

## 3. Visualizando permissões

Para consultar as permissões de um arquivo, utilize:

```bash
ls -l arquivo.txt
```

Exemplo de saída:

```text
-rwxr-xr-- 1 samuel suporte 1024 Dec 28 10:00 script.sh
```

Entendendo as informações:

```text
-rwxr-xr--
```

| Parte | Significado |
|---|---|
| `-` | Arquivo regular. |
| `rwx` | Permissões do proprietário. |
| `r-x` | Permissões do grupo. |
| `r--` | Permissões de outros usuários. |

O primeiro caractere também pode indicar outros tipos de objetos:

| Símbolo | Tipo |
|---|---|
| `-` | Arquivo regular. |
| `d` | Diretório. |
| `l` | Link simbólico. |

## 4. Sintaxe básica

```bash
chmod [opções] permissões arquivo
```

Exemplo:

```bash
chmod 755 script.sh
```

Altera as permissões do arquivo `script.sh`.

## 5. Utilizando chmod no modo numérico (octal)

No modo numérico, cada permissão possui um valor:

| Permissão | Valor |
|---|---:|
| Leitura (`r`) | 4 |
| Escrita (`w`) | 2 |
| Execução (`x`) | 1 |

Os valores são somados para formar a permissão desejada.

### 5.1 Exemplos de combinações

| Valor | Permissões | Significado |
|---:|---|---|
| 7 | `rwx` | Leitura, escrita e execução. |
| 6 | `rw-` | Leitura e escrita. |
| 5 | `r-x` | Leitura e execução. |
| 4 | `r--` | Somente leitura. |
| 0 | `---` | Nenhuma permissão. |

### 5.2 Exemplo: permissão 755

```bash
chmod 755 script.sh
```

Resultado:

```text
rwxr-xr-x
```

Significado:

- Proprietário: leitura, escrita e execução.
- Grupo: leitura e execução.
- Outros: leitura e execução.

### 5.3 Exemplo: permissão 644

```bash
chmod 644 arquivo.txt
```

Resultado:

```text
rw-r--r--
```

Significado:

- Proprietário: leitura e escrita.
- Grupo: somente leitura.
- Outros: somente leitura.

É uma configuração comum para arquivos de texto que não precisam ser executados.

### 5.4 Exemplo: permissão 700

```bash
chmod 700 arquivo.txt
```

Resultado:

```text
rwx------
```

Somente o proprietário possui permissões.

### 5.5 Exemplo: permissão 777

```bash
chmod 777 arquivo.txt
```

Resultado:

```text
rwxrwxrwx
```

Todos os usuários recebem permissões de leitura, escrita e execução.

**Atenção:** evite utilizar `777` indiscriminadamente. Essa configuração concede acesso amplo e pode permitir alterações indevidas nos arquivos.

## 6. Utilizando chmod no modo simbólico

O modo simbólico permite modificar permissões sem precisar calcular valores numéricos.

Os operadores principais são:

| Operador | Função |
|---|---|
| `+` | Adiciona permissões. |
| `-` | Remove permissões. |
| `=` | Define exatamente as permissões indicadas. |

### 6.1 Adicionar permissão de execução

```bash
chmod u+x script.sh
```

Adiciona execução para o proprietário.

### 6.2 Remover permissão de escrita

```bash
chmod g-w arquivo.txt
```

Remove a permissão de escrita do grupo.

### 6.3 Adicionar leitura para todos

```bash
chmod a+r arquivo.txt
```

Adiciona leitura para proprietário, grupo e outros.

### 6.4 Definir permissões somente de leitura

```bash
chmod u=r,g=r,o=r arquivo.txt
```

Define somente leitura para todas as categorias.

### 6.5 Adicionar execução para grupo e outros

```bash
chmod go+x script.sh
```

Adiciona execução para grupo e outros usuários.

## 7. Alterar permissões de diretórios

As permissões de diretórios possuem características importantes:

| Permissão | Significado em diretórios |
|---|---|
| `r` | Permite listar os nomes das entradas do diretório. |
| `w` | Permite criar, remover e renomear entradas, respeitadas as demais permissões e restrições. |
| `x` | Permite acessar e atravessar o diretório. |

### 7.1 Criar um diretório acessível pelo proprietário

```bash
chmod 700 documentos
```

Somente o proprietário terá acesso ao diretório.

### 7.2 Permitir leitura e acesso para todos

```bash
chmod 755 compartilhado
```

O proprietário poderá modificar o diretório. Grupo e outros poderão listar e acessar seu conteúdo, respeitadas as permissões dos arquivos internos.

## 8. Alterar permissões recursivamente

O parâmetro `-R` aplica a alteração ao diretório informado e ao conteúdo encontrado dentro dele.

Exemplo:

```bash
chmod -R 755 /home/samuel/scripts
```

Aplica a permissão `755` aos arquivos e diretórios dentro da estrutura.

**Atenção:** essa operação pode deixar arquivos comuns executáveis sem necessidade. Em muitos casos, é melhor configurar diretórios e arquivos separadamente.

Exemplo:

```bash
find /home/samuel/projeto -type d -exec chmod 755 {} +
find /home/samuel/projeto -type f -exec chmod 644 {} +
```

Nesse exemplo:

- Diretórios recebem `755`.
- Arquivos regulares recebem `644`.

Adapte os caminhos e permissões às necessidades do ambiente.

## 9. Permissões especiais

Além das permissões tradicionais, o Linux possui três bits especiais.

### 9.1 SUID

O SUID permite que um executável seja executado com o identificador efetivo do proprietário do arquivo.

Exemplo de consulta:

```bash
ls -l /usr/bin/passwd
```

Um arquivo com SUID apresenta `s` na posição de execução do proprietário.

Exemplo:

```text
-rwsr-xr-x
```

O SUID deve ser utilizado somente quando necessário, pois pode ampliar privilégios de execução.

### 9.2 SGID

O SGID possui comportamentos diferentes conforme aplicado a arquivos ou diretórios.

Em executáveis, permite utilizar o identificador efetivo do grupo proprietário.

Em diretórios, faz com que novos arquivos e subdiretórios normalmente herdem o grupo do diretório pai.

Exemplo:

```bash
chmod g+s compartilhado
```

Consulta:

```bash
ls -ld compartilhado
```

### 9.3 Sticky Bit

O Sticky Bit é utilizado principalmente em diretórios compartilhados.

Ele restringe a remoção e renomeação de arquivos: normalmente, somente o proprietário do arquivo, o proprietário do diretório ou o administrador poderá realizar essas operações.

Exemplo:

```bash
chmod +t compartilhado
```

Um exemplo conhecido é o diretório `/tmp`.

Para consultar:

```bash
ls -ld /tmp
```

### 9.4 Valores numéricos especiais

| Bit especial | Valor |
|---|---:|
| SUID | 4 |
| SGID | 2 |
| Sticky Bit | 1 |

Exemplo:

```bash
chmod 4755 programa
```

Define SUID junto às permissões `755`.

```bash
chmod 2755 compartilhado
```

Define SGID junto às permissões `755`.

```bash
chmod 1777 compartilhado
```

Define Sticky Bit junto às permissões `777`.

## 10. Principais opções do chmod

| Opção | Descrição |
|---|---|
| `-R` | Altera permissões recursivamente. |
| `-v` | Exibe informações sobre as alterações. |
| `-c` | Exibe informações somente quando uma alteração ocorre. |
| `-f` | Suprime mensagens de erro. |
| `--reference` | Utiliza as permissões de outro arquivo como referência. |

Exemplo utilizando `-v`:

```bash
chmod -v 644 arquivo.txt
```

Exemplo utilizando outro arquivo como referência:

```bash
chmod --reference=modelo.txt destino.txt
```

## 11. Laboratório prático

### Objetivo

Aprender a consultar e alterar permissões de arquivos e diretórios.

### Etapa 1 — Criar um diretório de laboratório

```bash
mkdir laboratorio-chmod
cd laboratorio-chmod
```

### Etapa 2 — Criar arquivos de teste

```bash
touch arquivo.txt
touch script.sh
```

### Etapa 3 — Consultar permissões

```bash
ls -l
```

Observe as permissões iniciais.

### Etapa 4 — Definir permissão 644

```bash
chmod 644 arquivo.txt
```

Confira:

```bash
ls -l arquivo.txt
```

### Etapa 5 — Definir permissão 755

```bash
chmod 755 script.sh
```

Confira:

```bash
ls -l script.sh
```

### Etapa 6 — Adicionar execução pelo modo simbólico

```bash
chmod u+x arquivo.txt
```

Confira novamente:

```bash
ls -l arquivo.txt
```

### Etapa 7 — Remover escrita do grupo

```bash
chmod g-w arquivo.txt
```

Confira:

```bash
ls -l arquivo.txt
```

### Etapa 8 — Criar um diretório compartilhado

```bash
mkdir compartilhado
chmod 2775 compartilhado
```

Confira:

```bash
ls -ld compartilhado
```

Observe a presença do bit SGID.

## 12. Exercícios

1. Qual é a finalidade do comando `chmod`?
2. O que representam as permissões `r`, `w` e `x`?
3. Qual é o valor numérico de leitura?
4. Qual é o resultado da permissão `755`?
5. Qual é a diferença entre `644` e `755`?
6. Como adicionar execução somente para o proprietário?
7. Para que serve a opção `-R`?
8. Qual é a finalidade do SUID?
9. Qual é a função do SGID em diretórios?
10. Por que a permissão `777` deve ser evitada quando não é necessária?

## 13. Resumo

| Comando | Finalidade |
|---|---|
| `chmod 755 script.sh` | Define permissão 755. |
| `chmod 644 arquivo.txt` | Define permissão 644. |
| `chmod 700 arquivo.txt` | Restringe acesso ao proprietário. |
| `chmod 777 arquivo.txt` | Concede todas as permissões a todos. |
| `chmod u+x script.sh` | Adiciona execução ao proprietário. |
| `chmod g-w arquivo.txt` | Remove escrita do grupo. |
| `chmod a+r arquivo.txt` | Adiciona leitura para todos. |
| `chmod -R 755 diretorio` | Altera permissões recursivamente. |
| `chmod g+s diretorio` | Ativa SGID. |
| `chmod +t diretorio` | Ativa Sticky Bit. |

---

**Conclusão**

O comando `chmod` é fundamental para controlar o acesso a arquivos e diretórios no Linux.

Compreender as permissões numéricas, simbólicas e especiais permite administrar servidores com mais segurança, evitando acessos indevidos e alterações não autorizadas.