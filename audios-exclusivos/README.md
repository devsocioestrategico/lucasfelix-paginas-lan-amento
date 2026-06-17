# Instruções para Hospedagem na Vercel / Outro Domínio

Este diretório contém uma cópia estática e autocontida da página **Áudios Exclusivos (WordPress/Elementor)**. Todos os recursos essenciais (HTML, CSS, JS, imagens e fontes) foram baixados localmente para garantir o funcionamento independente.

Se você for subir esta página na **Vercel** ou em outro domínio próprio, revise os seguintes pontos no arquivo `index.html`:

## 1. SEO e Metatags (Topo do arquivo `index.html`)
Substitua a URL antiga (`https://lucasfelix.com/audios-exclusivos/`) pela URL do seu novo domínio para evitar problemas de indexação e garantir que o compartilhamento nas redes sociais exiba o seu link:
- URL Canônica:
  ```html
  <link href="https://seu-dominio.com/audios-exclusivos" rel="canonical"/>
  ```
- URL Open Graph:
  ```html
  <meta content="https://seu-dominio.com/audios-exclusivos" property="og:url"/>
  ```

## 2. Formulários e Captura de Leads (Se aplicável)
Se a página contiver formulários, as submissões continuarão funcionando por padrão (pois utilizam URLs de envio absolutas).
- **Redirecionamento:** Lembre-se de acessar o painel do seu integrador de formulários (ActiveCampaign, RD Station, etc.) e ajustar a URL de redirecionamento (Página de Obrigado) para que aponte para as suas novas URLs da Vercel após a submissão.

## 3. Rastreamento e Pixels de Anúncios
Os scripts analíticos (Google Tag Manager, Clarity, Facebook Pixel) presentes no HTML estão configurados com as contas do proprietário original.
- **Recomendação:** Substitua ou remova os contêineres de rastreamento no `index.html` (como códigos de Pixel ou contêineres `GTM-`) pelos IDs das suas próprias contas de rastreamento de anúncios.

## 4. Como hospedar na Vercel
Esta pasta contém apenas arquivos estáticos convencionais. Para publicar:
1. Conecte seu repositório Git à Vercel.
2. Selecione esta pasta (`audios-exclusivos`) como o diretório raiz (*Root Directory*) no painel do projeto na Vercel.
3. A Vercel detectará automaticamente que é um projeto estático (`index.html` e a pasta `assets/`) e fará o deploy instantâneo.
