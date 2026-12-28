# Comando `ip` — Administração de redes no Linux

## 1. O que é o comando ip?

O comando `ip` é uma ferramenta utilizada para consultar e administrar configurações de rede em sistemas Linux.

Ele faz parte do pacote `iproute2`, presente nas principais distribuições Linux modernas.

Com ele, é possível visualizar interfaces de rede, consultar endereços IP, verificar rotas, administrar conexões e diagnosticar problemas de comunicação.

O comando `ip` substituiu diversas funcionalidades antigas da ferramenta `ifconfig`, que atualmente é considerada obsoleta em muitas distribuições.

## 2. Para que serve o comando ip?

O comando `ip` permite:

- Consultar endereços IPv4 e IPv6.
- Visualizar interfaces de rede.
- Ativar e desativar interfaces.
- Consultar tabelas de roteamento.
- Adicionar e remover endereços IP.
- Consultar dispositivos vizinhos na rede.
- Adicionar e remover rotas.
- Diagnosticar problemas de conectividade.

## 3. Sintaxe básica

```bash
ip [opções] objeto comando
```

Os principais objetos são:

| Objeto | Finalidade |
|---|---|
| `addr` | Administração de endereços IP. |
| `link` | Administração de interfaces de rede. |
| `route` | Administração de rotas. |
| `neigh` | Consulta de dispositivos vizinhos. |
| `rule` | Administração de regras de roteamento. |

## 4. Consultar interfaces e endereços IP

### 4.1 Listar endereços IP

```bash
ip addr
```

Também pode ser utilizado:

```bash
ip address show
```

Exibe as interfaces de rede e seus endereços IPv4 e IPv6.

Exemplo simplificado de saída:

```text
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP>
    link/ether 00:0c:29:ab:cd:ef
    inet 192.168.1.100/24
    inet6 fe80::20c:29ff:feab:cdef/64
```

Entendendo as informações:

| Informação | Significado |
|---|---|
| `ens33` | Nome da interface de rede. |
| `UP` | Interface administrativamente ativada. |
| `LOWER_UP` | Camada física ou de enlace está operacional. |
| `link/ether` | Endereço MAC. |
| `inet` | Endereço IPv4. |
| `inet6` | Endereço IPv6. |
| `/24` | Prefixo da rede, equivalente à máscara 255.255.255.0. |

### 4.2 Consultar somente endereços IPv4

```bash
ip -4 addr
```

Exibe apenas os endereços IPv4.

### 4.3 Consultar somente endereços IPv6

```bash
ip -6 addr
```

Exibe apenas os endereços IPv6.

### 4.4 Consultar uma interface específica

```bash
ip addr show ens33
```

Substitua `ens33` pelo nome da interface existente no seu servidor.

## 5. Administrar interfaces de rede

O objeto `link` permite consultar e modificar o estado das interfaces.

### 5.1 Listar interfaces

```bash
ip link
```

Exibe as interfaces de rede disponíveis no sistema.

### 5.2 Ativar uma interface

```bash
sudo ip link set ens33 up
```

Ativa administrativamente a interface informada.

### 5.3 Desativar uma interface

```bash
sudo ip link set ens33 down
```

Desativa administrativamente a interface.

**Atenção:** desativar a interface utilizada para acessar um servidor remotamente pode interromper sua conexão SSH. Execute alterações desse tipo somente quando houver acesso alternativo ou procedimento de recuperação.

### 5.4 Consultar o estado de uma interface

```bash
ip link show ens33
```

Permite verificar o estado e as características da interface.

## 6. Administrar endereços IP

O objeto `addr` permite adicionar e remover endereços IP das interfaces.

### 6.1 Adicionar um endereço IPv4

```bash
sudo ip addr add 192.168.1.150/24 dev ens33
```

Adiciona o endereço `192.168.1.150` com prefixo `/24` à interface `ens33`.

### 6.2 Remover um endereço IP

```bash
sudo ip addr del 192.168.1.150/24 dev ens33
```

