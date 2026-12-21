# Compartilhamentos e permissões NTFS

> Conteúdo da versão 1 (out/2026, domínio `lab.local`). Ainda não refeito na versão 2.

## O que foi feito

- Criados **compartilhamentos de arquivos** no servidor.
- Aplicadas **permissões NTFS** por grupo e por usuário.

## Conceitos

**Permissão de compartilhamento x NTFS.** O compartilhamento controla o acesso pela rede; o NTFS controla o acesso no disco. Pela rede vale a **mais restritiva** das duas.

**Prática comum.** Compartilhamento mais aberto para usuários autenticados e o controle fino feito no NTFS, por grupo.

**Herança.** Subpastas herdam as permissões da pasta pai, a menos que a herança seja desativada.

## Comandos de referência

```powershell
Get-SmbShare                         # compartilhamentos do servidor
Get-SmbShareAccess -Name <share>     # permissões do compartilhamento
icacls D:\Dados\<pasta>              # permissões NTFS
```

## Chamado típico: "não consigo acessar a pasta"

1. Confirmar o caminho (`\\servidor\compartilhamento`).
2. Ver os grupos do usuário.
3. Comparar com as permissões do compartilhamento e do NTFS.
4. Se o grupo acabou de ser alterado, o usuário precisa fazer logoff e logon.
