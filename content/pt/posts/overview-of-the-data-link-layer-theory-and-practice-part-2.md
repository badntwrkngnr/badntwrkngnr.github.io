---
title: "Visão Geral da Camada de Enlace: Teoria e Prática (Parte 2)"
slug: overview-of-the-data-link-layer-theory-and-practice-part-2
date: 2026-05-23
translationKey: overview-of-the-data-link-layer-theory-and-practice-part-2
categories:
  - networking
  - data-link layer
math: true
draft: true
created: 2026-06-15T19:14
updated: 2026-12-17T16:01
---

## Introdução

Fala rapaziada, firmeza total? Seguinte, agora que vimos o básico da teoria, vamos começar a praticar e ver a camada de enlace funcionando, a princípio a ideia é bem simples, será um único conteúdo abordando os principais assuntos relacionados à Ethernet, LAN e Spanning-Tree, fique à vontade para ler e praticar com o lab disponibilizado. Por uma preferência pessoal, utilizei o PNETLAB, mas o lab é compatível com o EVE-NG.

![Topologia do laboratório](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/00-topology.png)

## Antes de começarmos, precisamos falar sobre o Switch

O switch, ou comutador (em tradução livre), na teoria é um dispositivo que opera na camada 2, conforme você vai ver em muitas literaturas, mas eu não levo isso como uma verdade absoluta, eu prefiro seguir a linha de que o switch é um dispositivo que possui diversas capacidades e desempenha diversas funções, uma delas é fazer o encaminhamento de quadros, portanto essa função está localizada na camada 2.

Esse dispositivo, quando executando as funções previstas na camada 2, encaminha os quadros baseado no endereço MAC de destino e somente isso, portanto, o switch não faz o encaminhamento baseado em endereçamento IP.

> Uma coisa que passou batida e eu quase ia me esquecendo, é que a camada 2 (camada de enlace) se refere a um enlace, por mais óbvio que seja, acho importante falar que o encaminhamento de quadros tem escopo local, dentro da mesma LAN, rede ou VLAN, nesse momento não vamos falar dos tipos de virtualização para a camada 2, mas saiba que existem algumas formas de "enganar" os equipamentos, mas esse é um assunto para o Vinícius do futuro tratar.

Prosseguindo, ao preparar um quadro para realizar o envio, o dispositivo observa a sua tabela MAC para verificar se conhece o endereço MAC de destino para determinado endereço IP, se ele não conhecer, vai precisar utilizar o protocolo ARP para descobrir o endereço MAC de destino, o ARP é um protocolo auxiliar do protocolo IP.

### Protocolo ARP

