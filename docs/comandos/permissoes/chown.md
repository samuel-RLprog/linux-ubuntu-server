# CHOWN — Alterando o proprietário e o grupo de arquivos

## 1. O que é o comando CHOWN?

O comando `chown` (Change Owner) é utilizado no Linux para alterar o **proprietário** e o **grupo** associados a arquivos e diretórios.

No Linux, cada arquivo ou diretório possui:

- **Proprietário (Owner):** usuário responsável pelo arquivo.
- **Grupo (Group):** grupo de usuários associado ao arquivo.
- **Permissões:** definem quem pode ler, modificar ou executar o arquivo.

O comando `chown` permite modificar o proprietário e o grupo sem precisar alterar as permissões de acesso.

## 2. Visualizando proprietário e grupo

Antes de alterar essas informações, podemos consultar quem é o proprietário e qual grupo está associado ao arquivo.

### Utilizando ls -l

```bash
ls -l
```

Exemplo de saída:

```text
-rw-r--r-- 1 samuel suporte 1024 dez 28 10:30 arquivo.txt
```

Entendendo o resultado:

| Informação | Significado |
|---|---|
| `-rw-r--r--` | Permissões |
| `samuel` | Proprietário |
| `suporte` | Grupo |
| `1024` | Tamanho em bytes |
| `arquivo.txt` | Nome do arquivo |

### Utilizando stat

O comando `stat` apresenta informações detalhadas sobre um arquivo.

```bash
stat arquivo.txt
```

Entre as informações exibidas, procure:

```text
Uid: (1000/samuel)
Gid: (1000/suporte)
```

- `Uid`: identificação do proprietário.
- `Gid`: identificação do grupo.

### Consultando o usuário atual

```bash
id
```

Para consultar apenas o nome do usuário:

```bash
whoami
```

Para consultar os grupos aos quais o usuário pertence:

```bash
groups
```

## 3. Sintaxe do comando CHOWN

A estrutura básica é:

```bash
sudo chown [opções] usuário[:grupo] arquivo
```

Onde:

- `sudo`: executa o comando com privilégios administrativos.
- `chown`: comando para alterar proprietário e grupo.
- `usuário`: novo proprietário.
- `grupo`: novo grupo associado ao arquivo.
- `arquivo`: arquivo ou diretório que será alterado.

**Importante:** normalmente é necessário utilizar `sudo` para alterar o proprietário de um arquivo.

## 4. Alterando somente o proprietário

Para alterar apenas o proprietário de um arquivo:

```bash
sudo chown samuel arquivo.txt
```

Nesse exemplo, o usuário `samuel` passa a ser o proprietário de `arquivo.txt`.

Para conferir a alteração:

```bash
ls -l arquivo.txt
```

O grupo atual será mantido.

## 5. Alterando somente o grupo

Para modificar apenas o grupo associado ao arquivo:

```bash
sudo chown :suporte arquivo.txt
```

Nesse exemplo, o grupo do arquivo será alterado para `suporte`, sem modificar o proprietário.

Outra alternativa é utilizar o comando `chgrp`:

```bash
sudo chgrp suporte arquivo.txt
```

O `chgrp` é específico para alterações de grupo.

## 6. Alterando proprietário e grupo ao mesmo tempo

Também podemos modificar as duas informações em um único comando:

```bash
sudo chown samuel:suporte arquivo.txt
```

Nesse exemplo:

- Proprietário: `samuel`.
- Grupo: `suporte`.

Para verificar:

```bash
ls -l arquivo.txt
```

## 7. Mantendo o grupo atual

É possível alterar o proprietário e preservar o grupo atual utilizando dois-pontos após o nome do usuário:

```bash
sudo chown samuel: arquivo.txt
```

O comando altera o proprietário para `samuel`, mantendo o grupo existente.

## 8. Alterando proprietário de diretórios e seus arquivos

A opção `-R` realiza a alteração de forma recursiva.

Isso significa que o comando será aplicado ao diretório informado e também aos arquivos e subdiretórios existentes dentro dele.

Exemplo:

```bash
sudo chown -R samuel:suporte /home/samuel/documentos
```

Todos os arquivos e diretórios dentro de `documentos` terão o proprietário e o grupo alterados.

**Atenção:** utilize `-R` com cuidado. Uma alteração recursiva em diretórios importantes do sistema pode causar problemas de funcionamento e segurança.

## 9. Opções importantes do CHOWN

| Opção | Descrição |
|---|---|
| `-R` | Altera recursivamente arquivos e diretórios. |
| `-v` | Exibe todas as alterações realizadas. |
| `-c` | Exibe informações somente quando ocorre uma alteração. |
| `-h` | Altera o proprietário do link simbólico, em vez do arquivo apontado. |
| `--reference` | Utiliza outro arquivo como referência de proprietário e grupo. |

