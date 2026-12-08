# Active Directory — domínio, OUs, usuários e grupos

## O que foi feito

- Instalada a função **AD DS** e promovido o servidor a controlador do domínio `lab.local`.
- Criadas **unidades organizacionais** para organizar usuários e grupos.
- Criados **usuários** e **grupos**, com permissões atribuídas por grupo e por usuário.
- Configurada e testada a **data de expiração** em contas de usuário.

## Conceitos

**Domínio.** Conjunto de usuários, computadores e políticas gerenciados de forma central pelo controlador de domínio.

**OU (unidade organizacional).** Pasta lógica do AD. Serve para organizar objetos e, principalmente, para aplicar GPOs a um conjunto específico.

**Grupo x OU.** OU organiza e recebe GPO. Grupo recebe permissão (em pasta, impressora, aplicação).

**Boa prática de permissão.** Dar permissão ao grupo, não ao usuário. Quando alguém muda de setor, basta trocar o grupo.

## Comandos de referência (PowerShell)

```powershell
# Ver usuário e se a conta está habilitada / expirada
Get-ADUser -Identity <usuario> -Properties Enabled, AccountExpirationDate, LockedOut

# Definir data de expiração
Set-ADAccountExpiration -Identity <usuario> -DateTime "2026-12-31"

# Membros de um grupo
Get-ADGroupMember -Identity <grupo>

# Desbloquear conta
Unlock-ADAccount -Identity <usuario>
```

## Chamados comuns de N1 relacionados

| Situação | Onde ver |
|---|---|
| Usuário bloqueado | `LockedOut` no usuário; desbloquear |
| Conta expirada | `AccountExpirationDate` |
| Sem acesso a pasta | Grupos do usuário x permissão da pasta |