A intenção é ser breve, para mais detalhes, consulte a [RFC 826](https://datatracker.ietf.org/doc/html/rfc826), falando de forma bem resumida, esse protocolo auxilia no funcionamento do protocolo IP. Para encaminharmos um quadro em uma rede local, os dispositivos devem conhecer o endereço físico dos equipamentos de destino, mas nem sempre temos essa informação, geralmente possuímos o endereço IP e é aqui que o *ARP* (Address Resolution Protocol) entra em ação.

Antes que eu me esqueça, é importante dar contexto e falarmos sobre as formas de envio dos quadros:

- Unicast: O quadro é enviado a um único destino, quando o dispositivo conhece o endereço do destino
- Multicast: O quadro é enviado a um grupo, vamos ver o seu funcionamento ao falar de alguns protocolos de roteamento em um futuro próximo
- Broadcast: O quadro é enviado para todas as interfaces, exceto a que o quadro foi recebido
  - *Unknown Unicast*: Na prática, o funcionamento é idêntico ao broadcast, mas é o nome técnico do quadro que o ARP envia para descobrir o endereço físico, através do seu endereço IP

Para entendermos melhor o funcionamento do ARP, vamos imaginar que estamos no primeiro dia de aula e que ninguém se conhece, o professor possui uma lista com os nomes dos alunos, mas ainda não os conhece e nem sabe em que lugar estão sentados.

Nesse exemplo, a sala de aula é a LAN, o professor e os alunos são dispositivos.

Partindo do ponto de vista do professor, vamos explicar o funcionamento do protocolo ARP:

1. O professor ao realizar a chamada, diz o nome do aluno, Pedro, para toda a sala de aula (ARP Request - Unknown Unicast)
2. A mensagem chega a todos os alunos presentes na sala de aula, correto? Então, os alunos ignoram a mensagem, exceto um... (Os quadros são descartados pelos dispositivos que não possuem o endereço IP contigo no ARP Request)
3. Pedro responde, com isso o professor sabe quem é e onde ele está (ARP Reply - Unicast)

![Funcionamento do protocolo ARP](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/01-arp-protocol.png)

#### ARP Gratuito

Não poderia deixar de falar do ARP gratuito, é um mecanismo básico e fundamental para evitar a duplicação de endereços IP, ao conectar um dispositivo na rede, ele envia automaticamente um ARP Request para saber se o seu endereço IP está ocupado. Simples assim.

## Finalmente chegou a parte prática

Vamos relembrar a topologia apresentada no início, digamos que o PC1 precisa se comunicar com o PC2.

Para o nosso entendimento de como os quadros são encaminhados, vamos realizar um teste simples de ping, perceba que o protocolo ARP vai entrar em ação para descobrir o endereço físico do PC2, o quadro chega na porta e1/3 do SWT-ACC1 com a seguinte estrutura.

![PC1 preparando quadro para envio ao PC2](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/02-pc1-wants-to-send-a-msg-to-pc2.png)

Depois do ARP Request passar pela LAN e encontrar o destino, ele vai retornar com o endereço físico para o dispositivo que originou a solicitação, simples assim, poderia ser, mas não era para ser, abaixo vamos entender melhor, firmeza?

![Quadro ARP Request em broadcast](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/03-arp-request.png)

![Quadro ARP Reply em unicast](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/04-arp-reply.png)

Vamos entender como que o ARP trafega na LAN, primeiro de tudo, eu sei que escolhi uma topologia complexa demais para explicar o que vai acontecer, peço que me deixe saber se eu deveria ter simplificado mais para explicar os conceitos. Quando você envia o pacote pela rede, ao ser encapsulado, o dispositivo de origem vai inserir o endereço MAC (FF:FF:FF:FF:FF:FF), ou seja, como ele não sabe o MAC, ele usa esse endereço especial para descobrir o endereço MAC do dispositivo (ARP Request).
Observe que o quadro contendo o ARP Request entra na interface e1/3 do SWT-ACC1, certo?
O SWT-ACC1 vai fazer a sua parte, lembra? Vai encaminhar o quadro para todas as portas, exceto a que recebeu.

> Os outros equipamentos vão repetir exatamente o mesmo comportamento.

Bom, falamos sobre os frames de broadcast e unknown unicast, mas você já parou para pensar que na nossa topologia eles podem vagar eternamente? Temos inúmeros caminhos redundantes, cada switch vai receber uma cópia e reencaminhar o frame novamente por todas as outras portas infinitamente... Amigos, esse negócio se chama loop de camada 2! Ao contrário do cabeçalho IPv4 que possui o campo **Time-To-Live (TTL)** ou do IPv6 com seu **Hop Limit**, **o cabeçalho Ethernet (IEEE 802.3) NÃO possui TTL!** 

Sem um mecanismo de descarte para os quadros que circulam em caminhos redundantes, as cópias se multiplicam exponencialmente em milissegundos. Esse fenômeno gera uma tempestade de broadcast (*broadcast storm*) e instabilidade violenta na tabela CAM (*MAC table thrashing*), saturando a CPU e os buffers dos switches até o travamento total da rede local.

![Tempestade de broadcast e necessidade do STP](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/05-arp-stp-need.gif)

Mas afinal, como resolver esse problema mantendo os links redundantes para alta disponibilidade?
Para isso foi desenvolvido um protocolo de rede chamado Spanning-Tree Protocol (STP) e o que ele faz? Indo direto ao ponto:

> O STP bloqueia um ou mais caminhos redundantes, criando assim, uma topologia lógica estritamente livre de loops.

O mais legal de tudo é que o cenário catastrófico que eu mencionei é evitado na prática porque o Spanning Tree vem habilitado por padrão em switches corporativos! Mas como ficou a nossa LAN depois que o STP estabilizou?

Vamos aplicar o comando abaixo em todos os switches, analisar as saídas e verificar quais portas foram bloqueadas:

```cisco
show spanning-tree
```

### Vamos analisar a topologia por partes

Primeiro de tudo, vamos analisar as portas do equipamento SWT-CORE1:

![Saída do show spanning-tree no SWT-CORE1 - Parte 1](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/06-show-stp-1.png)

![Saída do show spanning-tree no SWT-CORE1 - Parte 2](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/07-show-stp-1.png)

Agora, vamos analisar o switch SWT-CORE2:

![Saída do show spanning-tree no SWT-CORE2 - Parte 1](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/06-show-stp-2.png)

![Saída do show spanning-tree no SWT-CORE2 - Parte 2](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/07-show-stp-2.png)

SWT-DIST1:

![Saída do show spanning-tree no SWT-DIST1 - Parte 1](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/06-show-stp-3.png)

![Saída do show spanning-tree no SWT-DIST1 - Parte 2](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/07-show-stp-3.png)

SWT-DIST2:

![Saída do show spanning-tree no SWT-DIST2 - Parte 1](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/06-show-stp-4.png)

![Saída do show spanning-tree no SWT-DIST2 - Parte 2](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/07-show-stp-4.png)

SWT-ACC1:

![Saída do show spanning-tree no SWT-ACC1 - Parte 1](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/06-show-stp-5.png)

![Saída do show spanning-tree no SWT-ACC1 - Parte 2](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/07-show-stp-5.png)

Finalmente, vamos analisar o último equipamento, o SWT-ACC2:

![Saída do show spanning-tree no SWT-ACC2 - Parte 1](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/06-show-stp-6.png)

![Saída do show spanning-tree no SWT-ACC2 - Parte 2](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/07-show-stp-6.png)

Estado da rede após o STP estabilizar:

![Estado da rede sem loops com Root Bridge padrão](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/08-loop-free-topology-1.png)

Vamos fazer uma pequena reflexão agora: geralmente os switches utilizados na camada de CORE são os que possuem maior capacidade de comutação e largura de banda, certo? Porém, na nossa topologia inicial com configurações padrão, o switch eleito como *Root Bridge* foi o `SWT-DIST1`. Mas o que é o switch root e por que isso aconteceu!?

![Configuração de prioridade do Spanning Tree no Core](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/09-stp-tunning-1.png)

Vamos ajustar explicitamente as prioridades para garantir o Core como raiz da topologia:

SWT-CORE1:

```cisco
enable
configure terminal
spanning-tree vlan 1 priority 0
end
write
```

SWT-CORE2:

```cisco
enable
configure terminal
spanning-tree vlan 1 priority 4096
end
write
```

```cisco
show spanning-tree
```

![Verificação do show spanning-tree após ajuste](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/09-stp-tunning-2.png)

![Topologia final livre de loops com Root Bridge otimizado](../../../static/assets/images/networking/overview-of-the-data-link-layer-theory-and-practice/10-loop-free-topology-2.png)

Perceba a diferença drástica na topologia! Antes do nosso ajuste, o `SWT-DIST1` assumiu o papel de Root Bridge por puro acidente estatístico: ele possuía o menor endereço MAC de chassi entre todos os switches da rede, já que todos estavam operando com a prioridade padrão de `32768`. Isso gerava um fluxo de tráfego completamente assimétrico e ineficiente, obrigando o tráfego do núcleo da rede (Core) a descer desnecessariamente para a camada de distribuição para ser encaminhado.

Ao configurarmos explicitamente o `SWT-CORE1` com prioridade `0` e o `SWT-CORE2` com prioridade `4096`, garantimos que o coração do tráfego corporativo seja o ponto central da árvore lógica do Spanning Tree. Se o Core 1 falhar fisicamente, o Core 2 assume o controle de forma determinística e previsível.

Mas vamos dar um passo atrás e entender a matemática e a mecânica por trás dessa eleição.

## Desvendando o Bridge ID e a Regra dos Múltiplos de 4096

Você já reparou que não podemos escolher qualquer número, como `1` ou `100`, para a prioridade do STP? No Cisco IOS, se você tentar digitar `spanning-tree vlan 1 priority 100`, o switch rejeitará o comando informando que os valores válidos são apenas incrementos estritos de 4096. Mas por que exatamente 4096?

No padrão original do STP (**IEEE 802.1D**), o Bridge ID possuía 8 bytes (64 bits), compostos por:

- **Bridge Priority:** 2 bytes (16 bits), variando de 0 a 65535.
- **Base MAC Address:** 6 bytes (48 bits).

No entanto, com a evolução das redes locais e o advento do **PVST+** (onde cada VLAN roda uma instância isolada de Spanning Tree), surgiu um problema: se cada VLAN exigisse um endereço MAC físico diferente para formar o seu Bridge ID, os fabricantes precisariam queimar blocos gigantescos de MACs por switch.

Para resolver isso, o padrão **IEEE 802.1t** introduziu o conceito de **Extended System ID**, redividindo os 16 bits do campo de prioridade:

1. **Bridge Priority (4 bits mais significativos):** Define a prioridade configurável.
2. **Extended System ID / VLAN ID (12 bits restantes):** Carrega o identificador numérico da VLAN ($2^{12} = 4096$ identificadores possíveis, de 1 a 4094).
3. **Base MAC Address (48 bits):** O endereço físico de hardware.

Como restaram apenas **4 bits** configuráveis para a prioridade, o bit menos significativo desse bloco de 4 bits ocupa a posição correspondente a $2^{12} = 4096$. É exatamente por essa razão de aritmética binária que as prioridades válidas caminham em saltos de 4096 em 4096:
$$0, 4096, 8192, 12288, 16384, \dots, 32768 \text{ (default)}, \dots, 61440$$

Quando o switch gera e transmite uma BPDU para a VLAN 1, o campo de prioridade anunciado é a soma da prioridade configurada com o número da VLAN:
$$\text{Priority Anunciada} = \text{Base Priority} + \text{VLAN ID}$$

No nosso `SWT-CORE1`, com prioridade base `0` na VLAN 1, ele anuncia `1` (`0 + 1`). No `SWT-CORE2`, com prioridade base `4096`, ele anuncia `4097` (`4096 + 1`).

## O Algoritmo de Eleição: Como as Portas São Bloqueadas?

Para construir a topologia lógica livre de loops, o Spanning Tree executa um processo de eleição contínuo baseado em 4 critérios de desempate ordenados, buscando rigorosamente o **menor valor numérico**:

1. **Menor Root Bridge ID:** O switch que possui o menor Bridge ID (Priority + MAC) se torna a raiz da topologia (**Root Bridge**).
2. **Menor Root Path Cost (RPC):** Cada switch não-root calcula o custo acumulado de largura de banda dos links para alcançar o Root Bridge. A porta com o menor custo se torna a **Root Port (RP)**.
3. **Menor Sender Bridge ID:** Se múltiplos caminhos oferecem o mesmo custo até o Root, o switch avalia o Bridge ID do vizinho que está enviando a BPDU (*Sender BID*) e escolhe o menor.
4. **Menor Sender Port ID:** Se há múltiplos links conectados ao mesmíssimo vizinho (por exemplo, dois cabos físicos paralelos), vence a porta que tiver o menor Port ID no switch transmissor (definido por prioridade de porta + número da porta, ex: `Fa0/1` vence `Fa0/2`).

Com base nesses critérios, as interfaces assumem funções (*roles*) e estados:

- **Root Port (RP):** Existe exatamente uma por switch não-root; é a interface que oferece o melhor caminho em direção ao Root Bridge (opera em estado de **Forwarding**).
- **Designated Port (DP):** Existe exatamente uma por segmento de rede/enlace; é a porta responsável por encaminhar o tráfego naquele segmento (todas as portas ativas do Root Bridge são Designated e operam em **Forwarding**).
- **Non-Designated / Alternate Port:** Portas redundantes que perderam a eleição de RP e DP; são colocadas em estado de **Blocking** (descartam qualquer tráfego de dados do usuário, mas continuam escutando BPDUs para detectar possíveis falhas na topologia).

---

## Por que o STP Clássico é Lento? A Chegada do RSTP (802.1w)

No STP clássico (IEEE 802.1D), quando uma porta precisa sair do estado de bloqueio para o de encaminhamento, ela não faz essa transição instantaneamente. Para evitar loops transitórios enquanto as BPDUs ainda estão se propagando pela rede, a porta passa por temporizadores fixos:

- **Blocking $\to$ Listening (15 segundos):** Escuta e processa BPDUs para reavaliar a topologia sem aprender MACs nem encaminhar frames.
- **Listening $\to$ Learning (15 segundos):** Passa a aprender endereços MAC inserindo-os na tabela CAM a partir dos frames que chegam, mas ainda sem encaminhar dados.
- **Learning $\to$ Forwarding:** Finalmente começa a comutar dados de usuários.

Isso significa uma interrupção total de **30 a 50 segundos** para qualquer recuperação de falha (se somarmos o tempo de expiração de *Max Age* de 20s em falhas indiretas)! Em ambientes corporativos modernos com tráfego sensível a atraso (como chamadas de voz sobre IP e sessões bancárias/TCP), uma indisponibilidade de 50 segundos é inaceitável.

Por isso, a indústria adotou o **Rapid Spanning Tree Protocol (IEEE 802.1w / Rapid PVST+)**:

1. **Estados simplificados:** O RSTP condensa os estados de Blocking, Listening e Disabled em um único estado: **Discarding**. Os estados finais são apenas **Discarding**, **Learning** e **Forwarding**.
2. **Novos papéis de porta:** Introduz a **Alternate Port** (backup imediato da Root Port caso ela caia) e a **Backup Port** (backup de uma Designated Port no mesmo segmento).
3. **Mecanismo de Proposal/Agreement:** Em links ponto a ponto full-duplex, os switches não dependem de temporizadores passivos. Eles executam um aperto de mão (*handshake*) ativo em nível de milissegundos, colocando as novas portas em Forwarding quase instantaneamente.

> **Cuidado com a Armadilha do Duplex:** O RSTP só consegue realizar a convergência rápida se reconhecer o enlace como `P2p` (Point-to-Point), o que exige operação em **Full-Duplex**. Se ocorrer uma falha de autonegociação ou o link for forçado para Half-Duplex, o switch assume que está conectado a um meio compartilhado com colisões (`Shared`), desativa o *Proposal/Agreement* e volta a operar com os temporizadores lentos do 802.1D!

---

## O Arsenal de Proteção da Camada 2

Deixar o Spanning Tree funcionando apenas com suas configurações de fábrica é um risco real de engenharia. Um colaborador desavisado que conecte um switch não gerenciado ou um roteador Wi-Fi doméstico em uma tomada de parede sob a mesa pode gerar um loop acidental ou até mesmo roubar a função de Root Bridge da rede corporativa.

Para blindar o ambiente de campus e data center, aplicamos três mecanismos fundamentais:

### 1. PortFast + BPDU Guard (Proteção de Borda)

- **PortFast:** Faz com que interfaces conectadas a dispositivos finais (computadores, servidores, impressoras) entrem imediatamente no estado de *Forwarding*, ignorando o atraso de 30 segundos do Listening/Learning. No entanto, é crucial lembrar: **o PortFast NÃO impede a porta de enviar ou receber BPDUs!**
- **BPDU Guard:** Opera em conjunto com o PortFast. Se qualquer BPDU for detectada na porta de borda, o switch desativa imediatamente a interface, colocando-a no estado de erro protegido (`err-disabled`). Isso impede que qualquer switch clandestino seja conectado à rede de acesso.

```cisco
! Habilitando nas portas de acesso de usuários:
interface range FastEthernet 0/1 - 24
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

### 2. Root Guard (Proteção de Topologia)

O Root Guard é aplicado nas interfaces downstream dos switches de Core e Distribuição que se conectam aos switches de Acesso. Se um switch na camada de acesso enviar uma BPDU superior (por exemplo, um equipamento mal configurado com prioridade 0), o switch pai ignora a tentativa de golpe e coloca a interface no estado `root-inconsistent`. O tráfego de dados é bloqueado na porta até que o equipamento pare de emitir a BPDU indevida, momento no qual a porta retorna automaticamente para Forwarding sem necessidade de intervenção do administrador.

```cisco
! Configurado nas interfaces dos switches de distribuição voltadas para o acesso:
interface GigabitEthernet 0/1
 spanning-tree guard root
```

### 3. UDLD (UniDirectional Link Detection)

Em cabeamentos de fibra óptica, cada link físico é formado por duas vias independentes: uma via de transmissão (TX) e uma de recepção (RX). Se a fibra de recepção do Switch B se romper, mas a de transmissão do Switch A permanecer ativa, o Switch B para de receber BPDUs do Switch A. Após o temporizador de *Max Age* expirar, o Switch B supõe que o Switch A morreu e transiciona sua interface bloqueada para Forwarding, enquanto o Switch A ainda está transmitindo dados. O resultado é um **loop unidirecional silencioso e catastrófico**.

O protocolo **UDLD** opera na camada 2 enviando mensagens periódicas de echo com informações do vizinho. No modo **Aggressive**, se os pacotes deixarem de ser ecoados e a falha de bidirecionalidade for detectada, o switch desliga imediatamente a porta (`err-disabled`), evitando a formação do loop.

## Conclusão e Próximos Passos

Neste segundo artigo da série, vimos na prática como a camada de enlace opera sob o capô:

- O papel fundamental do protocolo ARP e como a **ausência de um campo TTL no cabeçalho Ethernet** torna loops de camada 2 imediatamente letais para qualquer rede local;
- A mecânica do Spanning Tree para bloquear portas redundantes e desenhar uma topologia livre de loops;
- A importância de planejar o Root Bridge com prioridades determinísticas (compreendendo o papel do Extended System ID e dos múltiplos de 4096);
- A transição do STP clássico (802.1D) para o Rapid STP (802.1w) e as ferramentas de proteção indispensáveis (PortFast, BPDU Guard, Root Guard e UDLD).

No próximo artigo, daremos um passo além na arquitetura de switches: vamos abordar **VLANs e Troncos IEEE 802.1Q**, dissecando como o *shim header* de 4 bytes permite isolar domínios de broadcast, os perigos do tráfego não etiquetado na *Native VLAN* e a diferença essencial entre *Broadcast* e *Unknown Unicast Flooding*.

---

### Referências

- Cisco Systems. *Understanding and Configuring the Cisco UplinkFast Feature*. Cisco Support Documentation.
- Cisco Systems. *Spanning Tree Protocol Problems and Related Design Considerations*.
- Gustavo Kalau. *Material e Treinamentos de Spanning Tree Protocol (STP)*.
- Community Cisco. *Spanning Tree Protocolo (STP)*: https://community.cisco.com/t5/artigos-routing-switching/spanning-tree-protocolo-stp/ta-p/5209086
- How to Network. *EtherChannel e os seus métodos de load balancing*: https://www.howtonetwork.com.br/forum/switching/etherchannel-e-os-seus-metodos-de-load-balancing
- IEEE Std 802.1D-2004 / IEEE Std 802.1w / IEEE Std 802.1t.
- Plummer, David C. *RFC 826: An Ethernet Address Resolution Protocol*. IETF, 1982.
