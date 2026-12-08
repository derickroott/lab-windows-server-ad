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
