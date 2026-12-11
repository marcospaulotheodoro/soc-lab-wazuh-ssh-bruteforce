# 🔧 Montagem do lab: Wazuh no VirtualBox

Registro da instalação do SIEM, incluindo os erros que apareceram e como cada um foi investigado e resolvido.

## Arquitetura

| VM | SO | RAM | Rede |
|---|---|---|---|
| `wazuh` | Ubuntu Server 24.04.5 LTS | 6 GB (8 GB durante a instalação) | NAT + Rede Interna `REDE_SANDBOX` (`192.168.0.10`) |
| `server01` | Ubuntu Server 26.04 LTS | 2 GB | NAT + Rede Interna `REDE_SANDBOX` (`192.168.0.1`) |

- **Por que Ubuntu 24.04 no Wazuh?** O Wazuh 4.14 suporta oficialmente até o 24.04; o 26.04 só aparece no 5.0 (beta).
- **Acesso do host:** redirecionamento de portas no NAT
  - `127.0.0.1:2222 → 22` (SSH)
  - `127.0.0.1:8443 → 443` (dashboard)
- **Acesso ao server01:** via *jump host*, passando pela VM `wazuh` (`ssh -J`)

## Instalação

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a -i
```

## 🐛 Troubleshooting (problemas reais)

### 1. "Wazuh dashboard installation failed"
- **Sintoma:** a instalação falhava no dashboard e desfazia tudo.
- **Investigação:** a mensagem não dizia a causa; o log detalhado sim:
  ```bash
  sudo grep -iE "error|fail" /var/log/wazuh-install.log | tail -30
  ```
  Resultado: `No space left` / `disk full error`.
- **Causa:** o instalador do Ubuntu criou o volume LVM com apenas 24 GB de um disco de 50 GB.
- **Correção:**
  ```bash
  sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
  sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
  df -h /
  ```
- **Lição:** `lvextend` aumenta o volume, mas o sistema de arquivos só cresce com o `resize2fs`. Rodar um comando por vez.

### 2. "The backup could not be created"
- **Sintoma:** falha no último passo (atualização dos usuários internos do indexer).
- **Causa provável:** pouca memória para o Wazuh indexer (OpenSearch) com 6 GB.
- **Correção:** RAM da VM aumentada para 8 GB durante a instalação.

### 3. Aviso "REMOTE HOST IDENTIFICATION HAS CHANGED" no SSH
- **Causa:** o `known_hosts` do Windows guardava a chave de outra VM na mesma porta.
- **Validação antes de confiar:** o fingerprint ED25519 mostrado no aviso foi comparado com o exibido no boot da VM `wazuh`. Eram idênticos.
- **Correção:** `ssh-keygen -R "[127.0.0.1]:2222"`

### 4. Painel não abria em `https://localhost:8443`
- **Causa provável:** `localhost` resolvendo para IPv6 (`::1`), enquanto a regra do NAT escuta em `127.0.0.1`.
- **Correção:** acessar `https://127.0.0.1:8443`.

### 5. Host travou com várias VMs ligadas
- **Causa:** memória do host (16 GB) esgotada.
- **Correção:** `wazuh` em 6 GB, `server01` em 2 GB, demais VMs desligadas. *Capacity planning* importa: um SIEM sem recurso perde log.

## Agente no server01
```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb
sudo WAZUH_MANAGER='192.168.0.10' WAZUH_AGENT_NAME='server01' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
sudo systemctl daemon-reload && sudo systemctl enable --now wazuh-agent
```

## Primeiro teste de detecção
Tentativas de `su -` com senha errada no server01 geraram:

| Regra | Nível | Descrição |
|---|---|---|
| 5503 | 5 | PAM: falha de login (MITRE **T1110.001**, Credential Access) |
| 5301 | 5 | Falha ao trocar de usuário (`su`) |
| 2502 | 10 | Usuário errou a senha mais de uma vez (correlação) |

O mesmo alerta já vem mapeado para compliance (PCI DSS 10.2.4, NIST AC.7).
