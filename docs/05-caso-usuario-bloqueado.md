# Caso — usuário bloqueado

Simulação do chamado mais comum de suporte N1: o usuário errou a senha várias vezes e não consegue entrar.

| Campo | Valor |
|---|---|
| Data | 20/12/2026 |
| Usuário | `ana.souza` (OU Usuarios/TI) |
| Causa | 5 senhas erradas seguidas (simulação) |
| Política aplicada | Bloqueio após 5 tentativas, por 15 minutos |
| Status | Resolvido |

## 1. Bloqueio

Política aplicada com `gpupdate /force`. Na tela de login, 5 tentativas com senha errada. Na sexta, a conta já estava bloqueada:

![Conta bloqueada](../evidencias/10-conta-bloqueada.png)

## 2. Evidência: Event Viewer, ID 4740

*Windows Logs → Security → Filter Current Log → 4740*

| Campo | Valor | O que diz |
|---|---|---|
| Account Name | ana.souza | Quem foi bloqueado |
| Caller Computer Name | DCO1 | De onde vieram as tentativas |
| Logged | 20/12/2026 21:32:39 | Quando |

Num caso real, o **Caller Computer Name** é o campo mais útil: conta que bloqueia sozinha toda hora costuma ser uma máquina ou um celular com a senha antiga salva, tentando logar sem parar.

![Evento 4740](../evidencias/12-evento-4740.png)

## 3. Desbloqueio

*Active Directory Users and Computers → Usuarios → TI → Ana Souza → Account → Unlock account*

![Desbloqueio da conta](../evidencias/11-desbloqueio.png)

## 4. Confirmação

Login com a senha provisória. Como a conta estava com *User must change password at next logon*, foi pedida a troca de senha:

![Senha alterada](../evidencias/13-senha-alterada.png)

Depois da troca, o login no DC foi negado. **Esse comportamento é esperado:** por segurança, um controlador de domínio só aceita login local de administradores. Usuários comuns entram nas estações de trabalho do domínio.

![Login de usuário comum negado no DC](../evidencias/14-login-negado-no-dc.png)

## Lições

- Desbloquear resolve o sintoma; o evento 4740 mostra a origem, que é o que evita o chamado voltar.
- Senha provisória com troca obrigatória no primeiro login é o padrão. Em produção, cada usuário recebe uma senha provisória diferente; no lab foi usada a mesma por setor.
