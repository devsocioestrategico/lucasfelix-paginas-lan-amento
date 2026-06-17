# Instruções para Hospedagem na Vercel / Outro Domínio

Este diretório contém uma cópia estática, autocontida e com codificação UTF-8 corrigida da página **Live de Prospecção (LVP)**. Todos os recursos essenciais (HTML, CSS, JS, imagens e fontes) foram baixados localmente para garantir o funcionamento offline e independente.

Se você for subir esta página na **Vercel** ou em outro domínio próprio, revise os seguintes pontos:

## 1. SEO e Metatags (Topo do arquivo `index.html`)
No início do arquivo `index.html`, localize e substitua a URL antiga (`https://pg.lucasfelix.com/lvp`) pela URL do seu novo domínio próprio:
- URL Canônica:
  ```html
  <link href="https://seu-dominio.com/lvp" rel="canonical"/>
  ```
- URL Open Graph:
  ```html
  <meta content="https://seu-dominio.com/lvp" property="og:url"/>
  ```

## 2. Formulários e Captura de Leads (ActiveCampaign)
O formulário de cadastro envia os leads diretamente para a conta original no ActiveCampaign através da URL absoluta de processamento (`https://rugido90401.activehosted.com/proc.php`). Isso continuará funcionando na Vercel.
- **Redirecionamento:** Acesse o painel da sua conta do ActiveCampaign e altere a URL de redirecionamento (Página de Obrigado) configurada no formulário para apontar para a sua nova URL da Vercel (ou para a página `lvp-tg`), para que os usuários não sejam redirecionados de volta para o domínio original do Lucas Felix após o cadastro.

## 3. Rastreamento e Anúncios
Os scripts analíticos (Google Tag Manager, Clarity, Facebook Pixel) presentes no HTML estão configurados com as contas do proprietário original.
- **Recomendação:** Substitua ou remova os contêineres de rastreamento no `index.html` (como `GTM-WK7832WZ`, `GTM-T2NQB9BN`, etc.) pelos seus próprios IDs de acompanhamento.

## 4. Funcionamento do Cronômetro
O cronômetro da página foi ajustado para ser dinâmico e apontar sempre para a **próxima terça-feira às 14:30 (horário de Brasília / UTC-3)**. Ele reiniciará automaticamente de 7 em 7 dias sempre que zerar. A lógica está contida localmente em `assets/js/gpages_main.js`.

## 5. Como hospedar na Vercel
Esta pasta contém apenas arquivos estáticos convencionais. Para publicar:
1. Conecte seu repositório Git à Vercel.
2. Selecione esta pasta (`lvp`) como o diretório raiz (*Root Directory*) no painel do projeto na Vercel (ou faça o deploy direto da pasta via CLI da Vercel).
3. A Vercel detectará automaticamente que é um projeto estático (`index.html` e a pasta `assets/`) e fará o deploy instantâneo, sem necessidade de configurações ou comandos de build adicionais.
