# Monitoramento do DC pelo Zabbix

O controlador de domínio passou a ser monitorado pelo Zabbix do [lab-noc-zabbix](https://github.com/derickroott/lab-noc-zabbix), que roda na mesma rede (`ZBX01`, 10.10.10.20).

| Item | Valor |
|---|---|
| Agente | Zabbix agent 2 (8.0), modo ativo |
| Configuração do agente | `ServerActive=10.10.10.20` · `Hostname=DC01` |
| Host no Zabbix | `DC01`, grupo Lab Servers |
| Template | Windows by Zabbix agent active |
| Coleta | 73 itens: CPU, memória, disco, rede e serviços do Windows |

![DC01 em verde no Zabbix](../evidencias/16-zabbix-hosts-dc01.png)

## O que deu errado na conexão

Dois problemas, um em cada camada:

1. **Rede:** o DC tinha internet, mas não alcançava o ZBX01. O `arp -a` não mostrava o 10.10.10.20. A causa era a máscara `255.255.255.255`, que faz o servidor achar que está sozinho na rede. Corrigida para `255.255.255.0`.

   ![Ping e ARP antes da correção](../evidencias/19-dc01-ping-arp-falha.png)

2. **Nome:** com a rede ok, o host seguiu cinza. O agente estava se apresentando como `DCO1` (o nome do Windows, com a letra O), e no Zabbix o host se chama `DC01`. No modo ativo, o Zabbix reconhece o host pelo nome que o agente envia. Corrigido deixando uma única linha `Hostname=DC01` e reiniciando o agente.

   ![agent.hostname retornando DCO1](../evidencias/20-agente-nome-dco1.png)

Detalhes do diagnóstico: [lab-noc-zabbix/docs/08-monitoramento-dc01.md](https://github.com/derickroott/lab-noc-zabbix/blob/main/docs/08-monitoramento-dc01.md).

## Serviço DNS monitorado

A descoberta de serviços do Windows criou o item do **DNS Server**, o serviço mais crítico do DC: sem ele, as estações não encontram o controlador de domínio.

![Item do serviço DNS](../evidencias/17-zabbix-item-dns.png)

## Incidente simulado: DNS parado

| Campo | Valor |
|---|---|
| Alerta | Windows: "DNS" (DNS Server) is not running |
| Severidade (Zabbix) | Average |
| Prioridade do chamado | Alta: todos os usuários do domínio afetados |
| Impacto | Sem login no domínio, GPOs sem aplicar, nomes internos sem resolver. Acesso por IP normal. |
| Ação | Serviço DNS Server iniciado pelo Services |
| Duração | 4 minutos (22:51:29 a 22:55:29) |

![Alerta e resolução do DNS parado](../evidencias/18-inc0003-dns-parado.png)

Chamado completo: [INC-0003](https://github.com/derickroott/lab-noc-zabbix/blob/main/chamados/INC-0003-dns-dc01.md).

**Lição:** a severidade vem do template e é igual para qualquer serviço parado; a prioridade depende do impacto. DNS parado num DC é prioridade alta.
