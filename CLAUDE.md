# HACON — website (hacon.tech)

Contexto para o Claude Code neste repositório. Leia antes de editar qualquer arquivo.

## Empresa

- Razão social: **Hoeschl Automação e Controle Ltda** (nunca "Tecnologia"). HACON é nome fantasia.
- Diretor: Annibal Hoeschl Abreu — ITA (engenharia), UFSC (mestrado em controle de sistemas), USC (MBA). Fundada em 1994.
- Produto: **PPC-GD** (Power Plant Controller para Geração Distribuída) com subsistema **SCRPI** — controlador de exportação zero multimarca para geração solar distribuída.
  - Compatível com até 30 inversores, qualquer fabricante, convivendo na mesma usina.
  - Opera em **baixa tensão (BT) e média tensão (MT)** — tratar sempre como equivalentes, nunca subordinar BT a MT.
  - Comunicação RS-485 / Modbus RTU, proteção direcional ANSI 32, comportamento fail-safe.
- Problema central que o produto resolve: restrição de injeção de energia na rede — barreira de homologação junto à distribuidora. Multimarca e BT/MT são diferenciais adicionais. Vendor lock-in de controladores proprietários do fabricante do inversor é a dor competitiva central.

## Marca

- Nome da marca: **"Zero Grid"** (nessa ordem). "Grid Zero" (ordem invertida) é do concorrente (@sistemagridzero / sistemagridzero.com.br) — nunca usar essa ordem para a HACON.
- Instagram: @haconzerogrid (principal), @sistemazerogrid (secundário).
- Voz: especializada, segura, pragmática, orientada a performance técnica. Parceira de engenharia. Frases-força: "um controlador, qualquer inversor", "o único que resolve a usina inteira".
- Proibido: mencionar Fio B, ICMS, marcas de inversores concorrentes ou soluções de terceiros.
- Vocabulário técnico/regulatório em uso: PCC, SCRPI, PPC-GD, Modbus RTU, RS-485, daisy chain, TC/TP, ANSI 32, fail-safe, watchdog, setpoint, LPI (Limite de Potência Injetável), malha de controle fechada, REN 482/687/1.059/1.098, Lei 14.300, Lei 15.269/2025, autoconsumo remoto, geração compartilhada, GD I vs GD II, inversão de fluxo, ACL, APE, CCEE, autoprodução.
- Afirmações regulatórias devem ser sempre com linguagem em condicional ("pode", "pode simplificar") — nunca garantir efeito jurídico.

## Estrutura do repositório

```
/
├── CNAME
├── README.md
├── index.html                      → landing page principal
├── controlador-grid-zero.html      → página de produto dedicada (schema Service)
├── faq.html                        → hub de perguntas frequentes
├── autor.html                      → página EEAT do autor (Annibal)
├── links.html                      → linktree-style
├── politica-de-privacidade.html
├── simulador-grid-zero.html        → versão full-page do simulador
├── widget_simulador-grid-zero.html → versão embutível do simulador
├── sitemap.xml
└── img/
    ├── annibal-abreu.jpg
    ├── controlador.webp
    ├── hacon-logo.png
    ├── inversores-a.webp
    ├── inversores-b.webp
    └── usina.webp
```

Hospedagem: GitHub Pages (domínio via CNAME → hacon.tech). O **blog** roda em WordPress na HostGator e é servido em `hacon.tech/blog` via Cloudflare Worker (proxy) — não faz parte deste repositório.

## Design system

CSS embutido em cada HTML (sem framework). Tokens principais (`:root` do `index.html`):

```css
--verde:#7DD321;       /* accent verde */
--verde-esc:#5fa717;
--verde-glow:rgba(125,211,33,.35);
--bg:#0a0f0a;           /* fundo principal */
--bg-2:#0f1710;
--card:#131c13;
--linha:rgba(125,211,33,.14);
--txt:#eaf3e6;
--txt-mut:#9fb098;
--branco:#ffffff;
--max:1160px;
```

- Tipografia: **Barlow Condensed** (headings), **Poppins** (corpo). *(index.html usa `Segoe UI`/system-ui como fallback direto no body — confirmar se há import de webfont antes de assumir Barlow/Poppins carregados globalmente.)*
- Identidade visual: verde/preto escuro, alto contraste.

## SEO / dados estruturados

- Cada página relevante tem JSON-LD: `Organization`, `WebSite`, `Service` (nunca `Product` — exigiria `offers`/`review`/`aggregateRating`), `FAQPage` quando aplicável.
- GA4: `G-QW3BS75EMP`. Eventos customizados: `gerar_lead` (envio do formulário de `seu-projeto.html` e `projeto-travado.html`) e `clique_whatsapp`.
- Google Ads conversion: `AW-947119538/MkDzCITO2W0QssvPwwM`.
- Canonical, OG tags e Twitter Card presentes no `<head>` de cada página — manter padrão ao criar/editar páginas.
- Robots.txt (fora deste repo, mas relevante) permite GPTBot, ClaudeBot, Google-Extended.
- Padrão dual-termo "Zero Grid"/"Grid Zero" em meta tags para capturar as duas variantes de busca.

## Contatos e CTAs oficiais

- WhatsApp: `+5548999606436` (link `wa.me`, evento `clique_whatsapp`)
- Pedido de proposta: `https://hacon.tech/seu-projeto.html` (evento `gerar_lead` só no envio do formulário dessa página, nunca no clique do botão que leva até ela)
- E-mail: contato@hacon.tech

## Regras de edição

- Nunca inserir nomes de clientes reais em conteúdo público — casos de uso são sempre anonimizados (ex.: "usina de 550 kW com 20 inversores").
- Correções factuais do Annibal devem ser aplicadas cirurgicamente, sem alterar o restante do conteúdo — sempre confirmar que trechos não relacionados permaneceram intactos.
- Preferência do Annibal: respostas curtas, objetivas, sem passos ou entregas não solicitadas. Consultar antes de tomar decisões de direção — não assumir sozinho.
- Antes de editar arquivos, ler o README.md do repo se ele tiver instruções adicionais de deploy/CNAME.
