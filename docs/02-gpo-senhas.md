# GPO — políticas de senha e bloqueio

## O que foi feito

- Configurada a **política de senha** por GPO e testada.
- Configurada a **política de bloqueio de conta** por GPO.

## Onde fica

`Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies`

- **Password Policy**
- **Account Lockout Policy**

No domínio, as políticas de senha e bloqueio valem a partir da GPO ligada ao **domínio** (normalmente a *Default Domain Policy*).

## Conceitos

| Configuração | Efeito |
|---|---|
| Account lockout threshold | Número de senhas erradas até bloquear |
| Account lockout duration | Tempo que a conta fica bloqueada |
| Reset account lockout counter after | Tempo para zerar o contador de erros |

## Comandos de referência

```powershell
gpupdate /force          # aplicar políticas na máquina
gpresult /r              # ver quais GPOs estão aplicadas
Get-ADDefaultDomainPasswordPolicy
```

## Versão 2 (dez/2026): configuração aplicada

Editada a **Default Domain Policy** (Group Policy Management → Forest → Domains → lab.internal).

| Password Policy | Valor |
|---|---|
| Enforce password history | 5 |
| Maximum password age | 90 dias |
| Minimum password age | 1 dia |
| Minimum password length | 8 |
| Password must meet complexity requirements | Enabled |
| Store passwords using reversible encryption | Disabled |

| Account Lockout Policy | Valor |
|---|---|
| Account lockout threshold | 5 tentativas |
| Account lockout duration | 15 minutos |
| Reset account lockout counter after | 15 minutos |

Aplicada com `gpupdate /force` e testada no [caso do usuário bloqueado](05-caso-usuario-bloqueado.md).

![Política de senha](../evidencias/08-politica-senha.png)

![Política de bloqueio](../evidencias/09-politica-bloqueio.png)
