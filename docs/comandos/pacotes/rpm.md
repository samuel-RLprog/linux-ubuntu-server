# Comando `rpm` — Gerenciamento de pacotes RPM

## 1. O que é o comando rpm?

O comando `rpm` (Red Hat Package Manager) é utilizado para consultar, instalar, atualizar, verificar e remover pacotes no formato RPM.

Esse formato é utilizado principalmente em distribuições Linux como:

- Red Hat Enterprise Linux (RHEL).
- Fedora.
- Rocky Linux.
- AlmaLinux.
- openSUSE (com ferramentas próprias de gerenciamento).

**Atenção para usuários Ubuntu:**

O Ubuntu utiliza pacotes no formato `.deb` e o gerenciador APT. Portanto, o `rpm` não é o gerenciador padrão dessa distribuição.

Neste tutorial, vamos conhecer o funcionamento do RPM e entender como consultar pacotes em ambientes compatíveis.

## 2. Para que serve o rpm?

Com o comando `rpm`, podemos:

- Consultar pacotes instalados.
- Identificar a versão de um pacote.
- Verificar quais arquivos pertencem a um pacote.
- Consultar informações de pacotes.
- Verificar a integridade dos arquivos instalados.
- Instalar e remover pacotes RPM em sistemas compatíveis.

## 3. Sintaxe básica

```bash
rpm [opções] [pacote]
```

As opções determinam a operação que será executada.

## 4. Principais parâmetros

| Parâmetro | Descrição |
|---|---|
| `-q` | Consulta informações de pacotes. |
| `-qa` | Lista todos os pacotes instalados. |
| `-qi` | Exibe informações de um pacote. |
| `-ql` | Lista arquivos pertencentes a um pacote. |
| `-qf` | Identifica o pacote proprietário de um arquivo. |
| `-qR` | Lista dependências de um pacote. |
| `-ivh` | Instala um pacote RPM. |
| `-Uvh` | Atualiza ou instala um pacote RPM. |
| `-e` | Remove um pacote. |
| `-V` | Verifica arquivos de um pacote instalado. |

## 5. Exemplos práticos

### 5.1 Consultar se um pacote está instalado

```bash
rpm -q bash
```

O comando consulta se o pacote `bash` está registrado na base de dados RPM.

### 5.2 Listar todos os pacotes instalados

```bash
rpm -qa
```

Exibe todos os pacotes registrados no sistema.

Para pesquisar um pacote específico:

```bash
rpm -qa | grep nginx
```

### 5.3 Consultar informações de um pacote

```bash
rpm -qi bash
```

Apresenta informações como nome, versão, arquitetura, descrição e data de instalação, quando disponíveis.

### 5.4 Listar os arquivos de um pacote

```bash
rpm -ql bash
```

Permite visualizar os arquivos associados ao pacote.

### 5.5 Descobrir qual pacote fornece um arquivo

```bash
rpm -qf /bin/bash
```

Identifica o pacote proprietário do arquivo informado.

### 5.6 Consultar dependências

```bash
rpm -qR bash
```

Lista as dependências declaradas pelo pacote.

### 5.7 Verificar a integridade de um pacote

```bash
rpm -V bash
```

Compara os arquivos instalados com as informações registradas na base RPM.

Se nenhum resultado for apresentado, normalmente significa que não foram encontradas diferenças nos arquivos verificados.

## 6. Instalação e atualização de pacotes RPM

Em distribuições compatíveis, os seguintes comandos são utilizados:

### Instalar um pacote

```bash
sudo rpm -ivh pacote.rpm
```

### Atualizar um pacote

```bash
sudo rpm -Uvh pacote.rpm
```

### Remover um pacote

```bash
sudo rpm -e nome-do-pacote
```

**Importante:** o comando `rpm` trabalha diretamente com pacotes e sua base de dados. Ele não resolve automaticamente dependências como os gerenciadores de alto nível, por exemplo `dnf`.

Por isso, em distribuições Fedora, RHEL e compatíveis, normalmente é preferível utilizar `dnf` para instalar e atualizar programas.

## 7. Como utilizar rpm no Ubuntu?

Como o Ubuntu utiliza pacotes `.deb`, o RPM não faz parte do gerenciamento normal de programas.

Caso queira conhecer as ferramentas RPM no Ubuntu, você pode instalar o utilitário:

```bash
sudo apt update
sudo apt install rpm
```

Depois, consulte a versão:

```bash
rpm --version
```

Você poderá utilizar comandos de consulta e inspeção do RPM.

**Atenção:** instalar o utilitário `rpm` no Ubuntu não transforma o sistema em uma distribuição compatível com RPM. Evite instalar pacotes `.rpm` diretamente no Ubuntu, pois isso pode provocar problemas de dependências e compatibilidade.

Para administrar programas no Ubuntu, continue utilizando:

```bash
sudo apt install nome-do-pacote
```

## 8. Laboratório prático

### Objetivo

Conhecer os comandos de consulta RPM e identificar suas funções.

### Etapa 1 — Verificar a instalação

```bash
rpm --version
```

Se o comando não estiver disponível, instale o utilitário conforme a seção anterior.

### Etapa 2 — Consultar um pacote

```bash
rpm -q bash
```

Observe se o pacote está registrado na base de dados RPM.

### Etapa 3 — Listar pacotes

```bash
rpm -qa | head
```

Exibe os primeiros resultados da consulta.

### Etapa 4 — Consultar informações

```bash
rpm -qi bash
```

Observe as informações retornadas, caso o pacote esteja registrado.

### Etapa 5 — Consultar arquivos

```bash
rpm -ql bash
```

Observe os caminhos associados ao pacote.

## 9. Exercícios

Teste seus conhecimentos:

1. Qual é a finalidade do comando `rpm`?
2. Qual distribuição Linux utiliza o formato RPM?
3. Qual opção permite listar todos os pacotes instalados?
4. Como consultar informações detalhadas de um pacote?
5. Qual comando permite descobrir a qual pacote pertence determinado arquivo?
6. Qual é a diferença entre `rpm` e `apt`?
7. Por que não é recomendado instalar diretamente pacotes RPM no Ubuntu?

## 10. Resumo

| Comando | Finalidade |
|---|---|
| `rpm -q bash` | Consultar um pacote. |
| `rpm -qa` | Listar pacotes instalados. |
| `rpm -qi bash` | Exibir informações. |
| `rpm -ql bash` | Listar arquivos. |
| `rpm -qf /bin/bash` | Identificar o pacote de um arquivo. |
| `rpm -qR bash` | Consultar dependências. |
| `rpm -V bash` | Verificar integridade. |
| `rpm --version` | Consultar versão da ferramenta. |

---

**Conclusão**

O comando `rpm` é uma ferramenta importante para administração de sistemas Linux que utilizam pacotes RPM.

Conhecer seus parâmetros permite consultar