### Exibindo as alterações

```bash
sudo chown -v samuel:suporte arquivo.txt
```

O terminal apresenta informações sobre a operação.

### Exibindo somente alterações realizadas

```bash
sudo chown -c samuel:suporte arquivo.txt
```

### Utilizando outro arquivo como referência

```bash
sudo chown --reference=arquivo_referencia.txt arquivo.txt
```

Nesse exemplo, o proprietário e o grupo de `arquivo.txt` serão ajustados para corresponder aos do arquivo de referência.

## 10. Diferença entre CHOWN e CHMOD

Os comandos `chown` e `chmod` são frequentemente utilizados na administração de permissões do Linux, mas possuem funções diferentes.

| Comando | Função |
|---|---|
| `chown` | Altera o proprietário e o grupo. |
| `chmod` | Altera as permissões de acesso. |

Exemplo com CHOWN:

```bash
sudo chown samuel:suporte arquivo.txt
```

Exemplo com CHMOD:

```bash
chmod 644 arquivo.txt
```

Lembre-se:

- `chown`: quem é o proprietário?
- `chmod`: o que cada usuário pode fazer?

## 11. Cuidados importantes

Antes de executar o comando `chown`, considere algumas recomendações:

1. Confira o proprietário e o grupo atuais com `ls -l`.
2. Verifique se o usuário e o grupo informados existem.
3. Evite utilizar `-R` sem verificar o diretório de destino.
4. Não altere indiscriminadamente permissões de diretórios do sistema, como `/etc`, `/usr` e `/var`.
5. Utilize `sudo` somente quando necessário.

Uma alteração incorreta de proprietário pode impedir que serviços e aplicações acessem arquivos importantes.

## 12. Laboratório prático

Vamos praticar o uso do comando `chown` em um diretório isolado.

### Etapa 1 — Criando um diretório

```bash
mkdir laboratorio-chown
```

Entre no diretório:

```bash
cd laboratorio-chown
```

### Etapa 2 — Criando um arquivo

```bash
touch arquivo.txt
```

### Etapa 3 — Consultando proprietário e grupo

```bash
ls -l arquivo.txt
```

Observe as informações apresentadas.

### Etapa 4 — Consultando o usuário e grupo atuais

```bash
id
```

### Etapa 5 — Aplicando uma alteração

Para praticar a sintaxe sem trocar o arquivo para outro usuário, execute:

```bash
sudo chown "$USER":"$(id -gn)" arquivo.txt
```

Esse exemplo define como proprietário o usuário atual e como grupo o grupo principal atual.

### Etapa 6 — Conferindo o resultado

```bash
ls -l arquivo.txt
```

Compare o resultado com o apresentado anteriormente.

**Observação:** como estamos utilizando o próprio usuário e grupo atuais, talvez não exista uma mudança visível. Para testar uma transferência real de propriedade, utilize um usuário de laboratório que já exista no sistema.

## 13. Exercícios

Teste seus conhecimentos:

**1. Qual é a função principal do comando `chown`?**

- A) Alterar permissões de arquivos.
- B) Alterar proprietário e grupo.
- C) Excluir arquivos.
- D) Listar processos.

**2. Qual opção permite alterar recursivamente um diretório e seu conteúdo?**

- A) `-v`
- B) `-c`
- C) `-R`
- D) `-h`

**3. Qual comando altera somente o grupo de um arquivo?**

- A) `chmod`
- B) `chgrp`
- C) `chown`
- D) `chdir`

**4. Qual comando altera proprietário e grupo simultaneamente?**

- A) `sudo chown samuel:suporte arquivo.txt`
- B) `chmod 755 arquivo.txt`
- C) `ls -l arquivo.txt`
- D) `whoami`

## 14. Resumo

O comando `chown` é essencial para administrar a propriedade de arquivos e diretórios no Linux.

Principais comandos:

| Comando | Finalidade |
|---|---|
| `chown usuario arquivo` | Altera o proprietário. |
| `chown :grupo arquivo` | Altera o grupo. |
| `chown usuario:grupo arquivo` | Altera proprietário e grupo. |
| `chown -R usuario:grupo diretorio` | Altera recursivamente. |
| `chown -v usuario arquivo` | Exibe as alterações. |
| `chown --reference=arquivo arquivo2` | Copia proprietário e grupo de referência. |

**Dica:** compreender `chown` e `chmod` é fundamental para administrar permissões, usuários e grupos em servidores Linux.