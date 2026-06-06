````markdown
# Laboratório de Análise de Tráfego Telnet

## Topologia Lógica

```mermaid
graph LR
    A[Android + Termux]
    W[Windows 10]
    R[TP-Link AC20]
    S[Cisco Catalyst 2950]
    L[Linux Desktop + Wireshark]

    A --- R
    R --- S
    W --- S
    L --- S
````

---

## Descrição da Infraestrutura

| Dispositivo               | Função                       |
| ------------------------- | ---------------------------- |
| Android + Termux          | Cliente Telnet via Wi-Fi     |
| Windows 10                | Cliente Telnet via Ethernet  |
| Cisco Catalyst 2950       | Equipamento alvo             |
| Linux Desktop + Wireshark | Captura e análise de tráfego |
| TP-Link AC20              | Conectividade sem fio        |

---

## Identificação do Alvo

Antes do início dos testes, foi realizada uma etapa de reconhecimento para identificar o endereço IP do equipamento e os serviços expostos na rede.

O Nmap foi utilizado para:

* Identificar o endereço IP do switch
* Confirmar a disponibilidade do equipamento na rede
* Verificar quais serviços estavam acessíveis
* Confirmar a exposição do serviço Telnet

Essa etapa permitiu validar que o equipamento possuía gerenciamento remoto habilitado e estava apto para os testes subsequentes.

---

## Ferramentas Utilizadas

| Ferramenta | Finalidade                                                |
| ---------- | --------------------------------------------------------- |
| Nmap       | Descoberta de hosts e enumeração de serviços              |
| Wireshark  | Captura e análise de tráfego                              |
| Ettercap   | Observação do fluxo de comunicação em ambiente controlado |
| Telnet     | Protocolo analisado                                       |
| Termux     | Emulador de terminal Android                              |

---

## Fluxo de Investigação

Durante o desenvolvimento do laboratório foi adotada a seguinte abordagem:

1. Mapeamento da rede utilizando Nmap
2. Identificação dos dispositivos participantes do experimento
3. Estabelecimento das conexões Telnet com o switch
4. Observação do comportamento do tráfego utilizando Ettercap
5. Captura e análise detalhada dos pacotes utilizando Wireshark
6. Comparação dos resultados obtidos nos cenários Wi-Fi e Ethernet

Essa abordagem permitiu não apenas validar a exposição de informações através do protocolo Telnet, mas também compreender melhor o comportamento de redes comutadas e as diferenças entre ambientes cabeados e sem fio.

---

## Identificação do Alvo (Scan)

O Nmap foi utilizado para identificar o endereço IP do switch e verificar os serviços expostos.

<img src="images/nmap-scans/nmap-switch.png" width="600"/>

<img src="images/nmap-scans/windows.png" width="600"/>

---

## Captura do Tráfego

Após a observação do fluxo de comunicação foi possível capturar os pacotes da sessão Telnet.

### Cliente Android (Wi-Fi)

<img src="images/sniffed-traffic/termux-traffic.png" width="600"/>

---

### Cliente Windows (Ethernet)

<img src="images/sniffed-traffic/windows-traffic.png" width="600"/>

---

## Resultados Obtidos

Foram realizados testes utilizando dois tipos de clientes:

### Cliente Wi-Fi (Android)

O dispositivo Android conectado através da rede sem fio apresentou comportamento distinto durante a captura do tráfego.

Foi possível observar a sessão Telnet, porém a captura somente ocorria de forma consistente quando já existia comunicação ativa entre o cliente e o switch.

Esse comportamento sugere influência da infraestrutura sem fio no fluxo observado durante os testes.

---

### Cliente Cabeado (Windows 10)

O notebook Windows 10 conectado diretamente à rede Ethernet apresentou comportamento consistente durante toda a análise.

A observação da sessão Telnet ocorreu conforme esperado, permitindo a reconstrução da comunicação e a identificação das credenciais transmitidas.

---

## Comparação dos Cenários

| Característica           | Android (Wi-Fi) | Windows (Ethernet) |
| ------------------------ | --------------- | ------------------ |
| Comunicação Telnet       | Funcional       | Funcional          |
| Sessão observável        | Sim             | Sim                |
| Comportamento previsível | Parcialmente    | Sim                |
| Facilidade de análise    | Menor           | Maior              |
| Captura reproduzível     | Limitada        | Sim                |

---

## Observação Relevante

A presença de um dispositivo na mesma sub-rede não garantiu, por si só, visibilidade imediata sobre o tráfego analisado.

Os testes demonstraram que fatores como meio de transmissão (Wi-Fi ou Ethernet), encaminhamento realizado pelos equipamentos de rede e estado atual da comunicação influenciam diretamente a capacidade de observação do fluxo.
