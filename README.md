<div align="center">
  <img src="./assets/banner.svg" alt="Matheus D. Alves — Desenvolvedor Full Stack" width="100%">
</div>

<p align="center">
  <a href="mailto:mdamatheus1223@gmail.com"><img src="https://img.shields.io/badge/E--mail-mdamatheus1223%40gmail.com-34D399?style=flat-square&logo=gmail&logoColor=white&labelColor=0B0F14"></a>
  <a href="https://www.linkedin.com/in/matheus-duarte-9204013a2"><img src="https://img.shields.io/badge/LinkedIn-conectar-22D3EE?style=flat-square&logo=linkedin&logoColor=white&labelColor=0B0F14"></a>
  <a href="https://mvtheusd.github.io"><img src="https://img.shields.io/badge/Portf%C3%B3lio-mvtheusd.github.io-9BA9B7?style=flat-square&logo=googlechrome&logoColor=white&labelColor=0B0F14"></a>
  <img src="https://img.shields.io/badge/Belo%20Horizonte-MG,%20Brasil-5A6B7C?style=flat-square&logo=googlemaps&logoColor=white&labelColor=0B0F14">
</p>

<p align="center">
  <a href="https://github.com/mvtheusd/erp-crm-estudo-de-caso"><img src="https://img.shields.io/badge/%F0%9F%93%8A%20Estudo%20de%20caso-ERP%2FCRM%20em%20produ%C3%A7%C3%A3o%20%C2%B7%201.785%20commits-34D399?style=for-the-badge&logoColor=0B0F14&labelColor=0B0F14"></a>
</p>

---

## Sobre

Desenvolvedor full stack em Belo Horizonte, cursando **ADS na Una**.

Trabalho todo dia num **ERP/CRM em produção** de uma distribuidora — o sistema que a
empresa inteira usa para vender, faturar, cobrar e despachar. Não é projeto de estudo:
tem nota fiscal saindo para a SEFAZ, boleto sendo registrado, frete sendo cotado e
telefone tocando. Quando quebra, alguém liga.

É esse tipo de software que eu gosto de fazer: **o que fica de pé sozinho e alguém depende
dele para trabalhar.**

**Disponível para oportunidades** — presencial em BH, híbrido ou remoto.

---

## O que eu construí

### ERP/CRM de distribuidora — em produção, 24/7

O sistema central da operação: vendas, financeiro, fiscal, logística e atendimento
num lugar só.

`Python` `Django` `Django Channels` `Celery` `MySQL` `Redis` `Meilisearch` `JavaScript`

| Módulo | O que resolve |
|---|---|
| **Emissão fiscal** | NF-e integrada à SEFAZ, com validação, contingência e DANFE em PDF |
| **Logística** | Cotação de frete direto nas APIs dos Correios, Jadlog e Jamef |
| **Financeiro** | PIX, boleto e MercadoPago; conciliação bancária e contas a receber |
| **Busca** | Catálogo indexado no Meilisearch — resposta em milissegundos sobre dezenas de milhares de itens |
| **Tempo real** | WebSockets (Channels) para notificação e atendimento simultâneo |
| **Assíncrono** | Celery e Redis para tarefas pesadas: NF-e, e-mail, relatório, importação |

**Escala do que mantenho:** 219 models · 1.378 views · 492 migrations · 219 mil linhas
de Python · 72 mil de JavaScript · 391 templates · 12 apps Django

**1.785 commits meus em 145 dias de trabalho**, de 24/01/2026 a 01/09/2026 — oito meses
seguidos, nenhum mês vazio.

