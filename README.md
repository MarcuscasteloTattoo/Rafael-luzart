# Rafael Luzart Tattoo

Site do tatuador Rafael Luzart: hiper-realismo de alto padrão. A página tem o banner, os projetos recentes em carrossel, o portfólio, o "Quem sou", as avaliações do Google, o valor médio de uma tatuagem e o botão de orçamento pelo WhatsApp.

É um site estático: um `index.html` e a pasta `assets/` com as fotos. Não precisa de build nem de instalação. As fontes vêm do Google Fonts.

## Testar no computador

Abra o `index.html` no navegador (dois cliques no arquivo).

## Publicar

Funciona em qualquer hospedagem de site estático. Envie o `index.html`, os ícones (`favicon-rafael.png`, `apple-touch-icon-rafael.png`, `favicon.png` e `apple-touch-icon.png`) e a pasta `assets/` juntos, mantendo a estrutura.

- **GitHub Pages:** neste repositório, vá em Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
- **Vercel ou Netlify:** importe este repositório; não há comando de build.
- **Hostinger, Locaweb e similares:** envie os arquivos para a pasta `public_html`.

## Idiomas

O site abre sempre em português. Os botões no canto superior direito (PT, EN, ES) traduzem a página inteira, inclusive a mensagem do WhatsApp. Um link terminado em `?lang=en` ou `?lang=es` já abre em inglês ou espanhol.

Os textos em inglês e espanhol ficam no objeto `I18N`, no fim do `index.html`. Ao mudar um texto em português, mude também nas duas traduções.

## Formulário de orçamento

Fica na seção final, a do valor médio. O visitante preenche nome, telefone, local do corpo, tamanho, orçamento e ideia. O botão "Quero receber meu orçamento" valida os campos, envia os dados para o webhook do Make e abre o WhatsApp com a mensagem "Rafael, acabei de me cadastrar no site, quero fazer meu orçamento." seguida das respostas, no idioma do visitante.

- **Telefone com país:** o botão com a bandeira abre a lista de países, e cada país tem a sua máscara e a sua validação. O país acompanha o idioma (PT → Brasil, EN → Estados Unidos, ES → Espanha), mas o visitante pode trocar. Trocar o país não muda o idioma.
- **Moeda do orçamento:** segue o país do telefone, só entre real, dólar, euro e franco suíço. Os números das faixas são os mesmos em qualquer moeda, só o símbolo muda: Brasil → R$; Suíça → CHF; Alemanha, Espanha, Portugal, Irlanda, França, Itália, Países Baixos e Reino Unido → €; os demais países → $.
- **Faixas atuais:** até R$ 1.500; de R$ 1.500 a R$ 2.500; de R$ 2.500 a R$ 4.000; de R$ 4.000 a R$ 6.000; acima de R$ 6.000.
- **Onde mudar:** as faixas, as opções de local do corpo e de tamanho e os países ficam no bloco `FORMULÁRIO DE ORÇAMENTO` do `index.html` (`FAIXAS`, `FAIXAS_PT_BR`, `T.pt/en/es` e `PAISES`).
- **Webhook do Make:** o endereço fica em `site.webhook`. Cada envio manda os dados para o webhook e depois abre o WhatsApp. Ele recebe `nome`, `whatsapp`, `whatsapp_numero`, `pais`, `local_do_corpo`, `tamanho`, `orcamento`, `moeda`, `ideia`, `idioma`, `data_envio` e `pagina`. Se o webhook não responder em 4 segundos, o WhatsApp abre mesmo assim. Com `site.webhook` vazio, o formulário só abre o WhatsApp.

## Onde editar

No fim do `index.html`, dentro do `<script>`, o objeto `site` guarda o conteúdo que muda com frequência:

- `estilos`: os cards do carrossel "Projetos recentes" (título, texto, foto e descrição da foto).
- `portfolio`: as fotos do portfólio, na ordem em que aparecem. Para acrescentar, coloque a foto em `assets/` e adicione `{ src: "assets/nome.webp", alt: "descrição" }`.
- `avaliacoes`: avaliações do Google (nome, tempo, texto). As que têm `foto` aparecem primeiro e abrem ampliadas ao toque.
- `whatsappBase` e `mensagemWhatsApp`: número e mensagem inicial do botão de orçamento.

Ficam direto no HTML: textos do banner, do "Quem sou" e do valor médio, a nota do Google (5,0 e 248 avaliações) e o link do Instagram.

## Fotos

- `assets/banner-2.webp`: foto do banner
- `assets/quem-sou-2.webp`: foto do "Quem sou"
- `assets/estilo-rafael-*.webp`: fotos do carrossel "Projetos recentes"
- `assets/portfolio-r*.webp`: fotos do portfólio
- `assets/avaliacao-*.webp`: fotos enviadas pelos clientes nas avaliações

As fotos do carrossel e do portfólio têm versões menores com `-480` e `-360` no nome, as fotos das avaliações têm uma com `-480`, e o banner e o "Quem sou" têm `banner-2-800.webp` e `quem-sou-2-720.webp`. O celular carrega a versão menor e o computador a maior. Ao trocar uma foto, troque as duas versões.

## Desempenho

`_headers` (Netlify e Cloudflare Pages) e `vercel.json` (Vercel) mandam o navegador guardar as fotos em cache por 1 ano. Por isso, ao trocar uma foto, use um nome de arquivo novo em vez de substituir o arquivo com o mesmo nome. No GitHub Pages esses arquivos não têm efeito.

O ícone do site usa os arquivos `favicon-rafael.png` e `apple-touch-icon-rafael.png`. Ao trocar o ícone, use um nome de arquivo novo e atualize as duas linhas `<link rel="icon">` e `<link rel="apple-touch-icon">` no `index.html`, porque o navegador guarda o ícone antigo por até uma semana.
