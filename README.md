<div align="center">
  <img src="./senac_logo.png" width="120" alt="Logo Centro Universitário Senac">
  <h1>Projeto Integrador: Análise, Diagnóstico e Monitoramento de Rede</h1>
  <p><strong>Centro Universitário Senac • Tecnologia em Segurança Cibernética</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Ferramenta-Wireshark-blue" alt="Wireshark">
  <img src="https://img.shields.io/badge/Dataset-ISCX--PCAP-orange" alt="ISCX PCAP">
</div>

---

## Resumo do Projeto

Este repositório contém a documentação técnica, os filtros de busca e a resolução analítica desenvolvida para o **Projeto Integrador**. O escopo do trabalho consistiu no diagnóstico profundo e monitoramento de tráfego de rede local a partir do arquivo de captura oficial **`ISCX-cap-12jun-1630-1635.pcap`**.

A investigação foi dividida em duas grandes fases (entregas), mapeando desde a estrutura básica de conexões de serviços essenciais até a perícia forense de ataques e volumetria de pacotes na suíte TCP/IP.

---

## 🐱‍💻 Escopo de Investigação

### 1ª Entrega: Mapeamento de Infraestrutura & Serviços Core
> Focada em identificar a topologia lógica, os servidores ativos e a engenharia de conexões iniciais na rede local.

<div align="center">
  <table>
    <thead>
      <tr>
        <th width="30%">Análise</th>
        <th width="70%">Descrição Detalhada</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Conexão TCP</strong></td>
        <td>Análise do <code>Three-Way Handshake</code> no pacote 7551 (Sockets e tamanho do segmento).</td>
      </tr>
      <tr>
        <td><strong>Serviços Críticos</strong></td>
        <td>Mapeamento e localização de servidores de infraestrutura: <code>DNS</code>, <code>SSH</code> e <code>POP</code>.</td>
      </tr>
      <tr>
        <td><strong>Auditoria Web</strong></td>
        <td>Rastreamento cronológico de servidores HTTP ativos na porta 80 por timestamp.</td>
      </tr>
      <tr>
        <td><strong>Camada 2 / 3</strong></td>
        <td>Associação entre endereços lógicos (IP) e físicos (MAC) a partir do host <code>192.168.1.104</code>.</td>
      </tr>
    </tbody>
  </table>
</div>

### 2ª Entrega: Análise Forense, Criptografia & Contabilização
> Focada na identificação de incidentes de segurança, cabeçalhos microscópicos e métricas de tráfego volumétrico.

<div align="center">
  <table>
    <thead>
      <tr>
        <th width="30%">Análise</th>
        <th width="70%">Descrição Detalhada</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Forense SSH</strong></td>
        <td>Isolamento de tráfego anômalo (Brute Force) e descoberta do IP do atacante.</td>
      </tr>
      <tr>
        <td><strong>Criptografia</strong></td>
        <td>Auditoria do protocolo <code>SSHv2</code>, identificando cifras e hashes <code>HMAC</code>.</td>
      </tr>
      <tr>
        <td><strong>Cabeçalhos TCP/IP</strong></td>
        <td>Extração de payloads, tamanho de segmentos e bits de controle (Flags, Seq, ACK).</td>
      </tr>
      <tr>
        <td><strong>Volumetria</strong></td>
        <td>Contagem estatística: IP suspeito, frames de 1500B, portas UDP (1024-1241) e pacotes <code>ARP/ICMP</code>.</td>
      </tr>
    </tbody>
  </table>
</div>

---

## 📃 Protocolos Inspecionados & Modelo OSI

<div align="center">
  <table>
    <thead>
      <tr>
        <th>Camada OSI</th>
        <th>Protocolos Monitorados</th>
        <th>Finalidade no Projeto</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Aplicação</strong></td>
        <td><code>HTTP</code>, <code>DNS</code>, <code>POP</code>, <code>SSHv2</code></td>
        <td>Identificação de servidores, requisições web, análise de cifras e assinaturas de ataques.</td>
      </tr>
      <tr>
        <td><strong>Transporte</strong></td>
        <td><code>TCP</code>, <code>UDP</code></td>
        <td>Análise de Sockets, Flags de controle (SYN/ACK), integridade e ranges de portas.</td>
      </tr>
      <tr>
        <td><strong>Rede</strong></td>
        <td><code>IP</code>, <code>ICMP</code></td>
        <td>Identificação de atores (atacante vs. servidores), payloads de datagramas e testes de conectividade.</td>
      </tr>
      <tr>
        <td><strong>Enlace</strong></td>
        <td><code>ARP</code> / <code>Ethernet</code></td>
        <td>Mapeamento de endereços físicos (MAC), amarração de IPs e tamanho de frames.</td>
      </tr>
    </tbody>
  </table>
</div>

---

## 🛠️ Metodologia de Filtros (Wireshark)

A resolução das questões propostas baseou-se na aplicação de filtros de exibição (*Display Filters*) avançados no Wireshark para isolar ruídos e focar nas evidências. Exemplos de estruturas utilizadas:

* **Isolamento de Pacotes Específicos:** `frame.number == 7551`
* **Análise de Handshake e Flags:** `tcp.flags.syn == 1 and tcp.flags.ack == 0`
* **Tráfego de Ataque/Serviço:** `ssh` ou `tcp.port == 22`
* **Ranges e Escopos de Portas:** `udp.srcport >= 1024 and udp.srcport <= 1241`
* **Protocolos de Infraestrutura Coletivos:** `arp or icmp`

---

## Conclusões do Diagnóstico

A simulação e a engenharia reversa do tráfego contido no dataset `ISCX` validaram de forma prática os conceitos de Segurança Defensiva e Redes de Computadores. A identificação cirúrgica de pacotes (como os números de sequência, payloads da camada de rede e identificação do IP agressor) evidenciou que a visibilidade total do tráfego e o domínio de ferramentas de análise de pacotes são os pilares fundamentais para a mitigação de incidentes em um Centro de Operações de Segurança (SOC).

---

*Trabalho acadêmico desenvolvido para a disciplina de Projeto Integrador dos cursos de Segurança Cibernética e Redes de Computadores - Senac SP (2026).*
