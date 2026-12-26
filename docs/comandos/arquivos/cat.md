# Comando `cat` — Leitura e manipulação de arquivos Linux

**Nível:** Iniciante

## 1. O que é o comando cat?

O comando `cat` vem de *concatenate* (concatenar).

É utilizado para exibir o conteúdo de arquivos de texto e combinar o conteúdo de vários arquivos.

É um dos comandos mais utilizados no dia a dia de administradores Linux.

## 2. Para que serve?

O comando `cat` permite:

- Visualizar o conteúdo de arquivos.
- Concatenar arquivos.
- Criar arquivos simples.
- Copiar conteúdo para outro arquivo utilizando redirecionamento.
- Numerar linhas.
- Exibir arquivos de configuração.

## 3. Sintaxe básica

```bash
cat [opções] [arquivo]
```

## 4. Exemplos práticos

### 4.1 Visualizar um arquivo

```bash
cat arquivo.txt
```

Exibe todo o conteúdo do arquivo.

### 4.2 Visualizar vários arquivos

```bash
cat arquivo1.txt arquivo2.txt
```

Apresenta o conteúdo dos dois arquivos em sequência.

### 4.3 Numerar todas as linhas

```bash
cat -n arquivo.txt
```

Apresenta o conteúdo com numeração de linhas.

### 4.4 Numerar somente linhas não vazias

```bash
cat -b arquivo.txt
```

Numera apenas as linhas que possuem conteúdo.

### 4.5 Criar um arquivo simples

```bash
cat > exemplo.txt
```

Digite o conteúdo desejado e pressione `Ctrl + D` para finalizar a entrada.

**Atenção:** se `exemplo.txt` já existir, seu conteúdo será substituído.

### 4.6 Adicionar conteúdo ao final de um arquivo

```bash
cat >> exemplo.txt
```

Digite o novo conteúdo e pressione `Ctrl + D`.

Diferentemente de `>`, o operador `>>` acrescenta conteúdo sem apagar o que já existe.

### 4.7 Concatenar arquivos em um novo arquivo

```bash
cat arquivo1.txt arquivo2.txt > combinado.txt
```

O conteúdo dos dois arquivos será gravado em `combinado.txt`.

Se o arquivo de destino já existir, será sobrescrito.

### 4.8 Exibir caracteres especiais

```bash
cat -A arquivo.txt
```

Ajuda a identificar caracteres como tabulações e finais de linha.

## 5. Laboratório prático

Vamos criar dois arquivos para testar o comando.

### Etapa 1 — Criar o primeiro arquivo

```bash
echo "Aprendendo Linux Ubuntu Server" > arquivo1.txt
```

### Etapa 2 — Criar o segundo arquivo

```bash
echo "Estudando comandos Linux" > arquivo2.txt
```

### Etapa 3 — Visualizar o primeiro arquivo

```bash
cat arquivo1.txt
```

### Etapa 4 — Concatenar os arquivos

```bash
cat arquivo1.txt arquivo2.txt
```

### Etapa 5 — Criar um terceiro arquivo

```bash
cat arquivo1.txt arquivo2.txt > combinado.txt
```

### Etapa 6 — Conferir o resultado

```bash
cat combinado.txt
```

## 6. Utilização em servidores Linux

O comando `cat` é frequentemente utilizado para consultar arquivos de configuração.

Exemplo:

```bash
cat /etc/hostname
```

Apresenta o nome configurado para o servidor.

Outro exemplo:

```bash
cat /etc/os-release
```

Apresenta informações sobre a distribuição Linux instalada.

Para arquivos muito grandes, prefira ferramentas como `less`, pois o `cat` tenta apresentar todo o conteúdo de uma só vez.

## 7. Cuidados importantes

- O operador `>` sobrescreve o arquivo de destino.
- O operador `>>` acrescenta conteúdo ao final do arquivo.
- Evite utilizar redirecionamentos em arquivos importantes sem verificar o destino.
- Não altere arquivos de configuração do sistema sem conhecer seu conteúdo.
- O comando `cat` não é um editor de texto interativo.

## 8. Exercícios práticos

1. Crie um arquivo chamado `teste.txt`.
2. Adicione duas linhas de conteúdo.
3. Visualize o arquivo.
4. Numere as linhas utilizando `cat -n`.
5. Crie um segundo arquivo.
6. Concatene os dois arquivos.
7. Explique a diferença entre `>` e `>>`.

## 9. Resumo

O comando `cat` é uma ferramenta simples e muito útil para visualizar e combinar arquivos de texto.

É especialmente importante na administração Linux para consultar arquivos de configuração e analisar informações do sistema.

**Próximo tutorial:** comando `apt` — gerenciamento de pacotes no Ubuntu Server.

---

**Aprenda. Pratique. Evolua.**