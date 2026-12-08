# Lab — Infraestrutura Windows Server com Active Directory

Laboratório de estudos em que montei, em ambiente virtualizado, um domínio **lab.local** com Active Directory, DNS, DHCP, GPO e compartilhamento de arquivos.

> **Status:** primeira versão concluída e desativada (as VMs não existem mais). A documentação abaixo registra o que foi configurado. A nova versão (**DC01**, Windows Server 2025) será montada dentro do [lab-noc-zabbix](https://github.com/derickroott/lab-noc-zabbix), monitorada pelo Zabbix, e terá prints e comandos completos.

---

## O que foi configurado

| Área | Configuração |
|---|---|
| Domínio | `lab.local` com Active Directory Domain Services |
| Estrutura | Unidades organizacionais (OUs), usuários e grupos |
| Permissões | Permissões atribuídas por grupo e por usuário |
| Políticas (GPO) | Política de senha e de bloqueio de conta |
| Contas | Data de expiração de contas de usuário |
| DHCP | Escopos e reservas |
| DNS | Zonas e registros |
| Arquivos | Compartilhamentos com permissões NTFS |

Detalhes e conceitos de cada parte: [docs/](docs/).

## Testes feitos

- Testes da política de senha.
- Testes de data de expiração de contas.
- Permissões aplicadas em grupos e usuários.

## Documentação

| Arquivo | Conteúdo |
|---|---|
| [docs/01-active-directory.md](docs/01-active-directory.md) | Domínio, OUs, usuários, grupos e expiração de contas |
| [docs/02-gpo-senhas.md](docs/02-gpo-senhas.md) | Políticas de senha e bloqueio via GPO |
| [docs/03-dns-dhcp.md](docs/03-dns-dhcp.md) | Zonas DNS, escopos e reservas DHCP |
| [docs/04-compartilhamentos-ntfs.md](docs/04-compartilhamentos-ntfs.md) | Compartilhamentos e permissões NTFS |

## Certificação relacionada

Microsoft Applied Skills — *Administer Active Directory Domain Services* (2026).

## Próxima versão

- [ ] DC01 com Windows Server 2025 em 10.10.10.10 (rede do lab NOC)
- [ ] AD DS + DNS, com estrutura de OUs documentada
- [ ] GPOs com prints antes/depois
- [ ] Estação cliente ingressada no domínio
- [ ] DC01 monitorado pelo Zabbix
- [ ] Prints em [evidencias/](evidencias/)
