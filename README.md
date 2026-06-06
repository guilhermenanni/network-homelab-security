# Network Homelab Security

Documentação de experimentos realizados em um ambiente de laboratório utilizando equipamentos de rede reais, com foco em protocolos de rede, análise de tráfego em nível de pacote, enumeração de serviços, exploração de vulnerabilidades históricas e estudo de mecanismos de defesa em infraestruturas reais.

O objetivo deste projeto é aprofundar o entendimento prático de redes e segurança ofensiva/defensiva por meio de testes controlados, incluindo captura de tráfego real entre dispositivos, análise de comunicações em diferentes camadas da rede e identificação de riscos associados a protocolos inseguros. Toda a investigação é documentada de forma reproduzível, incluindo metodologia, evidências, interpretação dos dados e possíveis mitigações.

---

## Ambiente

### Equipamentos

- Cisco Catalyst 2950 (Layer 2 Switch)
- Estações Linux (análise de tráfego e ferramentas de rede)
- Estações Windows
- Dispositivos móveis Android
- TP-Link AC20 (roteador Wi-Fi)
- Ferramentas de captura e análise de tráfego (ex: Wireshark)
- Ferramentas de enumeração de rede (ex: Nmap)
- Ambiente de rede isolado para testes

---

### Observações

O switch utilizado neste laboratório é um equipamento legado, com suporte oficial descontinuado, o que o torna ideal para estudo de protocolos antigos, comportamento de redes em camada 2 e análise de limitações de segurança em ambientes sem recursos modernos de proteção.

---

## Objetivos de Aprendizado

- Compreender o funcionamento prático de protocolos de rede em ambientes reais
- Analisar tráfego em nível de pacote (TCP/IP) com ferramentas como Wireshark
- Realizar enumeração de dispositivos e serviços em rede local
- Estudar vulnerabilidades históricas, como Telnet e comunicação em texto claro
- Entender como o tráfego se comporta em diferentes meios (Wi-Fi vs Ethernet)
- Avaliar mecanismos de mitigação e hardening em redes reais
- Documentar experimentos técnicos de forma reproduzível

---

## Estrutura do Projeto

Cada laboratório representa um cenário independente dentro do ambiente de homelab, com foco em um protocolo, técnica ou vulnerabilidade específica.

| Laboratório       | Descrição                                                                 |
|------------------|---------------------------------------------------------------------------|
| telnet-analysis   | Análise de sessões Telnet, enumeração de dispositivos via Nmap e captura de credenciais em texto claro em ambiente de rede local |

---

## Metodologia

Cada experimento segue a seguinte estrutura:

1. Definição do objetivo do teste
2. Mapeamento da topologia física e lógica da rede
3. Execução de varredura e enumeração de serviços
4. Geração de tráfego entre dispositivos reais
5. Captura de pacotes na rede (Wireshark / SPAN quando aplicável)
6. Análise dos dados coletados
7. Identificação de riscos de segurança
8. Propostas de mitigação e melhorias

---

## Estrutura de Cada Laboratório

- Topologia da rede (lógica e física)
- Descrição do cenário
- Ferramentas utilizadas
- Passos de execução
- Evidências (capturas de tráfego e scans)
- Resultados observados
- Análise de segurança
- Recomendações de mitigação

---

## Laboratórios

### 1. Telnet Analysis

Estudo de tráfego Telnet em rede local real, com foco na exposição de credenciais em texto claro durante autenticação, análise de pacotes capturados com Wireshark, enumeração de serviços com Nmap e observação do comportamento do tráfego entre dispositivos conectados via switch e rede Wi-Fi.

---

## Aviso

Todos os testes documentados neste repositório foram realizados em ambiente controlado e isolado, com finalidade exclusivamente educacional e de pesquisa em segurança de redes.
