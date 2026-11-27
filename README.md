# LP 2 — Portais e Dispositivos de Leitura · Smartx

Landing page de **automação de recebimento, expedição e conferência com RFID** da Smartx.
Destino da campanha de Google Ads **03 "Portais e Dispositivos de Leitura"**, grupo **Portais e Automação RFID** (SP, MG, SC e PR; atendimento em todo o Brasil).
Palavra-chave principal: **portal rfid** (está no H1 e no título da aba).

URL final: `https://lp.smartx.com.br/portais-e-sistemas-rfid` (canonical, sitemap e robots já apontam para ela).

## Estrutura

`index.html`: página única e autocontida (HTML, CSS e JS inline). Única dependência externa: Google Fonts (Plus Jakarta Sans). Sem menu de navegação, sem botão de WhatsApp e sem formulário próprio.

Seções: topo (H1 + 3 pontos + selos) · números e logos de clientes (carrossel) · frase de autoridade + custos do erro na doca · aplicações (4) · linhas de produto (4) · tabela "qual equipamento usar" (8) · segmentos (8) · etapas do atendimento (4) + dados que o cliente pode enviar (6) · diferenciais (5) · perguntas frequentes (8, com FAQPage no JSON-LD) · faixa de CTA · cotação.

## Conversão (shortcode do plugin)

Na seção `#cotacao` há o `<div id="shortcode-cotacao">`. Cole ali o shortcode do plugin (ou o HTML que ele gera).
Enquanto o div estiver vazio, aparece um **bloco provisório** que abre um e-mail para `smartx@smartx.com.br` já com os 6 campos do cenário e as UTMs/gclid. Para trocar o e-mail, edite `CONFIG.fallbackEmail`.

## Configuração (bloco `CONFIG` no fim do `index.html`)

- `gtmId`: ID do Google Tag Manager. Vazio = não carrega.
- `privacyUrl`: política de privacidade (já com a do site).
- Eventos no `dataLayer`: `cta_click` (com `cta_local` e `produto`) e `faq_open`. UTMs, `gclid` e `keyword` ficam guardados por 90 dias.

## Cores

Tokens **provisórios** (grafite + âmbar do "X" do logo) no `:root`. Quando a Smartx enviar os hex oficiais, troque só ali.

## Imagens (`assets/`)

| Arquivo | Onde | Situação |
|---|---|---|
| `hero-portal-doca.webp` | topo | incluída |
| `linha-portais.webp`, `linha-tuneis.webp`, `linha-mesas.webp` | linhas de produto | incluídas (Sistema usa um diagrama em SVG) |
| `clientes/*.webp` | carrossel de logos (20) | incluídas |
| `aplicacao-recebimento.webp`, `aplicacao-conferencia.webp`, `aplicacao-expedicao.webp`, `aplicacao-estoque.webp` (1200×900) | cards de aplicação | **pendentes** — entram sozinhas quando o arquivo existir; suba as 4 juntas para os cards ficarem iguais |

## Pendências

- Shortcode do plugin e GTM.
- Hex oficiais de cor.
- Fotos de aplicação (4), Cabine RFID e print do sistema.
- Confirmar com o comercial: tabela de escolha, os 6 dados da cotação e as respostas da FAQ.

## Deploy

Vercel, conectada a este repositório: todo push na `main` publica em produção.