Remove o endereço informado da interface.

### 6.3 Consultar os endereços configurados

```bash
ip addr show
```

Permite confirmar os endereços associados às interfaces.

**Importante:** alterações feitas diretamente com `ip addr` são temporárias. Elas normalmente não permanecem após uma reinicialização do sistema ou uma reconfiguração da rede.

No Ubuntu Server, configurações persistentes geralmente são administradas pelo Netplan.

## 7. Consultar e administrar rotas

O objeto `route` permite visualizar e modificar a tabela de roteamento do sistema.

A tabela de rotas determina por onde os pacotes de rede devem ser encaminhados.

### 7.1 Consultar a tabela de rotas

```bash
ip route
```

Exemplo de saída:

```text
default via 192.168.1.1 dev ens33
192.168.1.0/24 dev ens33 proto kernel scope link src 192.168.1.100
```

Entendendo as informações:

| Informação | Significado |
|---|---|
| `default` | Rota padrão. |
| `via` | Próximo salto ou gateway. |
| `192.168.1.1` | Endereço do gateway. |
| `dev ens33` | Interface utilizada. |
| `192.168.1.0/24` | Rede diretamente conectada. |
| `src` | Endereço IP de origem preferencial. |

### 7.2 Consultar a rota utilizada para um destino

```bash
ip route get 8.8.8.8
```

Mostra como o sistema encaminharia um pacote destinado ao endereço informado.

### 7.3 Adicionar uma rota

```bash
sudo ip route add 10.10.10.0/24 via 192.168.1.1
```

Adiciona uma rota para a rede `10.10.10.0/24`, utilizando `192.168.1.1` como gateway.

O gateway precisa ser alcançável por uma interface adequada.

### 7.4 Remover uma rota

```bash
sudo ip route del 10.10.10.0/24
```

Remove a rota correspondente à rede informada.

**Atenção:** alterações de roteamento podem interromper a comunicação com outras redes. Verifique cuidadosamente o gateway e a interface antes de executar modificações.

## 8. Consultar dispositivos vizinhos

O objeto `neigh` permite consultar informações sobre dispositivos conhecidos na rede local.

Essas informações são utilizadas principalmente para relacionar endereços IP e endereços MAC por meio do protocolo ARP no IPv4 e mecanismos equivalentes no IPv6.

### 8.1 Consultar a tabela de vizinhos

```bash
ip neigh
```

Exemplo simplificado:

```text
192.168.1.1 dev ens33 lladdr 00:11:22:33:44:55 REACHABLE
```

Entendendo as informações:

| Informação | Significado |
|---|---|
| `192.168.1.1` | Endereço IP do dispositivo vizinho. |
| `dev ens33` | Interface utilizada. |
| `lladdr` | Endereço da camada de enlace, normalmente MAC. |
| `REACHABLE` | Vizinho considerado alcançável. |

### 8.2 Consultar vizinhos de uma interface

```bash
ip neigh show dev ens33
```

Exibe os dispositivos conhecidos por meio da interface informada.

### 8.3 Remover uma entrada da tabela

```bash
sudo ip neigh del 192.168.1.1 dev ens33
```

Remove a entrada correspondente. O sistema poderá recriá-la quando houver nova comunicação com o dispositivo.

## 9. Diagnóstico de rede utilizando ip

O comando `ip` é bastante útil na investigação de problemas de conectividade.

### Exemplo 1 — Verificar se a interface está ativa

```bash
ip link show
```

Observe se a interface está administrativamente ativada e se apresenta `LOWER_UP`.

### Exemplo 2 — Verificar se existe endereço IP

```bash
ip -4 addr show
```

Confirme se a interface recebeu um endereço IPv4 válido para a rede.

### Exemplo 3 — Verificar o gateway

```bash
ip route
```

Confirme se existe uma rota padrão (`default`) e se o gateway está correto.

### Exemplo 4 — Verificar a rota até um destino

```bash
ip route get 8.8.8.8
```

