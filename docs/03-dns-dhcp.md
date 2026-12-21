# DNS e DHCP

> Conteúdo da versão 1 (out/2026, domínio `lab.local`). Ainda não refeito na versão 2.

## O que foi feito

- **DNS:** configuradas zonas e registros do domínio `lab.local`.
- **DHCP:** criados escopos de endereços e reservas para máquinas específicas.

## Conceitos

**DNS no AD.** O Active Directory depende do DNS: as máquinas encontram o controlador de domínio por registros DNS. Cliente do domínio deve usar o DC como servidor DNS.

**Zona.** Parte do espaço de nomes que o servidor responde (ex.: `lab.local`).

**Registro A.** Liga um nome a um IP.

**Escopo DHCP.** Faixa de IPs que o servidor distribui, com máscara, gateway e DNS.

**Reserva.** IP sempre igual para um dispositivo, amarrado ao endereço MAC (impressora, servidor de arquivos).

## Comandos de diagnóstico (cliente)

```powershell
ipconfig /all            # IP, gateway, DNS e servidor DHCP
ipconfig /release
ipconfig /renew          # pedir IP de novo ao DHCP
ipconfig /flushdns       # limpar cache DNS
nslookup lab.local       # testar resolução de nome
```

## Problemas típicos

| Sintoma | Provável causa |
|---|---|
| IP 169.254.x.x | Cliente não achou o DHCP |
| Não entra no domínio | Cliente não está usando o DC como DNS |
| Pinga IP mas não o nome | Problema de DNS |
