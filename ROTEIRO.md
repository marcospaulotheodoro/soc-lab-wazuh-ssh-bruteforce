# 📋 Roteiro do Projeto 1 (checklist)

Marque com [x] conforme for concluindo.

## Missão 1: Reconhecimento
- [ ] Ligar só `kali`, `server01` e `wazuh` (resto desligado, PC tem 16 GB)
- [ ] Descobrir o IP do Kali na REDE_SANDBOX
- [ ] Confirmar porta 22 aberta no server01 a partir do Kali
- 📸 `01-nmap-porta22.png`

## Missão 2: Ataque (Hydra)
- [ ] Criar wordlist pequena (10 a 20 senhas)
- [ ] Rodar o Hydra contra o server01
- 📸 `02-hydra-ataque.png`

## Missão 3: Detecção (Wazuh)
- [ ] Achar o alerta de brute force (nível alto) no Threat Hunting
- [ ] Abrir o documento e anotar regra, nível, MITRE e srcip
- [ ] Ler o `auth.log` / journal no server01
- 📸 `03-wazuh-alerta.png` e `04-authlog.png`

## Missão 4: Rede (Wireshark)
- [ ] Capturar com tcpdump no server01 durante o ataque
- [ ] Analisar SYNs, conversas e tempo entre conexões
- 📸 `05-wireshark.png`

## Missão 5: Contenção
- [ ] Configurar Active Response (firewall-drop) no manager
- [ ] Repetir o ataque e provar o bloqueio
- 📸 `06-active-response.png`

## Missão 6: Bônus Password Spraying
- [ ] Criar lista de usuários + 1 senha
- [ ] Comparar alertas com o brute force
- 📸 `07-spraying.png`

## Missão 7: Documentação
- [ ] Preencher todos os TODO do README.md
- [ ] Desenhar topologia (`00-topologia.png`)
- [ ] Publicar post no LinkedIn

## ⚠️ Antes de publicar
- [ ] Borrar/remover senhas e tokens dos prints
- [ ] Conferir se nenhum print mostra a senha do admin do Wazuh
