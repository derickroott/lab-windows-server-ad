# Lab — Windows Server 2025 com Active Directory

Laboratório de estudos com um controlador de domínio no Hyper-V: domínio **lab.internal**, estrutura de OUs, usuários e grupos, política de senha e bloqueio por GPO, o atendimento completo de um chamado de **usuário bloqueado** e o **monitoramento do DC pelo Zabbix**, com um incidente simulado de DNS parado.

> **Status:** versão 2 montada em dez/2026 (Windows Server 2025, com prints). A versão 1, de out/2026, está registrada no fim deste arquivo.

![Server Manager do controlador de domínio](evidencias/01-local-server.png)

---

## Ambiente

O DC roda na mesma rede do [lab-noc-zabbix](https://github.com/derickroott/lab-noc-zabbix): switch interno `LAB-NAT` com NAT, faixa 10.10.10.0/24.

| Item | Valor |
|---|---|
| Virtualização | Hyper-V, VM geração 2 |
| Sistema | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Recursos | 8 vCPU · 4 GB · disco de 60 GB |
| Nome do servidor | `DCO1` (ver [problemas e soluções](docs/06-problemas-e-solucoes.md)) |
| IP | 10.10.10.10/24 · gateway 10.10.10.1 |
| DNS | 10.10.10.10 (o próprio DC) · alternativo 1.1.1.1 |
| Domínio | `lab.internal` · NetBIOS `LAB` |
| Fuso horário | (UTC-03:00) Brasília |

**Por que `lab.internal` e não `lab.local`:** o `.local` conflita com o mDNS (descoberta de rede). O `.internal` foi reservado para uso em redes privadas.

---

## O que foi feito

| Etapa | Documentação |
|---|---|
| Criação da VM, instalação e configuração básica (IP fixo, fuso, nome) | [docs/00-instalacao.md](docs/00-instalacao.md) |
| Promoção a controlador de domínio, OUs, usuários e grupos | [docs/01-active-directory.md](docs/01-active-directory.md) |
| Política de senha e de bloqueio na Default Domain Policy | [docs/02-gpo-senhas.md](docs/02-gpo-senhas.md) |
| Chamado simulado: usuário bloqueado | [docs/05-caso-usuario-bloqueado.md](docs/05-caso-usuario-bloqueado.md) |
| Problemas encontrados e como foram resolvidos | [docs/06-problemas-e-solucoes.md](docs/06-problemas-e-solucoes.md) |
| Monitoramento pelo Zabbix e incidente de DNS parado | [docs/07-monitoramento-zabbix.md](docs/07-monitoramento-zabbix.md) |

Conceitos de DNS/DHCP e compartilhamentos (da versão 1): [docs/03-dns-dhcp.md](docs/03-dns-dhcp.md) e [docs/04-compartilhamentos-ntfs.md](docs/04-compartilhamentos-ntfs.md).

---

## Estrutura do domínio

```
lab.internal
├── Usuarios
│   ├── TI          → Ana Souza (ana.souza), Bruno Lima (bruno.lima)
│   ├── Financeiro  → Carla Mendes (carla.mendes)
│   └── RH          → Diego Alves (diego.alves)
├── Grupos          → GP_TI, GP_Financeiro, GP_RH (Global, Security)
└── Computadores
```

- **OU** organiza os objetos e recebe GPO.
- **Grupo** recebe permissão. Quando alguém muda de setor, troca-se o grupo, não as permissões.

![OUs do domínio](evidencias/04-ous.png)

---

## Política de senha e bloqueio

| Configuração | Valor |
|---|---|
| Histórico de senhas | 5 |
| Validade máxima | 90 dias |
| Tamanho mínimo | 8 caracteres |
| Complexidade | Habilitada |
| Bloqueio após | 5 tentativas erradas |
| Duração do bloqueio | 15 minutos |
| Zerar contador após | 15 minutos |

Configurada na **Default Domain Policy**: a política de senha das contas do domínio só vale quando aplicada no domínio, não numa OU.

---

## Caso: usuário bloqueado

Ciclo completo do chamado mais comum de suporte N1: bloqueio por 5 senhas erradas, evidência no **Event Viewer (ID 4740)**, desbloqueio e troca de senha no login seguinte.

![Conta bloqueada](evidencias/10-conta-bloqueada.png)

Detalhes: [docs/05-caso-usuario-bloqueado.md](docs/05-caso-usuario-bloqueado.md)

---

## Monitoramento pelo Zabbix

O DC é monitorado pelo Zabbix do [lab-noc-zabbix](https://github.com/derickroott/lab-noc-zabbix), com o agente em modo ativo: CPU, memória, disco e os serviços do Windows, incluindo o **DNS Server**.

![DC01 em verde no Zabbix](evidencias/16-zabbix-hosts-dc01.png)

Para conectar, foi preciso resolver dois problemas: a **máscara de rede** errada (`/32`) e o **nome** com que o agente se apresentava (`DCO1` × `DC01`).

**Incidente simulado:** serviço DNS parado. Alerta "Average" no Zabbix, mas chamado com **prioridade alta**, porque sem DNS nenhum usuário do domínio consegue fazer login. Serviço restabelecido em 4 minutos.

![Alerta e resolução do DNS parado](evidencias/18-inc0003-dns-parado.png)

Detalhes: [docs/07-monitoramento-zabbix.md](docs/07-monitoramento-zabbix.md)

---

## Certificação relacionada

Microsoft Applied Skills — *Administer Active Directory Domain Services* (2026).

## Próximos passos

- [ ] Pasta compartilhada com permissão NTFS por grupo
- [ ] Estação cliente Windows ingressada no domínio (login dos usuários e GPO na prática)
- [ ] Teste de expiração de conta
- [x] DC monitorado pelo Zabbix do [lab-noc-zabbix](https://github.com/derickroott/lab-noc-zabbix)
- [ ] Incidente de DC fora do ar

---

## Versão 1 (out/2026)

Primeira versão montada em ambiente virtualizado com domínio `lab.local`: AD DS, OUs, usuários e grupos, permissões, GPO de senha e bloqueio, expiração de contas, DNS, DHCP (escopos e reservas) e compartilhamentos com NTFS. As VMs foram desativadas antes de os prints serem salvos; os documentos de conceito dessa versão continuam em [docs/](docs/).
