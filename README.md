<div align="center">
  <img src="./senac_logo.png" width="120" alt="Logo Centro Universitário Senac">
  <h1>Projeto Integrador: Análise, Diagnóstico e Monitoramento de Rede</h1>
  <p><strong>Centro Universitário Senac • Tecnologia em Segurança Cibernética • 2026</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Ferramenta-Wireshark-blue" alt="Wireshark">
  <img src="https://img.shields.io/badge/Dataset-ISCX--PCAP-orange" alt="ISCX PCAP">
  <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
</div>

---

## Resumo do Projeto

Este repositório contém a documentação técnica, os filtros de busca e a resolução analítica desenvolvida para o **Projeto Integrador**. O escopo do trabalho consistiu no diagnóstico profundo e monitoramento de tráfego de rede local a partir do arquivo de captura oficial **`ISCX-cap-12jun-1630-1635.pcap`**.

A investigação foi dividida em duas grandes fases (entregas), mapeando desde a estrutura básica de conexões de serviços essenciais até a perícia forense de ataques e volumetria de pacotes na suíte TCP/IP.

Cada resposta seguiu três passos: definição conceitual, construção do filtro no Wireshark e apresentação do resultado, relacionando os dados às camadas do modelo OSI.

---

## 🐱‍💻 Escopo de Investigação

### 1ª Entrega: Mapeamento de Infraestrutura & Serviços Core
> Focada em identificar a topologia lógica, os servidores ativos e a engenharia de conexões iniciais na rede local.

<div align="center">
  <table>
    <thead>
      <tr><th>Análise</th><th>Descrição Detalhada</th><th>Resultado</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Conexão TCP</strong></td><td>Análise do <code>Three-Way Handshake</code> no pacote 7551 (Sockets e tamanho do segmento).</td><td>Cliente <code>192.168.2.113:3390</code> → servidor <code>204.236.225.39:80</code>. A resposta <code>200 OK</code> (pacote 7562) tem 352 bytes no quadro e 298 bytes de dados TCP.</td></tr>
      <tr><td><strong>Serviços Críticos</strong></td><td>Mapeamento e localização de servidores de infraestrutura: <code>DNS</code>, <code>SSH</code> e <code>POP</code>.</td><td>Os três serviços no host <code>192.168.5.122</code>. O POP (porta 110) recebeu 70 pacotes.</td></tr>
      <tr><td><strong>Auditoria Web</strong></td><td>Rastreamento cronológico de servidores HTTP ativos na porta 80 por timestamp.</td><td>Às 16:32:29.736085 (pacote 3980), servidor <code>174.121.74.194</code>, com 18 pacotes HTTP de resposta.</td></tr>
      <tr><td><strong>Camada 2 / 3</strong></td><td>Associação entre endereços lógicos (IP) e físicos (MAC) a partir do host <code>192.168.1.104</code>.</td><td>Primeiro servidor web: <code>216.8.179.23</code> (pacote 425). MAC de destino no quadro: <code>00:e0:b1:87:f5:94</code>, do equipamento de saída da rede local (gateway).</td></tr>
    </tbody>
  </table>
</div>

### 2ª Entrega: Análise Forense, Criptografia & Contabilização
> Focada na identificação de incidentes de segurança, cabeçalhos microscópicos e métricas de tráfego volumétrico.

