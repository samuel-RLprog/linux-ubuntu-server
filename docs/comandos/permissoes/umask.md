# UMASK — Máscara de permissões padrão

## 1. O que é o comando UMASK?

O comando `umask` (User File Creation Mode Mask) permite definir quais permissões serão removidas automaticamente de novos arquivos e diretórios criados pelo usuário.

Em outras palavras, ele controla as permissões padrão de criação.

Por exemplo, quando um usuário cria um arquivo ou diretório, o Linux aplica uma máscara que determina quais permissões não estarão disponíveis inicialmente.

O `umask` é importante para a segurança do sistema, pois ajuda a evitar que arquivos sejam criados com permissões excessivamente abertas.

## 2. Consultando a máscara atual

Para visualizar a máscara configurada para a sessão atual:

```bash
umask
```

Exemplo de saída:

```text
0022
```

Esse resultado representa a máscara de permissões utilizada pelo usuário.

Também podemos consultar a representação simbólica:

```bash
umask -S
```

Exemplo:

```text
u=rwx,g=rx,o=rx
```

Essa saída representa as permissões que serão utilizadas como referência para a criação de novos arquivos e diretórios.

## 3. Entendendo as permissões do Linux

Antes de compreender o `umask`, precisamos conhecer as permissões básicas.

| Permissão | Valor | Significado |
|---|---:|---|
| Leitura (r) | 4 | Permite visualizar o conteúdo. |
| Escrita (w) | 2 | Permite modificar o conteúdo. |
| Execução (x) | 1 | Permite executar arquivos ou acessar diretórios. |

As permissões são organizadas em três categorias:

- **Usuário (u):** proprietário do arquivo.
- **Grupo (g):** usuários pertencentes ao grupo associado.
- **Outros (o):** todos os demais usuários.

Exemplo:

```text
rwxr-xr-x
```

Representação numérica:

```text
755
```

## 4. Como funciona o UMASK?

O `umask` define quais permissões serão removidas das permissões-base de criação.

O Linux utiliza bases diferentes:

| Tipo | Permissão-base |
|---|---:|
| Arquivos comuns | 666 |
| Diretórios | 777 |

**Importante:** arquivos comuns não recebem permissão de execução automaticamente. Por isso, a base dos arquivos é `666`, e não `777`.

A máscara remove permissões da base.

### Exemplo com UMASK 022

Máscara:

```text
022
```

Para diretórios:

```text
777
-022
----
755
```

Resultado:

```text
rwxr-xr-x
```

Para arquivos:

```text
666
-022
----
644
```

Resultado:

```text
rw-r--r--
```

Assim, com `umask 022`:

- Diretórios novos normalmente recebem permissões `755`.
- Arquivos novos normalmente recebem permissões `644`.

**Atenção:** essa subtração é uma forma simplificada de visualizar o resultado. Tecnicamente, o `umask` remove os bits de permissão indicados pela máscara, não realiza uma subtração aritmética comum.

## 5. Alterando o UMASK

Para definir uma nova máscara, utilize:

```bash
umask 027
```

Nesse exemplo, a máscara será alterada para `027` na sessão atual.

Com essa configuração, os resultados normalmente serão:

| Tipo | Permissão resultante |
|---|---:|
| Arquivo | 640 |
| Diretório | 750 |

Isso significa:

- O proprietário mantém suas permissões.
- O grupo pode ler arquivos e acessar diretórios.
- Outros usuários não recebem permissões.

### Exemplo com UMASK 077

```bash
umask 077
```

Resultados:

| Tipo | Permissão resultante |
|---|---:|
| Arquivo | 600 |
| Diretório | 700 |

Essa configuração restringe o acesso ao proprietário.

É útil quando queremos criar arquivos e diretórios privados.

## 6. Comparando máscaras comuns

| UMASK | Arquivos | Diretórios | Característica |
|---|---:|---:|---|
| `000` | 666 | 777 | Permissões mais abertas. |
| `002` | 664 | 775 | Grupo pode colaborar. |
| `022` | 644 | 755 | Configuração comum. |
| `027` | 640 | 750 | Restringe acesso de outros usuários. |
| `077` | 600 | 700 | Acesso somente ao proprietário. |

