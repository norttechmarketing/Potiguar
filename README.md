# Potiguar — site institucional

Site estático (um único index.html), sem build e sem funções serverless.

## Antes de publicar
Preencher o objeto `CFG` no final do `index.html` (WhatsApp, telefone/0800, CNPJ, endereço). Campos vazios aparecem como "a confirmar".

## Medição
Eventos no dataLayer: `whatsapp_click`, `phone_click`, `form_submit`. Inserir GTM, GA4, Google Ads e Pixel do Meta no `<head>`.
