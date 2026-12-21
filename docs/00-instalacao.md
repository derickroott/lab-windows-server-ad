# Instalação e configuração básica

## VM no Hyper-V

Criada pelo assistente do Gerenciador do Hyper-V:

| Tela | Valor |
|---|---|
| Nome | DC01 |
| Geração | 2 |
| Memória | 4096 MB, memória dinâmica |
| Rede | Switch `LAB-NAT` |
| Disco | `DC01.vhdx`, 60 GB |
| Instalação | ISO do Windows Server 2025 Evaluation |

Ajustes antes de ligar: 2 processadores e pontos de verificação automáticos desligados.

## Instalação do Windows Server

- Idioma: English (United States) · formato de hora: Portuguese (Brazil) · teclado ABNT2
- Imagem: **Windows Server 2025 Standard Evaluation (Desktop Experience)**, com interface gráfica
- Sem product key: a versão de avaliação vale 180 dias

## Configuração básica (Server Manager → Local Server)

1. **Fuso horário:** a VM veio com o fuso do Pacífico (EUA). Ajustado para **(UTC-03:00) Brasília**. Num controlador de domínio isso importa: o Kerberos tolera só 5 minutos de diferença de horário.
2. **IP fixo:** a rede do lab não tem DHCP, então a VM começou com IP APIPA (169.254.x.x). Configurado:
   - IP 10.10.10.10 · máscara 255.255.255.0 · gateway 10.10.10.1
   - DNS preferido 10.10.10.10 (o próprio servidor, que vai ser o DNS do domínio) · alternativo 1.1.1.1
3. **Nome do computador** e reinício.

## Validação de rede

`tracert 8.8.8.8` a partir do DC:

| Salto | Quem é |
|---|---|
| 1 | 10.10.10.1: o notebook, gateway e NAT do lab |
| 2 | 192.168.15.1: roteador de casa |
| 3–6 | Rede da operadora (os `* * *` no meio são roteadores que não respondem ao tracert) |
| 7–10 | Rede do Google até o 8.8.8.8 |

São 10 saltos, um a mais do que a partir do notebook: o salto extra é o NAT do lab.

![tracert a partir do DC](../evidencias/02-tracert-dc01.png)

## Promoção a controlador de domínio

1. Server Manager → Manage → Add Roles and Features → **Active Directory Domain Services**.
2. **Promote this server to a domain controller** → *Add a new forest* → `lab.internal`.
3. DNS Server e Global Catalog marcados; senha DSRM definida (guardada fora do repositório).
4. O aviso de *DNS delegation* é esperado num lab sem zona pai.
5. Reinício e login como `LAB\Administrator`.

Antes da promoção foi criado um ponto de verificação (`antes-do-ad`) no Hyper-V.

![Promoção em andamento](../evidencias/03-promocao-ad.png)