A escolha da máscara depende da política de segurança e da necessidade de compartilhamento de arquivos.

## 7. Visualizando o UMASK em formato simbólico

Utilize:

```bash
umask -S
```

Exemplo:

```text
u=rwx,g=rx,o=rx
```

Essa saída mostra as permissões efetivas de referência para criação de diretórios.

Para alterar a máscara em formato numérico:

```bash
umask 027
```

Depois, consulte novamente:

```bash
umask
```

## 8. O UMASK é permanente?

Uma alteração realizada com:

```bash
umask 027
```

normalmente permanece apenas durante a sessão atual do shell e seus processos filhos.

Ao abrir outra sessão, a configuração poderá voltar ao valor definido pelos arquivos de inicialização do ambiente.

Para configurar uma máscara padrão para o usuário, é possível adicionar o comando ao arquivo:

```bash
~/.profile
```

Exemplo:

```bash
umask 027
```

Após salvar, faça logout e login novamente para carregar a configuração.

**Importante:** diferentes ambientes, serviços e shells podem utilizar arquivos de inicialização distintos. O `umask` configurado em uma sessão de terminal não deve ser presumido como configuração global do servidor.

## 9. Laboratório prático

Vamos observar o funcionamento do `umask` criando arquivos e diretórios em um ambiente de testes.

### Etapa 1 — Criando um diretório de laboratório

```bash
mkdir laboratorio-umask
```

Entre no diretório:

```bash
cd laboratorio-umask
```

### Etapa 2 — Consultando a máscara atual

```bash
umask
```

Anote o valor apresentado.

### Etapa 3 — Criando um arquivo e um diretório

```bash
touch arquivo1.txt
mkdir diretorio1
```

### Etapa 4 — Verificando as permissões

```bash
ls -l
```

Observe as permissões do arquivo e do diretório.

### Etapa 5 — Alterando a máscara

```bash
umask 027
```

### Etapa 6 — Criando novos itens

```bash
touch arquivo2.txt
mkdir diretorio2
```

### Etapa 7 — Comparando os resultados

```bash
ls -l
```

Compare as permissões de `arquivo1.txt` e `arquivo2.txt`, assim como as de `diretorio1` e `diretorio2`.

Você deverá observar a diferença entre os itens criados antes e depois da alteração da máscara.

## 10. Exercícios

**1. Qual é a função principal do comando `umask`?**

- A) Alterar o proprietário de arquivos.
- B) Definir quais permissões serão removidas na criação de arquivos e diretórios.
- C) Excluir permissões de usuários existentes.
- D) Alterar grupos do sistema.

**2. Qual é a máscara que normalmente produz arquivos com permissão 644 e diretórios com permissão 755?**

- A) `077`
- B) `002`
- C) `022`
- D) `027`

**3. Qual é o resultado normal de criação de um arquivo com `umask 077`?**

- A) 777
- B) 755
- C) 644
- D) 600

**4. Qual comando apresenta a máscara em formato simbólico?**

- A) `umask -S`
- B) `umask -R`
- C) `chmod -S`
- D) `chown -S`

**5. Qual é a permissão-base utilizada pelo Linux para novos diretórios?**

- A) 644
- B) 666
- C) 755
- D) 777

## 11. Resumo

O comando `umask` controla as permissões que serão removidas automaticamente durante a criação de arquivos e diretórios.

Principais comandos:

| Comando | Finalidade |
|---|---|
| `umask` | Consulta a máscara atual. |
| `umask -S` | Exibe a máscara em formato simbólico. |
| `umask 022` | Define a máscara como 022. |
| `umask 027` | Define a máscara como 027. |
| `umask 077` | Define uma máscara mais restritiva. |

### Relação entre CHMOD, CHOWN e UMASK

| Comando | Responsabilidade |
|---|---|
| `chmod` | Modifica permissões de arquivos e diretórios. |
| `chown` | Modifica proprietário e grupo. |
| `umask` | Controla permissões padrão na criação de novos itens. |

**Dica:** compreender o `umask` é fundamental para evitar exposição desnecessária de arquivos e melhorar a segurança de servidores Linux.