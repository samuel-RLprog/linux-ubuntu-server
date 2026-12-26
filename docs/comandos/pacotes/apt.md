# Comando `apt` — Gerenciamento de pacotes no Ubuntu Server

**Nível:** Iniciante

## 1. O que é o comando apt?

O `apt` (Advanced Package Tool) é o gerenciador de pacotes utilizado no Ubuntu e em outras distribuições baseadas no Debian.

Ele permite instalar, atualizar, remover e pesquisar programas e bibliotecas no sistema operacional.

Por meio do APT, o administrador consegue gerenciar softwares diretamente pelo terminal.

## 2. Para que serve?

O comando `apt` permite:

- Atualizar a lista de pacotes disponíveis.
- Instalar programas.
- Atualizar pacotes instalados.
- Remover programas.
- Pesquisar pacotes.
- Consultar informações de pacotes.
- Corrigir dependências de instalação.

## 3. Sintaxe básica

```bash
sudo apt [opção] [pacote]
```

O `sudo` permite executar operações administrativas que exigem privilégios elevados.

## 4. Principais comandos

### 4.1 Atualizar a lista de pacotes

```bash
sudo apt update
```

Consulta os repositórios configurados e atualiza a lista local de pacotes disponíveis.

**Importante:** esse comando não atualiza automaticamente todos os programas instalados.

### 4.2 Atualizar os pacotes instalados

```bash
sudo apt upgrade
```

Instala atualizações disponíveis para os pacotes instalados, respeitando as regras de resolução de dependências do APT.

### 4.3 Instalar um programa

```bash
sudo apt install nginx
```

Instala o servidor web Nginx.

### 4.4 Remover um programa

```bash
sudo apt remove nginx
```

Remove o pacote, mas pode preservar arquivos de configuração.

### 4.5 Remover programa e configurações

```bash
sudo apt purge nginx
```

Remove o pacote e seus arquivos de configuração gerenciados pelo pacote.

### 4.6 Pesquisar um pacote

```bash
apt search nginx
```

Pesquisa pacotes disponíveis nos repositórios configurados.

### 4.7 Consultar informações de um pacote

```bash
apt show nginx
```

Apresenta informações sobre o pacote, como versão, descrição e dependências.

### 4.8 Verificar pacotes instalados

```bash
apt list --installed
```

Apresenta a lista de pacotes instalados.

### 4.9 Remover dependências não utilizadas

```bash
sudo apt autoremove
```

Remove pacotes instalados automaticamente que não são mais necessários como dependências.

Revise a lista apresentada antes de confirmar.

### 4.10 Verificar problemas de dependências

```bash
sudo apt --fix-broken install
```

Tenta corrigir dependências quebradas no sistema de pacotes.

## 5. Entendendo os repositórios

Os repositórios são servidores que disponibilizam pacotes de software para instalação.

O Ubuntu utiliza fontes de software configuradas no sistema para localizar os pacotes.

Para consultar informações sobre os repositórios configurados:

```bash
cat /etc/apt/sources.list
```

Nas versões recentes do Ubuntu, também podem existir arquivos de configuração no formato `.sources`:

```bash
ls /etc/apt/sources.list.d/
```

## 6. Laboratório