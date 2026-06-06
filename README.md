# Network Homelab Security

Documentação de experimentos realizados em um ambiente de laboratório utilizando equipamentos de rede reais, com foco em protocolos, análise de tráfego, enumeração de serviços, vulnerabilidades históricas e mecanismos de defesa presentes em infraestruturas de rede.

O objetivo deste projeto é estudar conceitos de redes e segurança ofensiva/defensiva por meio de testes práticos, documentando não apenas os resultados obtidos, mas também o processo de investigação, análise e mitigação.

---

## Ambiente

### Equipamentos

- Cisco Catalyst 2950 (Layer 2 Switch)
- Estações Linux
- Estações Windows
- Dispositivos móveis Android
- TP-Link AC20 (roteador Wi-Fi)
- Ferramentas de captura e análise de tráfego
- Ambiente isolado para testes

---

### Observações

O switch utilizado neste laboratório é um equipamento legado, cujo suporte oficial foi encerrado há vários anos. Isso o torna uma plataforma adequada para estudo de protocolos inseguros, tecnologias antigas e evolução de mecanismos de segurança em redes corporativas.

---

## Objetivos de Aprendizado

- Compreender o funcionamento de protocolos de rede
- Analisar tráfego em nível de pacote
- Estudar vulnerabilidades históricas em ambientes corporativos
- Aprender técnicas de enumeração e reconhecimento de rede
- Entender mecanismos de mitigação e hardening
- Desenvolver documentação técnica reproduzível

---

## Estrutura do Projeto

Cada laboratório representa um cenário independente de estudo dentro do ambiente de homelab.

| Laboratório       | Descrição                                           |
|------------------|-----------------------------------------------------|
| telnet-analysis   | Análise de sessões Telnet e exposição de credenciais em texto claro |

---

## Metodologia

Cada experimento segue a seguinte estrutura:

1. Definição do objetivo
2. Mapeamento da topologia
3. Configuração do ambiente
4. Execução dos testes
5. Captura e análise de tráfego
6. Interpretação dos resultados
7. Identificação de riscos e mitigação

---

## Estrutura de Cada Laboratório

Cada laboratório dentro deste projeto segue um padrão de documentação para garantir consistência:

- Topologia lógica
- Descrição do ambiente
- Ferramentas utilizadas
- Procedimentos executados
- Evidências (prints e capturas)
- Resultados obtidos
- Análise de segurança
- Possíveis mitigação e melhorias

---

## Laboratórios

### 1. Telnet Analysis

Estudo de tráfego Telnet em ambiente de rede local, com foco na exposição de credenciais em texto claro, comportamento de captura em diferentes meios (Wi-Fi vs Ethernet) e análise de pacotes utilizando ferramentas como Wireshark.

---

## Aviso

Todos os testes documentados neste repositório foram realizados em ambiente controlado e isolado, com finalidade exclusivamente educacional e de pesquisa.