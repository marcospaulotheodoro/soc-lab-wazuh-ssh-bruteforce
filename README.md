# Detectando Brute Force SSH com Wazuh

Laboratório de SOC / Blue Team documentando o ciclo completo de um incidente de força bruta SSH: **ataque, detecção, investigação, contenção e documentação**, do ponto de vista de um analista de SOC N1.

![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success) ![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%204.14-005571) ![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-T1110-b30000)

> **Ambiente controlado.** Todos os ataques foram executados apenas contra máquinas minhas, numa rede isolada. Nenhum sistema real ou de terceiros foi testado.

---

## Ambiente do laboratório

| Máquina | Papel | SO | IP (rede interna) |
|---|---|---|---|
| `server02` | Atacante (Nmap, Hydra) | Ubuntu Server 26.04 | `192.168.0.2` |
| `server01` | Vítima (agente Wazuh) | Ubuntu Server 26.04 | `192.168.0.1` |
| `wazuh` | SIEM (manager + indexer + dashboard) | Ubuntu Server 24.04 | `192.168.0.10` |

- Virtualização: VirtualBox 7.2, rede interna isolada (`REDE_SANDBOX`)
- A montagem do SIEM, com os problemas reais que apareceram e como foram resolvidos, está em **[LAB-SETUP.md](LAB-SETUP.md)**.

---

## 1. Reconhecimento

A partir do atacante, identifiquei o serviço SSH exposto na vítima e sua versão.

```bash
nmap -sV -p 22 192.168.0.1
```

Resultado: porta **22/tcp open**, rodando **OpenSSH 10.2p1 (Ubuntu)**. É o ponto de entrada que será atacado.

![Nmap](prints/01-nmap-porta22.png)

## 2. Ataque: força bruta com Hydra

Criei uma wordlist pequena (10 senhas fracas comuns) e lancei a força bruta contra o usuário `marcos.theodoro`.

```bash
hydra -l marcos.theodoro -P senhas.txt -t 4 -V ssh://192.168.0.1
```

As **10 tentativas** aconteceram em **11 segundos**, com 4 conexões em paralelo (`-t 4`). Esse ritmo, impossível para um humano, é a assinatura de um ataque automatizado. Resultado: `0 valid password found` (nenhuma senha era válida).

![Hydra](prints/02-hydra-ataque.png)

## 3. Detecção no Wazuh

Segundos após o ataque, o Wazuh correlacionou as falhas e gerou o alerta de força bruta.

| Regra | Nível | Descrição |
|---|---|---|
| `5760` | 5 | sshd: authentication failed (uma por senha errada) |
| `5763` | **10** | **sshd: brute force trying to get access to the system** |
| `2502` | 10 | syslog: user missed the password more than one time |

A regra crítica **5763 (nível 10)** dispara ao correlacionar **8 falhas** da mesma origem em pouco tempo, exatamente o que uma falha isolada (nível 5) não revela. Esse é o papel central de um SIEM: transformar muitos eventos pequenos e "inocentes" em um alerta acionável.

![Alerta de brute force no Wazuh](prints/03-wazuh-alerta.png)

Abrindo o documento do alerta:

- **IP de origem** (`data.srcip`): `192.168.0.2` (o atacante)
- **Usuário-alvo** (`data.dstuser`): `marcos.theodoro`
- **MITRE ATT&CK**: **T1110 — Brute Force**, tática *Credential Access*
- O campo de eventos anteriores mostra as 8 falhas que o motor de correlação agrupou.

![Detalhe do alerta](prints/03b-wazuh-detalhe.png)

## 4. Investigação no host (auth.log)

Confirmei o alerta na fonte original, o log de autenticação do servidor-vítima.

```bash
sudo journalctl --since "1 hour ago" --no-pager | grep "Failed password"
sudo journalctl --since "1 hour ago" --no-pager | grep -c "Failed password"
```

O log registrou **10 falhas**, todas de `192.168.0.2`, entre 19:16:20 e 19:16:27 (UTC). Os PIDs se repetem em quatro valores, que são os quatro processos paralelos do Hydra.

![auth.log](prints/04-authlog.png)

## 5. Análise de rede (Wireshark)

Capturei o tráfego do ataque no servidor-vítima com `tcpdump` e analisei no Wireshark, filtrando os pacotes de abertura de conexão:

```
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

**Achado importante:** o host registrou **10 tentativas de senha**, mas a rede mostra apenas **5 conexões TCP**. O SSH permite várias tentativas de autenticação dentro da mesma conexão, então o Hydra enviou 2 senhas por conexão.

> Conclusão prática: quem olha só a rede subestima o ataque; quem olha só o host não vê a origem. Por isso o SOC correlaciona host **e** rede.

![Wireshark](prints/05-wireshark.png)

## 6. Contenção

Durante um incidente, o analista isola o atacante. Bloqueei o IP de origem no firewall do servidor-vítima e confirmei o efeito a partir do atacante:

```bash
# No server01 (vítima)
sudo iptables -I INPUT -s 192.168.0.2 -j DROP

# No server02 (atacante)
nmap -Pn -p 22 192.168.0.1
```

Antes do bloqueio a porta 22 aparecia como **`open`** (passo 1); depois, o mesmo scan a mostra como **`filtered`**. O atacante perdeu o acesso ao serviço.

![Contenção](prints/06-contencao.png)

---

## Linha do tempo do incidente (horário de Brasília)

| Horário | Fonte | Evento |
|---|---|---|
| 16:16:17 | server02 | Início da força bruta (Hydra, 10 senhas) |
| 16:16:27 | Wazuh | Alerta 5763 (nível 10) de força bruta disparado |
| 16:16:28 | server02 | Ataque encerrado, nenhuma senha válida |
| (contenção) | server01 | IP `192.168.0.2` bloqueado no firewall |

## O que aprendi

- Um SIEM não detecta o ataque pela gravidade de um evento, e sim pela **correlação**: 8 falhas juntas viram nível 10.
- A **mensagem de erro muitas vezes esconde a causa**; o log detalhado é que entrega (foi assim também na instalação, em [LAB-SETUP.md](LAB-SETUP.md)).
- **Host e rede contam histórias diferentes** do mesmo ataque, e o analista precisa das duas.
- O mapeamento automático para **MITRE ATT&CK** e para normas de compliance (PCI DSS, NIST) torna o mesmo alerta útil para segurança e para auditoria.

## Recomendações de hardening

- Desabilitar login SSH por senha, usando apenas chaves públicas.
- Bloquear o login direto de `root` (`PermitRootLogin no`).
- Usar `fail2ban` ou a resposta ativa do próprio Wazuh para bloquear IPs automaticamente.
- Trocar senhas padrão de fábrica (um usuário administrativo com senha padrão foi encontrado no lab).

## Mapeamento MITRE ATT&CK

| Tática | Técnica | Onde apareceu |
|---|---|---|
| Credential Access | T1110 — Brute Force | Alerta 5763 do Wazuh |
| Credential Access | T1110.001 — Password Guessing | Alerta 5760, por tentativa |

## Próximos passos

- Configurar a **resposta ativa (Active Response)** do Wazuh para bloquear o IP automaticamente, sem ação manual.
- Repetir o cenário com **password spraying** (muitos usuários, uma senha) e comparar a detecção.
- Escrever uma **regra customizada** para elevar o alerta a nível crítico.
