<h1 align="center">Ronald Lopes</h1>

<p align="center">
  Desenvolvedor backend e full stack<br>
  PostgreSQL, TypeScript, Next.js e agentes de IA no WhatsApp
</p>

<p align="center">
  <a href="https://wa.me/5574981237752">WhatsApp</a>
  &nbsp;·&nbsp;
  <a href="#projetos">Projetos</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/iTristaoo/debugging-notes">Problemas que investiguei</a>
</p>

<br>

<a href="https://github.com/iTristaoo/multi-tenant-crm"><img src="assets/crm-telas.png" alt="Telas de conversas e de funil do CRM, com dados inventados" width="100%"></a>

<p align="center"><em>O CRM em que trabalho hoje, com dados inventados. Design e desenvolvimento da nossa equipe.<br>Eu cuido do banco, do servidor, das integrações e das telas funcionando.</em></p>

## Projetos

<table>
<tr>
<td width="50%" valign="top">

### [CRM multi-tenant](https://github.com/iTristaoo/multi-tenant-crm)

Conversas, funil, agenda, disparos e suporte. Três níveis de acesso conferidos no banco e 3.150 testes automatizados.

<em>Next.js, PostgreSQL, Supabase</em>

</td>
<td width="50%" valign="top">

### [Desempenho do CRM](https://github.com/iTristaoo/crm-performance-case)

A mudança feita por um colega levava 14,4 s para aparecer na tela. Hoje leva 1,4 s. Inclui o que tentei e não funcionou.

<em>PostgreSQL, Realtime, Playwright</em>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [CRM de WhatsApp do zero](https://github.com/iTristaoo/whatsapp-crm-from-scratch)

Webhook, fila de envio, cadência e agenda. O envio de uma mensagem caiu de quase 1 minuto para cerca de 1 segundo.

<em>Edge Functions, pg_cron, Next.js</em>

</td>
<td width="50%" valign="top">

### [Recepcionista de IA](https://github.com/iTristaoo/ai-receptionist-clinics)

Agente no WhatsApp que entende texto, áudio e imagem, agenda consultas e para quando um atendente assume.

<em>n8n, OpenAI, PostgreSQL</em>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Do anúncio à venda](https://github.com/iTristaoo/clinic-revenue-dashboard)

Painel que cruza Meta Ads, CRM e atendimento para mostrar o retorno de cada anúncio.

<em>Next.js, Supabase, Meta Graph API</em>

</td>
<td width="50%" valign="top">

### [Sonidata](https://github.com/iTristaoo/sonidata)

Modem por áudio. Transmite arquivos por uma chamada de voz, e o arquivo chega idêntico do outro lado.

<em>Python, FSK, Reed-Solomon</em>

</td>
</tr>
</table>

<details>
<summary>Mais 9 projetos</summary>

<br>

| | |
|---|---|
| [meta-capi-whatsapp](https://github.com/iTristaoo/meta-capi-whatsapp) | envia agendamentos e vendas para a API de Conversões da Meta |
| [clinic-onboarding-engine](https://github.com/iTristaoo/clinic-onboarding-engine) | cria o ambiente de um cliente novo com um comando, e por que hoje eu faria com um SDK |
| [rag-knowledge-base](https://github.com/iTristaoo/rag-knowledge-base) | busca semântica com pgvector |
| [ai-scheduling-tools](https://github.com/iTristaoo/ai-scheduling-tools) | ferramentas de agenda usadas pelo agente |
| [ai-followup-automation](https://github.com/iTristaoo/ai-followup-automation) | retomada de contatos parados |
| [ai-sdr-whatsapp](https://github.com/iTristaoo/ai-sdr-whatsapp) | qualificação de leads |
| [meta-ads-attribution](https://github.com/iTristaoo/meta-ads-attribution) | liga cada lead ao anúncio de origem |
| [multitenant-clinic-dashboard](https://github.com/iTristaoo/multitenant-clinic-dashboard) | painel de configuração do agente |
| [n8n-observability](https://github.com/iTristaoo/n8n-observability) | alerta de falha em workflows |

</details>

## Problemas que investiguei

| O que aparecia | O que era |
|---|---|
| [A mensagem levava quase 1 minuto para sair](https://github.com/iTristaoo/debugging-notes#1-a-mensagem-demorava-quase-1-minuto-para-sair) | conexões presas, função longe do banco e um espaço sobrando numa variável |
| [A permissão deixava passar quem não devia](https://github.com/iTristaoo/debugging-notes#2-a-permissão-deixava-passar-por-causa-de-um-null) | um `NULL` dentro de um `IF` no Postgres |
| [Os testes passavam e em produção dava 403](https://github.com/iTristaoo/debugging-notes#3-os-testes-passavam-e-em-produção-dava-403) | nenhum teste cobria o acesso herdado |
| [A otimização parecia ter piorado](https://github.com/iTristaoo/debugging-notes#4-a-otimização-parecia-ter-piorado) | a métrica estava errada, o código não |
| [O modal pulava só em alguns monitores](https://github.com/iTristaoo/debugging-notes#5-o-modal-pulava-mas-só-em-alguns-monitores) | o espaço da barra de rolagem |

## Como uso IA para programar

Uso o Claude Code todo dia, e ele escreve boa parte do código. O problema, o desenho e a decisão de publicar são meus.

Cada mudança começa com uma especificação curta e só entra depois de passar por tipos, regras de arquitetura, testes e uma prova na tela real. Mudança de banco precisa também de um script para desfazer. Mantenho skills e agentes próprios com as regras do projeto.

## Tecnologias

<img src="https://skillicons.dev/icons?i=postgres,supabase,ts,nodejs,nextjs,react,python&theme=light" alt="PostgreSQL, Supabase, TypeScript, Node.js, Next.js, React e Python" height="44">

Também: Deno, n8n, OpenAI, pgvector, Playwright, API do WhatsApp e Meta Graph API.
