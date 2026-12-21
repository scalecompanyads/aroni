# LPs Aroni Advocacia

Cliente: Ricardo Luis Aroni Sociedade Individual de Advocacia (Araçatuba/SP) · Squad Seals · Gestor: Edgar Passos · Webdesigner: Paulo Jr

| Pasta | LP | Demanda WAR |
|---|---|---|
| `/trabalhista-empresarial/` | Prevenção e defesa trabalhista para empresas | LP Trabalhista Empresarial |
| `/controle-improbidade/` | Direito Administrativo: consultoria, licitações e contratos, Terceiro Setor, controle e improbidade, eleitoral | LP Controle e Improbidade Administrativa |
| `/direito-eleitoral/` | Assessoria jurídica eleitoral (sem campanha por enquanto; só fotos atualizadas) | Direito Eleitoral |

## Conceito visual
Identidade tirada do logo (preto e branco, serifa gravada): hero em que o fundo da própria foto é estendido e vira o card (sem recorte), escuro na administrativa e na eleitoral, claro na trabalhista, Cormorant Garamond + Jost (fontes servidas localmente), filete com losango do logo nos rótulos e na faixa, situações em colunas com filetes, trilho no "como funciona", FAQ com filetes.

## Tracking e conversão
- GTM-5Z6N6FD9 (snippet oficial no head + noscript). O código colado no WAR era um gtag/gtm.js mal formado; foi usado só o ID.
- WhatsApp 5518996960516 em `WA_NUM`, mensagens por tema em `WA_MSG`.
- Evento `clique_whatsapp` com `cta_posicao` (header, hero, card-*, consultoria, terceiro-setor, prevencao, antes, como-funciona, sobre, faq, final, flutuante). Falta criar o acionador no GTM.

## Pendências
1. Número da OAB do Ricardo Luis Aroni (rodapé mostra nome da sociedade e CNPJ).
2. Ricardo confirmar o escopo descrito em Licitações, Consultoria e Terceiro Setor (textos escritos a partir do pedido dele, sem briefing detalhado dessas frentes).
3. Domínio do cliente: apontar para a Vercel.
4. Definir o destino da LP `/direito-eleitoral/`: manter no ar sem campanha ou redirecionar para a administrativa.

## Ajustes do cliente (19/12/2026)
- Duas LPs em uso: Direito Administrativo (única, com consultoria, Terceiro Setor e eleitoral como item) e Trabalhista Empresarial (com foco também no preventivo).
- Foco de mídia indicado pelo cliente: Licitações e Contratos (60%) e Controle e Improbidade (40%); por isso Licitações é o primeiro card.
- "Consultoria especializada" virou "consultoria em Direito Administrativo": evitar "especializada" sem título comprovado (Provimento 205/2021).
- URL `/controle-improbidade/` mantida para não quebrar links já entregues.

## Imagens
- Todas do cliente, pasta "Fotos" do Drive (Ricardo Luis Aroni 1 a 32). Os cards são detalhes dessas mesmas fotos.
- As fotos de banco anteriores saíram: eram prévias com marca d'água do Magnific.
