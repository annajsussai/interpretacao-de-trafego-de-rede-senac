# Projeto Integrador: Interpretação de Tráfego de Rede

**Instituição:** Centro Universitário Senac

**Curso:** Segurança Cibernética 

**Projeto:** Análise, Diagnóstico e Monitoramento de Tráfego de Rede Local

---

## Visão Geral do Projeto

Este repositório apresenta o diagnóstico técnico e a análise estruturada de uma rede de dados local realizada a partir de arquivos de captura `.pcap`. O objetivo principal consistiu em monitorar, filtrar e interpretar o fluxo de dados em tempo real, validando os conceitos teóricos das camadas do Modelo OSI na prática através da ferramenta **Wireshark**.

### Escopo da Análise de Tráfego

A investigação minuciosa dos pacotes permitiu mapear o comportamento da rede e identificar elementos críticos de infraestrutura:

* **Identificação de Atores:** Mapeamento de nós, descoberta de endereços físicos (MAC) e lógicos (IP), além da distinção clara entre fluxos de clientes e servidores.
* **Métricas de Performance:** Mensuração do volume de tráfego e contagem precisa de pacotes para diagnosticar gargalos ou anomalias.
* **Elementos Técnicos:** Análise detalhada da estrutura de quadros Ethernet e segmentação de janelas de comunicação.

## Protocolos Analisados e Filtros Aplicados

Para responder a questões específicas de diagnóstico, foram construídos e aplicados filtros avançados no Wireshark, correlacionando as capturas diretamente com as camadas do Modelo OSI:

* **Camadas de Aplicação, Apresentação e Sessão:** Análise detalhada de requisições e respostas em protocolos como **HTTP**, **DNS**, **SSH**, **FTP** e **POP**.
* **Camada de Transporte:** Inspeção de sockets, portas de serviço, controle de fluxo e confiabilidade através de tráfego **TCP** e **UDP**.
* **Camada de Rede e Enlace:** Monitoramento de tráfego de infraestrutura básica, incluindo a resolução de endereços IP/MAC via **ARP** e a verificação de conectividade e mapeamento de rotas.

## Metodologia de Investigação

A abordagem adotada para a resolução de cada caso de estudo no projeto seguiu um rigoroso padrão metodológico estruturado em três etapas:

1. **Definição Conceitual:** Fundamentação teórica do protocolo e das camadas OSI envolvidas.
2. **Construção de Filtros:** Desenvolvimento da sintaxe exata de filtragem no software Wireshark para isolar os pacotes de interesse.
3. **Apresentação e Validação:** Demonstração visual e interpretação dos resultados obtidos (como contagem de pacotes e análise de *payload*).

## Resultados e Conclusões

A simulação e a análise prática comprovaram que o monitoramento constante de pacotes é indispensável para o sucesso da segurança defensiva. Os resultados confirmaram que a comunicação eficiente em redes locais depende diretamente do correto mapeamento físico e da relação íntegra entre portas de serviço, permitindo diagnosticar o fluxo de dados e mitigar riscos com precisão.

---

*Trabalho acadêmico desenvolvido para a disciplina de Projeto Integrador dos cursos de Segurança Cibernética e Redes de Computadores - Senac SP (2026).*