Permite identificar a interface e o próximo salto que seriam utilizados.

### Exemplo 5 — Consultar vizinhos da rede

```bash
ip neigh
```

Ajuda a identificar problemas de resolução de endereços na rede local.

**Observação:** o comando `ip` permite analisar a configuração local da rede, mas não confirma sozinho que um destino remoto está respondendo. Para testar conectividade, também podem ser utilizados `ping`, `traceroute` e outras ferramentas.

## 10. Laboratório prático

### Objetivo

Aprender a consultar interfaces, endereços IP, rotas e dispositivos vizinhos em um servidor Ubuntu.

### Etapa 1 — Identificar as interfaces

```bash
ip link
```

Anote o nome da interface de rede principal.

### Etapa 2 — Consultar endereços IP

```bash
ip addr
```

Identifique:

- Nome da interface.
- Endereço IPv4.
- Endereço IPv6, caso exista.
- Endereço MAC.

### Etapa 3 — Consultar a tabela de rotas

```bash
ip route
```

Identifique a rota padrão e o gateway utilizado.

### Etapa 4 — Consultar a rota até um destino

```bash
ip route get 8.8.8.8
```

Observe a interface e o endereço de origem selecionados.

### Etapa 5 — Consultar dispositivos vizinhos

```bash
ip neigh
```

Observe os endereços IP e MAC conhecidos pelo sistema.

### Etapa 6 — Consultar somente IPv4

```bash
ip -4 addr
```

Compare a saída com o comando `ip addr`.

### Etapa 7 — Testar conectividade

```bash
ping -c 4 8.8.8.8
```

Envia quatro solicitações ICMP para verificar a comunicação com o destino.

O teste depende da conectividade da rede e de eventuais regras de firewall.

## 11. Diferença entre ip e ifconfig

| Característica | ip | ifconfig |
|---|---|---|
| Consultar interfaces | Sim | Sim |
| Consultar endereços IP | Sim | Sim |
| Administrar interfaces | Sim | Sim |
| Consultar rotas | Sim | Não é sua função principal |
| Consultar vizinhos | Sim | Não |
| Ferramenta moderna | Sim | Legada |
| Pacote | iproute2 | net-tools |

O comando `ip` é a ferramenta recomendada para administração moderna de redes Linux.

## 12. Exercícios

1. Qual é a finalidade do comando `ip`?
2. Qual objeto permite consultar endereços IP?
3. Como listar todas as interfaces de rede?
4. Qual comando permite visualizar a tabela de roteamento?
5. Como consultar somente endereços IPv4?
6. Qual comando permite ativar uma interface?
7. Qual é a finalidade do objeto `neigh`?
8. Qual comando permite consultar a rota utilizada até um destino?
9. Qual é a diferença entre `ip` e `ifconfig`?
10. Por que alterações realizadas diretamente com `ip addr` normalmente não são permanentes?

## 13. Resumo dos principais comandos

| Comando | Finalidade |
|---|---|
| `ip addr` | Consultar endereços IP. |
| `ip -4 addr` | Consultar endereços IPv4. |
| `ip -6 addr` | Consultar endereços IPv6. |
| `ip link` | Listar interfaces. |
| `ip link show ens33` | Consultar uma interface. |
| `ip link set ens33 up` | Ativar uma interface. |
| `ip link set ens33 down` | Desativar uma interface. |
| `ip route` | Consultar rotas. |
| `ip route get 8.8.8.8` | Consultar a rota até um destino. |
| `ip neigh` | Consultar dispositivos vizinhos. |
| `ip addr add` | Adicionar um endereço IP. |
| `ip route add` | Adicionar uma rota. |

---

**Conclusão**

O comando `ip` é uma das ferramentas fundamentais para administração de redes em servidores Linux.

Com ele, profissionais de infraestrutura podem consultar endereços, verificar interfaces, analisar rotas e investigar problemas de comunicação.

Seu domínio é especialmente importante para quem trabalha com administração de servidores, redes, cloud computing e ambientes de infraestrutura.