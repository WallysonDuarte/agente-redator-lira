---
name: seo-para-buscadores-com-ia
description: Faz um site aparecer e ser citado nas respostas de buscadores com IA (ChatGPT, Perplexity, Gemini, Google AI Overviews) - dados estruturados, conteúdo citável, llms.txt, robots.txt para robôs de IA e medição mensal de citação. Use em AI SEO, GEO, AEO, "aparecer no ChatGPT", llms.txt, robôs de IA, AI Overview.
---

# SEO para buscadores com IA

Complementa a auditoria técnica de SEO tradicional; não a substitui. Buscador com IA só cita o que consegue rastrear, entender e confiar. Por isso a base continua sendo SEO técnico em dia (indexação, velocidade, HTML renderizado no servidor).

## Quando usar

- Pedido de "aparecer no ChatGPT / Perplexity / Gemini / AI Overviews", AI SEO, GEO ou AEO.
- Landing page, site institucional, catálogo ou blog novo, antes de publicar.
- Revisão mensal de conteúdo já publicado.
- Decisão sobre liberar ou bloquear robôs de IA no `robots.txt`.

## Procedimento

1. **Base técnica primeiro.** Confirme com a auditoria técnica de SEO que as páginas estão indexadas no Google e no Bing (parte dos buscadores com IA usa esses índices), têm `title`, `meta description`, `canonical`, sitemap e o conteúdo principal no HTML servido. Conteúdo que só aparece depois de rodar JavaScript tende a não ser lido pelos robôs de IA: prefira SSR ou geração estática nas páginas que devem ser citadas.
2. **Perguntas-alvo.** Liste de 10 a 20 perguntas (referência prática, não regra dos buscadores) reais que o público faz (atendimento, WhatsApp, busca interna, "pessoas também perguntam"). Cada pergunta aponta para uma página que a responde. Sem pergunta-alvo, não há o que medir.
3. **Conteúdo citável** em cada página-alvo:
   - resposta direta e curta (referência prática: 40 a 80 palavras) logo abaixo do título ou do subtítulo que repete a pergunta;
   - fatos verificáveis e específicos (números, prazos, preços, regiões atendidas) com a fonte ou a data, sem exagero;
   - listas, tabelas e passos numerados para comparação e processo;
   - FAQ com perguntas reais e respostas curtas e completas (nada de FAQ inventada só para marcação);
   - autoria (pessoa ou empresa responsável), data de publicação e de atualização visíveis;
   - nome da empresa, endereço e contato iguais em todo o site e nos perfis externos (Google Business Profile, redes).
4. **Dados estruturados (JSON-LD, schema.org)** por tipo de página, sempre refletindo o que está visível:
   | Página | Tipos |
   |---|---|
   | Home / institucional | `Organization` ou `LocalBusiness` (com `sameAs` dos perfis oficiais) |
   | Produto / catálogo | `Product`; `Offer` com `price` só se o preço é público (sem preço público, omitir `Offer`); conferir os campos obrigatórios na documentação de dados estruturados de produto do Google |
   | Artigo / blog | `Article` com `author`, `datePublished`, `dateModified` |
   | FAQ | `FAQPage` só com as perguntas que aparecem na página |
   | Navegação | `BreadcrumbList` |
   Valide cada página no Teste de pesquisa aprimorada do Google e no validador do schema.org. Resultado aprimorado não é garantido; a marcação vale pela clareza para as máquinas.