<div align="center">
  <table>
    <thead>
      <tr><th>Análise</th><th>Descrição Detalhada</th><th>Resultado</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Forense SSH</strong></td><td>Isolamento de tráfego anômalo (Brute Force) e descoberta do IP do atacante.</td><td>Atacante <code>80.66.211.179</code> contra <code>192.168.5.122:22</code>, com várias conexões seguidas e portas de origem variando (36160, 36812, 37233).</td></tr>
      <tr><td><strong>Criptografia</strong></td><td>Auditoria do protocolo <code>SSHv2</code>, identificando cifras e hashes <code>HMAC</code>.</td><td>Troca de chaves <code>Diffie-Hellman</code>, cifra <code>aes128-cbc</code>, integridade <code>hmac-sha1</code>, sem compressão.</td></tr>
      <tr><td><strong>Cabeçalhos TCP/IP</strong></td><td>Extração de payloads, tamanho de segmentos e bits de controle (Flags, Seq, ACK).</td><td>Pacote 2642: 1460 bytes de dados TCP (payload IP de 1480 bytes).<br>Pacote 9083: 118 bytes (944 bits).<br>Pacote 8847: <code>0x019</code> = FIN (1) + PSH (8) + ACK (16).<br>Pacote 4520: Seq 386 e ACK 1596 (relativos).</td></tr>
      <tr><td><strong>Volumetria</strong></td><td>Contagem estatística: IP suspeito, frames de 1500B, portas UDP (1024-1241) e pacotes <code>ARP/ICMP</code>.</td><td><code>192.168.2.111</code>: 81 pacotes TCP enviados (incluindo FTP e SMB).<br>1542 pacotes com <code>ip.len == 1500</code>.<br>1 pacote UDP no intervalo (consulta DNS, porta 1046).<br>41 pacotes ARP e nenhum ICMP.</td></tr>
    </tbody>
  </table>
</div>

---

## 📃 Protocolos Inspecionados & Modelo OSI

<div align="center">
  <table>
    <thead>
      <tr><th>Camada OSI</th><th>Protocolos Monitorados</th><th>Finalidade no Projeto</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Aplicação</strong></td><td><code>HTTP</code>, <code>DNS</code>, <code>POP</code>, <code>SSHv2</code></td><td>Identificação de servidores, requisições web, análise de cifras e assinaturas de ataques.</td></tr>
      <tr><td><strong>Transporte</strong></td><td><code>TCP</code>, <code>UDP</code></td><td>Análise de Sockets, Flags de controle (SYN/ACK), integridade e ranges de portas.</td></tr>
      <tr><td><strong>Rede</strong></td><td><code>IP</code>, <code>ICMP</code></td><td>Identificação de atores (atacante vs. servidores), payloads de datagramas e testes de conectividade.</td></tr>
      <tr><td><strong>Enlace</strong></td><td><code>ARP</code> / <code>Ethernet</code></td><td>Mapeamento de endereços físicos (MAC), amarração de IPs e tamanho de frames.</td></tr>
    </tbody>
  </table>
</div>

---

## 🛠️ Metodologia de Filtros (Wireshark)

A resolução das questões propostas baseou-se na aplicação de filtros de exibição (*Display Filters*) avançados no Wireshark para isolar ruídos e focar nas evidências. Estruturas utilizadas:

* **Isolamento de Pacotes Específicos:** `frame.number == 7551` (também 2642, 4520, 8847 e 9083)
* **Análise de Handshake e Flags:** `tcp.flags.syn == 1 and tcp.flags.ack == 0`
* **Tráfego de Ataque/Serviço:** `ssh` ou `tcp.port == 22`
* **Tentativas contra o SSH:** `tcp.dstport == 22`
* **Negociação de algoritmos SSH:** `ssh.message_code == 20` ou `tcp.port == 22 && tcp.len > 100`
* **Consultas DNS:** `udp.port == 53`
* **Respostas do servidor web:** `ip.src == 174.121.74.194 && tcp.srcport == 80 && http`
* **Requisições web do host:** `ip.src == 192.168.1.104 && tcp.dstport == 80`
* **Pacotes recebidos pelo POP:** `ip.dst == 192.168.5.122 && tcp.dstport == 110`
* **Pacotes TCP de um host:** `ip.src == 192.168.2.111 && tcp`
* **Datagramas de 1500 bytes:** `ip.len == 1500`
* **Ranges e Escopos de Portas:** `udp.srcport >= 1024 and udp.srcport <= 1241`
* **Protocolos de Infraestrutura Coletivos:** `arp or icmp`

---

*Trabalho acadêmico desenvolvido para a disciplina de Projeto Integrador dos cursos de Segurança Cibernética e Redes de Computadores - Senac SP (2026).*
