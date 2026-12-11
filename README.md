# 🛡️ Detectando Brute Force SSH com Wazuh

> Projeto de laboratório de SOC/Blue Team: simular um ataque de força bruta SSH, detectar com SIEM (Wazuh), analisar o tráfego (Wireshark) e conter o atacante automaticamente.

![Status](https://img.shields.io/badge/status-em%20andamento-yellow) ![Wazuh](https://img.shields.io/badge/Wazuh-4.14-blue) ![MITRE](https://img.shields.io/badge/MITRE-T1110-red)

---

## 🎯 Objetivo
Mostrar o ciclo completo de um incidente, do ponto de vista de um analista de SOC N1:

**Ataque → Detecção → Investigação → Contenção → Documentação**

## 🧪 Ambiente do laboratório

| Máquina | Função | SO | IP (REDE_SANDBOX) |
|---|---|---|---|
| `kali` | Atacante | Kali Linux | `TODO` |
| `server01` | Vítima (agente Wazuh) | Ubuntu Server 26.04 | `192.168.0.1` |
| `wazuh` | SIEM (manager + indexer + dashboard) | Ubuntu Server 24.04 | `192.168.0.10` |

- Virtualização: VirtualBox 7.2
- Rede: **Rede Interna isolada** (`REDE_SANDBOX`) + NAT apenas para atualizações
- ⚠️ **Aviso:** todos os ataques foram executados apenas contra máquinas minhas, num laboratório isolado. Nenhum sistema real ou de terceiros foi testado.

> 📸 *Evidência em breve:* `prints/00-topologia.png`

---

## 0️⃣ Montagem do lab
O passo a passo da instalação do Wazuh, com os problemas reais que apareceram e como foram resolvidos, está em [LAB-SETUP.md](LAB-SETUP.md).

## 1️⃣ Reconhecimento
`TODO: o que foi feito e o que foi encontrado`

> 📸 *Evidência em breve:* `prints/01-nmap-porta22.png`

## 2️⃣ Ataque: brute force com Hydra
`TODO: comando usado, tamanho da wordlist, resultado`

> 📸 *Evidência em breve:* `prints/02-hydra-ataque.png`

## 3️⃣ Detecção no Wazuh
| Campo | Valor |
|---|---|
| Regra | `TODO` |
| Nível | `TODO` |
| Descrição | `TODO` |
| MITRE ATT&CK | `TODO` |
| IP de origem | `TODO` |

> 📸 *Evidência em breve:* `prints/03-wazuh-alerta.png`
> 📸 *Evidência em breve:* `prints/04-authlog.png`

## 4️⃣ Análise de rede (Wireshark)
`TODO: quantas conexões, intervalo entre elas, por que a senha não aparece`

> 📸 *Evidência em breve:* `prints/05-wireshark.png`

## 5️⃣ Contenção: Active Response
`TODO: configuração usada e prova do bloqueio`

> 📸 *Evidência em breve:* `prints/06-active-response.png`

## 6️⃣ Bônus: Password Spraying vs Brute Force
| | Brute Force | Password Spraying |
|---|---|---|
| Padrão | 1 usuário, muitas senhas | Muitos usuários, poucas senhas |
| Regra disparada | `TODO` | `TODO` |
| Mais difícil de detectar? | `TODO` | `TODO` |

> 📸 *Evidência em breve:* `prints/07-spraying.png`

---

## 📅 Linha do tempo do incidente
| Horário (BRT) | Fonte | Evento |
|---|---|---|
| `TODO` | | |

## 🧠 O que aprendi
- `TODO`

## 🔒 Recomendações (hardening)
- `TODO`

## 🗺️ Mapeamento MITRE ATT&CK
| Tática | Técnica | Onde apareceu |
|---|---|---|
| Credential Access | T1110.001 Password Guessing | `TODO` |
| Credential Access | T1110.003 Password Spraying | `TODO` |
