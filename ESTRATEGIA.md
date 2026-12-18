# LPs Aroni Advocacia

Cliente: Ricardo Luis Aroni Sociedade Individual de Advocacia (Araçatuba/SP) · Squad Seals · Gestor: Edgar Passos · Webdesigner: Paulo Jr

| Pasta | LP | Demanda WAR |
|---|---|---|
| `/trabalhista-empresarial/` | Defesa trabalhista para empresas | LP Trabalhista Empresarial |
| `/controle-improbidade/` | Tribunal de Contas, improbidade, PAD, cassação | LP Controle e Improbidade Administrativa |
| `/direito-eleitoral/` | Assessoria jurídica eleitoral | Direito Eleitoral |

## Conceito visual
Identidade tirada do logo (preto e branco, serifa gravada): hero claro em que a parede das fotos reais vira o fundo (sem recorte), Cormorant Garamond + Jost (fontes servidas localmente), filete com losango do logo nos rótulos e na faixa, situações em colunas com filetes, trilho no "como funciona", FAQ com filetes.

## Tracking e conversão
- GTM-5Z6N6FD9 (snippet oficial no head + noscript). O código colado no WAR era um gtag/gtm.js mal formado; foi usado só o ID.
- WhatsApp 5518996960516 em `WA_NUM`, mensagens por tema em `WA_MSG`.
- Evento `clique_whatsapp` com `cta_posicao` (header, hero, card-*, antes, como-funciona, sobre, faq, final, flutuante). Falta criar o acionador no GTM.

## Pendências
1. Número da OAB do Ricardo Luis Aroni (rodapé mostra nome da sociedade e CNPJ).
2. Fotos de banco: Freepik (licença gratuita); conferir atribuição no rodapé se o cliente quiser manter a licença free.
3. Domínio do cliente: apontar para a Vercel.
