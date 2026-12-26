# Thais Lima Eventos — Buffet

Site institucional estático da **Thais Lima Eventos**, buffet para casamentos, festas e eventos especiais em Anápolis e Goiânia (GO).

## Estrutura do projeto

```
index.html          Página única (hero, sobre, serviços, portfólio, diferenciais, depoimentos, contato, footer)
css/style.css       Estilos, animações e breakpoints responsivos (mobile ≤640px, tablet ≤1024px)
js/main.js          Interações: preloader, menu mobile, scroll suave, filtros, carrosséis, contadores, formulário
images/             Fotos reais do buffet (galeria e seção sobre) + logo TL Buffet (favicon)
```

## Seções e entry paths

- `#sobre` — apresentação, fotos `images/sobre-principal.jpg` e `images/sobre-acento.jpg`
- `#servicos` — 3 cards: Buffet Completo, Mão de Obra, Personal Chef
- `#menu` — seção "Opções de Menu": 6 cards interativos em accordion (clique para abrir e ver os itens): Buffet Completo, Finger Food, Brunch, Coffee Break, Corporativo e Festa Junina. Um card aberto por vez; cada botão usa `aria-expanded` + `aria-controls` (`menu-body-*`). Todo o texto do menu está no HTML — não há PDF para baixar.
- `#portfolio` — carrossel `#galleryTrack` com filtros por `data-grupo` (`buffet`, `festa-junina`, `personal-chef`)
- `#diferenciais` — banner com 4 diferenciais
- `#depoimentos` — carrossel `#testimonialsTrack` com 9 depoimentos reais de clientes (WhatsApp)
- `#contato` — formulário `#contactForm` (validação + máscara de telefone)
- `#footer` — contato, links, serviços

## Contato e links

- WhatsApp: `https://wa.me/5562982051296` — (62) 98205-1296
- E-mail: chefthaislima@gmail.com
- Instagram: `https://www.instagram.com/thaislimaeventos/`
- Atendimento: Anápolis e Goiânia — GO

## Formulário de contato

Ao enviar, o formulário **valida os campos e abre o WhatsApp** (`wa.me/5562982051296`) com a mensagem pré-preenchida com todos os dados (nome, e-mail, WhatsApp, tipo de evento, data e mensagem). Não há backend nem banco de dados — o site é 100% estático.

## Público

- Site publicado via **Cloudflare Pages** (projeto `thaislimaeventosbuffet`): https://thaislimeventosbuffet.pages.dev
- Deploy automático conectado ao repositório GitHub do dono (Cloudflare Pages → Settings → Git repository).
- O site também pode ser aberto localmente pelo `index.html` (preview do projeto).

## Como publicar alterações

Fluxo Git → GitHub → Cloudflare Pages (deploy automático):

```powershell
cd <pasta-do-repositorio>
git add .
git commit -m "descrição da alteração"
git push origin main
```

O Cloudflare faz o deploy em ~2 minutos. (O botão "Edit code" do Cloudflare só edita Workers, não este projeto Pages.)

## Ajustes recentes

- Título/meta da página: "Thais Lima Eventos | Buffet"
- Favicon: `images/logo-tl-buffet.png`
- Layout mobile dos cards de serviços corrigido (1 coluna no celular, 2 no tablet) — `.services-grid .service-card` usa flex-basis, por isso o breakpoint sobrescreve `flex`/`max-width` e não `grid-template-columns`.
- Nova seção `#menu` (link "Menu" no topo): cardápios clicáveis com os itens de cada menu (accordion em `js/main.js` + CSS `.menu-card*`).
- Card **Festa Junina** adicionado: Mesa típica junina (caldo de feijão, milho cozido, salgadinhos assados, cachorro-quente, pipoca de Leite Ninho, paçoca, doce de amendoim, canjica, curau, bolo de fubá e bolo de coco).
- Botão "Baixar menu em PDF" removido e arquivo `docs/menu-buffet.pdf` excluído — o conteúdo do menu foi embutido no site.

## Pendências / próximos passos

- Substituir a imagem Unsplash do banner `#diferenciais` por foto real (o hero ainda usa imagem externa)
- Adicionar fotos que falharam por 403: prato de frutas e mesa de queijos com vela
- (Opcional) Conectar domínio próprio ao Cloudflare Pages