5. **`robots.txt` e robôs de IA.** Liberar ou bloquear é decisão comercial do dono do site; registre a decisão e a data no memory do projeto. Separe dois tipos de robô:
   - robôs de **busca e citação** (trazem visita e citação): bloquear tira o site das respostas;
   - robôs de **treinamento** (usam o conteúdo para treinar modelos): bloquear não afeta a busca tradicional;
   - acesso **a pedido do usuário** (a IA abre a página porque alguém pediu na conversa): algumas empresas declaram que esse acesso pode não seguir o `robots.txt`; confira na documentação de cada uma e avise o dono.
   Os nomes (user-agents) mudam: antes de escrever as regras, confira na documentação oficial de cada empresa (OpenAI, Anthropic, Perplexity, Google, Apple, Microsoft) e registre a URL consultada. Lembre que o AI Overviews do Google segue o `Googlebot`; o token `Google-Extended` controla outro uso e não tira o site do AI Overviews; para limitar o uso de trechos ali, os controles são os de snippet (`nosnippet`, `data-nosnippet`, `max-snippet`) ou `noindex` (conferir na documentação do Google Search). Confira também se o WAF/CDN não está bloqueando esses robôs por conta própria (regra de "bots de IA" ativada por padrão).
6. **`llms.txt` (opcional).** Arquivo Markdown na raiz (`/llms.txt`) com o nome do site, um resumo de uma linha e listas de links para as páginas mais importantes, cada link com uma frase de descrição. Siga a especificação pública em llmstxt.org. É proposta, não padrão adotado por todos os buscadores: faça só depois dos passos 1 a 5, sem conteúdo que não esteja no site, e mantenha-o junto com o sitemap.
7. **Presença externa.** Citações em IA favorecem marcas mencionadas em fontes de terceiros (diretórios do setor, imprensa, avaliações, perfis oficiais). Liste onde a marca já aparece e onde falta; nunca crie avaliação falsa nem perfil de terceiro.
8. **Medir (mensal).**
   - Painel manual: para cada pergunta-alvo, perguntar em cada IA (sessão sem login ou anônima quando possível) e registrar data, IA, citou o site (sim/não), URL citada e concorrente citado. Guardar na pasta de documentação do projeto.
   - Visitas vindas de IA no analytics: origem/referência dos domínios das IAs (por exemplo `chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `copilot.microsoft.com`); confira os domínios no relatório real antes de criar o filtro.
   - Acessos dos robôs de IA no log do servidor ou da CDN, por user-agent.
   - Search Console: o desempenho no AI Overviews vem somado ao da Web; confira se o relatório passou a separar.
   - Ferramenta paga de monitoramento de citação só com aprovação do usuário (gasto).
9. **Registrar** no history do projeto: páginas alteradas, decisão do `robots.txt`, linha de base da medição e data da próxima.

## Checklist

- [ ] Páginas-alvo indexadas no Google e no Bing, conteúdo principal no HTML servido
- [ ] 10 a 20 perguntas-alvo, cada uma ligada a uma página
- [ ] Resposta direta, fatos com fonte/data, autoria e data de atualização visíveis
- [ ] JSON-LD por tipo de página, igual ao conteúdo visível, validado
- [ ] Decisão sobre robôs de IA registrada no memory, user-agents conferidos na fonte oficial
- [ ] WAF/CDN conferido (não bloqueia o que o dono decidiu liberar)
- [ ] `llms.txt` (se adotado) só com links e resumos reais
- [ ] Linha de base da medição registrada

## Antipadrões

- Marcar no JSON-LD algo que não aparece na página (FAQ, avaliação, preço): é spam de dados estruturados.
- Texto escrito "para a IA" com repetição de palavra-chave ou instrução escondida para modelos.
- Bloquear todos os robôs de IA por padrão sem perguntar ao dono, ou liberar sem registrar a decisão.
- Prometer ao cliente posição ou citação garantida.
- Usar lista de user-agents copiada de blog sem conferir na documentação oficial.

## Critério de pronto

- Todas as páginas-alvo com resposta citável, JSON-LD validado e data de atualização.
- `robots.txt` publicado conforme a decisão registrada; robôs liberados não bloqueados pela CDN.
- Painel de medição com a primeira rodada preenchida e data da próxima rodada marcada.
- Alterações e decisão registradas no history; deploy feito pelo fluxo seguro do projeto.
