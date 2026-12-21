# Evidências

Prints da versão 2 (dez/2026). Todos com o mesmo tamanho (1280×800) e sem senhas ou dados pessoais.

| Arquivo | O que mostra |
|---|---|
| `01-local-server.png` | Server Manager: nome, domínio lab.internal, IP 10.10.10.10 e fuso de Brasília |
| `02-tracert-dc01.png` | tracert do DC até o 8.8.8.8, passando pelo NAT do lab |
| `03-promocao-ad.png` | Promoção a controlador de domínio em andamento |
| `04-ous.png` | OUs Usuarios (TI, Financeiro, RH), Grupos e Computadores |
| `05-usuarios-ti.png` | Usuários da OU TI |
| `06-grupos.png` | Grupos GP_TI, GP_Financeiro e GP_RH |
| `07-membros-gp-ti.png` | Membros do GP_TI |
| `08-politica-senha.png` | Password Policy na Default Domain Policy |
| `09-politica-bloqueio.png` | Account Lockout Policy |
| `10-conta-bloqueada.png` | Conta bloqueada depois de 5 senhas erradas |
| `11-desbloqueio.png` | Unlock account no AD |
| `12-evento-4740.png` | Evento 4740 do bloqueio no Event Viewer |
| `13-senha-alterada.png` | Troca de senha no primeiro login |
| `14-login-negado-no-dc.png` | Login de usuário comum negado no DC (comportamento esperado) |
| `15-boot-dvd-falhou.png` | Boot pelo DVD falhou (tecla não apertada a tempo) |
| `16-zabbix-hosts-dc01.png` | Hosts do Zabbix com o DC01 em verde e 73 itens coletando |
| `17-zabbix-item-dns.png` | Item do serviço DNS Server criado pela descoberta |
| `18-inc0003-dns-parado.png` | Alerta do DNS parado e resolução 4 minutos depois |
| `19-dc01-ping-arp-falha.png` | Ping ao Zabbix sem resposta e ARP sem o 10.10.10.20 (máscara errada) |
| `20-agente-nome-dco1.png` | `agent.hostname` retornando `DCO1` |