> 📊 **[Estudo de caso completo →](https://github.com/mvtheusd/erp-crm-estudo-de-caso)**
> Os números acima, mês a mês, com o comando `git` que reproduz cada um — e as decisões
> técnicas por trás de cada módulo.

---

### Telefonia integrada ao CRM

Um PBX **Asterisk** conversando com o Django. O telefone toca e a ficha do cliente
já abre na tela do vendedor.

- URA que identifica quem está ligando e roteia pelo histórico do cliente
- **Softphone WebRTC** no navegador — atender sem aparelho na mesa
- Gravação de chamadas arquivada e vinculada ao cliente
- Autenticação em dois fatores **por ligação**, com voz sintetizada (TTS)

`Asterisk` `AGI` `AMI` `WebRTC` `SIP` `Python`

---

### Atendimento por WhatsApp dentro do sistema

Caixa de entrada multiatendente, em tempo real, integrada à **Cloud API oficial da Meta**.

- Fila de conversas com transferência entre vendedores
- Histórico da conversa preso ao cadastro do cliente
- Disparo por template aprovado para avisos automáticos
- Sincronização em tempo real via WebSocket

---

### Automação que tira trabalho manual da mesa

- **OCR de guias fiscais** com Tesseract — leitura automática do que era digitado à mão
- Geração de PDF com WeasyPrint e ReportLab (DANFE, relatório, etiqueta, catálogo)
- Rotinas agendadas de importação, conciliação e sincronização
- Assinatura digital de documentos

---

## Stack

**Linguagens**

![Python](https://img.shields.io/badge/Python-0B0F14?style=flat-square&logo=python&logoColor=34D399)
![JavaScript](https://img.shields.io/badge/JavaScript-0B0F14?style=flat-square&logo=javascript&logoColor=F7DF1E)
![HTML5](https://img.shields.io/badge/HTML5-0B0F14?style=flat-square&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-0B0F14?style=flat-square&logo=css3&logoColor=1572B6)
![SQL](https://img.shields.io/badge/SQL-0B0F14?style=flat-square&logo=mysql&logoColor=22D3EE)

**Backend**

![Django](https://img.shields.io/badge/Django-0B0F14?style=flat-square&logo=django&logoColor=44B78B)
![DRF](https://img.shields.io/badge/Django%20REST-0B0F14?style=flat-square&logo=django&logoColor=A30000)
![Celery](https://img.shields.io/badge/Celery-0B0F14?style=flat-square&logo=celery&logoColor=37814A)
![Channels](https://img.shields.io/badge/WebSockets-0B0F14?style=flat-square&logo=socketdotio&logoColor=F0F6FC)

**Dados e busca**

![MySQL](https://img.shields.io/badge/MySQL-0B0F14?style=flat-square&logo=mysql&logoColor=4479A1)
![Redis](https://img.shields.io/badge/Redis-0B0F14?style=flat-square&logo=redis&logoColor=FF4438)
![Meilisearch](https://img.shields.io/badge/Meilisearch-0B0F14?style=flat-square&logo=meilisearch&logoColor=FF5CAA)

**Ambiente**

![Linux](https://img.shields.io/badge/Linux-0B0F14?style=flat-square&logo=linux&logoColor=FCC624)
![Nginx](https://img.shields.io/badge/Nginx-0B0F14?style=flat-square&logo=nginx&logoColor=009639)
![Git](https://img.shields.io/badge/Git-0B0F14?style=flat-square&logo=git&logoColor=F05032)
![Asterisk](https://img.shields.io/badge/Asterisk-0B0F14?style=flat-square&logo=asterisk&logoColor=F68F1E)

---

## Como eu trabalho

**Entrego coisa que roda.** Prefiro a funcionalidade inteira funcionando a três pela
metade. Sistema em produção não perdoa meio caminho.

**Vou até o fim do problema.** Se o bug está na integração, eu leio a documentação da
API. Se está no servidor, eu entro nele. Se está no banco, eu abro o EXPLAIN.

**Escrevo para quem vem depois.** Código que só eu entendo é dívida, não entrega.

---

## Contato

Estou aberto a oportunidades como **desenvolvedor Python/Django** ou **full stack**.

<p align="left">
  <a href="mailto:mdamatheus1223@gmail.com"><img src="https://img.shields.io/badge/Falar%20comigo%20por%20e--mail-34D399?style=for-the-badge&logo=gmail&logoColor=0B0F14"></a>
  <a href="https://www.linkedin.com/in/matheus-duarte-9204013a2"><img src="https://img.shields.io/badge/LinkedIn-22D3EE?style=for-the-badge&logo=linkedin&logoColor=0B0F14"></a>
</p>

<div align="center">
  <sub>Belo Horizonte, MG · Brasil</sub>
</div>
