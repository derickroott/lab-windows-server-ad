# Problemas e soluções

| Problema | Causa | Solução |
|---|---|---|
| ISO baixado não instalava o Windows | Era o ISO de **idiomas e recursos opcionais** (`..._LOF_PACKAGES_OEM.iso`), não o de instalação | Baixar o ISO certo (`..._SERVER_EVAL_x64FRE_en-us.iso`) pelo link "Baixe o ISO" |
| *"The boot loader failed"* no DVD | A mensagem *Press any key to boot from CD or DVD* passou sem tecla | Clicar na janela da VM, reiniciar e apertar Espaço logo no início |
| Relógio da VM 5 horas atrasado | Fuso do Pacífico (EUA) de fábrica | Ajustar para (UTC-03:00) Brasília antes da promoção |
| Sem rede: `Media disconnected` e *General failure* no ping | Adaptador da VM **não conectado** a nenhum switch (padrão do assistente) | Configurações da VM → Adaptador de Rede → switch `LAB-NAT` |
| Ctrl+Alt+Del abria a tela do notebook | O atalho é capturado pelo sistema do host | **Ctrl+Alt+End**, ou menu Ação → Ctrl+Alt+Delete na janela da VM |
| Usuário comum não consegue entrar no DC | Proteção padrão: só administradores fazem login local num controlador de domínio | Comportamento esperado; usuários entram nas estações do domínio |

## Diagnóstico por camadas: `Media disconnected`

```
Ethernet adapter Ethernet:
   Media State . . . . . . . . . . . : Media disconnected
```

A primeira linha do `ipconfig` já apontou a camada física: o "cabo" virtual da VM não estava ligado. Não adiantava mexer em IP ou DNS antes disso.

![Boot pelo DVD falhou](../evidencias/15-boot-dvd-falhou.png)

## Nome do servidor: `DCO1`

Na hora de renomear, foi digitada a **letra O** no lugar do zero: o servidor ficou `DCO1`, e não `DC01`. O erro só apareceu depois da promoção, na tela de login (*"Type DCO1\local user name"*).

Decisão: **manter e documentar**. Tudo funciona igual, porque clientes e monitoramento usam IP e domínio. Renomear um controlador de domínio exige um procedimento próprio, por isso, em produção, o padrão de nomenclatura se confere **antes** da promoção.

## Senha

A senha do Administrator quase foi perdida. Desde então, toda senha do lab vai para um gerenciador de senhas no momento em que é criada, e nenhuma fica neste repositório.
