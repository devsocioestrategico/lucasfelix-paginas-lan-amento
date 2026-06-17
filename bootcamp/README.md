# Instruções para Hospedagem na Vercel / Outro Domínio

Este diretório contém uma cópia estática e autocontida da página **Bootcamp Growth Advisor**. Todos os recursos essenciais (HTML, CSS, JS, imagens e fontes) foram baixados localmente para garantir que a página abra e funcione perfeitamente de forma independente.

Se você for subir esta página na **Vercel** ou em outro domínio próprio, revise os seguintes pontos no arquivo `index.html`:

## 1. SEO e Metatags (Topo do arquivo)
No início do arquivo `index.html`, localize e substitua a URL antiga (`https://lucasfelix.com/bootcamp-spalla/`) pela URL do seu novo domínio para evitar problemas de indexação e garantir que o compartilhamento em redes sociais (WhatsApp/Facebook) funcione com o seu link:
- URL Canônica:
  ```html
  <link href="https://seu-dominio.com/bootcamp" rel="canonical"/>
  ```
- URL Open Graph:
  ```html
  <meta content="https://seu-dominio.com/bootcamp" property="og:url"/>
  ```

## 2. Rastreamento e Anúncios
Os scripts analíticos (Google Tag Manager, Clarity, Facebook Pixel) presentes no HTML estão configurados com as contas do proprietário original.
- **Recomendação:** Se você for rodar anúncios ou quiser rastrear as visitas, localize e substitua os IDs de rastreamento no `index.html` (como os contêineres `GTM-WK7832WZ`, `GTM-T2NQB9BN` ou o pixel do Facebook) pelos IDs das suas próprias contas de analytics.

## 3. Como hospedar na Vercel
Esta pasta contém apenas arquivos estáticos convencionais. Para publicar:
1. Conecte seu repositório Git à Vercel.
2. Selecione esta pasta (`bootcamp`) como o diretório raiz (*Root Directory*) no painel do projeto na Vercel (ou faça o deploy direto da pasta via CLI da Vercel).
3. A Vercel detectará automaticamente que é um projeto estático (`index.html` e a pasta `assets/`) e fará o deploy instantâneo, sem necessidade de configurações ou comandos de build adicionais.
