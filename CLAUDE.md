## Categorização editorial

Categorias (`lib/types.ts`): `indica` (Melhores Produtos), `rotina`, `tecnologia`, `atividades`,
`direitos`, `cuidador` e `saude`.

O foco do blog é PRODUTOS e rotina em casa (monetização por afiliado), tecnologia e atividades
para idosos. Os guias de `saude` (urgências, Alzheimer, alimentação) são vitrine de confiança,
com fontes oficiais e aviso médico; só publique novos se houver fonte oficial clara.

- **Melhores Produtos** (`category: "indica"`): guia de compra ("como escolher") ou análise de produto que facilita o cuidado em casa
  (barra de apoio, cadeira de banho, organizador de remédio, sensor de queda), sempre com
  link de afiliado Amazon, `kind: "review"` e nota por critério.
- As demais são guias informativos, sem link de compra.

O padrão editorial completo está em `docs/padrao-editorial.md`. Leia antes de escrever.

## Regras de segurança do conteúdo (saúde é YMYL)

- O site informa e orienta. Nunca diagnostica, nunca indica dose de medicamento, nunca
  promete cura e nunca substitui consulta.
- Artigo de urgência ou sintoma começa com aviso de quando ligar para o SAMU (192).
- Toda afirmação clínica tem fonte oficial (Ministério da Saúde, OMS/OPAS, SBGG, Abraz,
  Anvisa, gov.br). Todo link externo é aberto e conferido antes de entrar.
- Nunca invente revisor médico. `author.reviewer` em `lib/author.ts` fica vazio até existir
  um profissional real (nome + registro); com ele vazio, o selo de revisão não aparece.

## Imagens de capa: a que melhor se encaixa

Regra permanente do usuário: use a foto que MELHOR se encaixa no artigo, de qualquer fonte. Procure
primeiro no Wikimedia Commons (`node scripts/wikimedia-image.mjs`), mas escolha a melhor entre as fontes
(Commons, Unsplash, Pexels/Pixabay). Só licenças livres e sempre com crédito (autor, licença e link).
Detalhes em `docs/rotinas/comum.md`.

## Imagens de produto (categoria Indica)

Nunca usar gerador de imagem por IA para capa ou foto de produto: a IA erra marca e logo.
Use foto oficial do fabricante em `public/images/products/`, referenciada por `coverImage`,
e `node scripts/build-product-cover.mjs <entrada> <saida>` para fotos verticais.

## Botão de compra (categoria Indica)

```html
<div class="buy-btn">
  <a href="https://www.amazon.com.br/dp/<ASIN>?tag=saudenaminhavida-20" rel="sponsored noopener noreferrer" target="_blank">Comprar <Produto> agora ↗</a>
</div>
```

A tag de afiliado do site é `saudenaminhavida-20` (ver a seção "Tag de afiliado Amazon").

## Tag de afiliado Amazon

Tag de afiliado Amazon: saudenaminhavida-20

(Se um dia esta linha voltar a dizer PENDENTE, nenhuma rotina publica link de compra.)

## Escopo: só tema de leigo

O site não tem médico por trás e não finge ter. Só publicamos temas que um leigo pode fazer com
curadoria, experiência e fonte oficial (produtos, casa e rotina, tecnologia, atividades, direitos
e burocracia, dia a dia do cuidador). Nada de sintoma, doença, tratamento, remédio, dose, primeiros
socorros ou promessa terapêutica. Os 9 guias da categoria `saude` ficam com `noindex: true` e não
crescem. Detalhes em `docs/padrao-editorial.md` (seção 0).

**"Saúde e Urgências" fora do menu (01/12/2026, decisão do dono):** a categoria `saude` não aparece
no cabeçalho, no menu do celular, no rodapé, nos chips, na lista lateral nem em "O que cobrimos",
até o site ter revisor profissional de saúde. As páginas continuam no ar. Quem controla é
`HIDDEN_FROM_NAV` / `navCategories` em `lib/types.ts`: nenhuma rotina tira `saude` dessa lista,
troca `navCategories` por `categories` nesses componentes nem cria link de menu para a categoria.

## Rotina editorial diária (mesma estratégia do Portal da IA)

Meta: pelo menos 10 comparativos + 10 reviews de produto único por dia na Amazon e mais 10 + 10 na Shopee (estilo do Portal da AI, pedido do dono em 16/10) mais 10 guias, em quatro rodadas intercaladas (guias, produtos, guias, produtos), mais as notícias. Seis rotinas automáticas, cada uma com roteiro em `docs/rotinas/` (leia `comum.md` antes):

- **10 guias por dia** (`docs/rotinas/artigos.md`, 2 rodadas de 5: 06:07 e 13:07 Brasília): guias informativos das categorias
  `rotina`, `tecnologia`, `atividades`, `direitos` e `cuidador`. Sem link de afiliado.
- **20 produtos por dia** (`docs/rotinas/indica.md`, 2 rodadas de 10: 09:37 e 17:37 Brasília): sempre `category: "indica"`, 5
  comparativos (2 ou 3 produtos) + 5 reviews de produto único real (ASIN conferido por busca na Amazon Brasil), SÓ de marcas
  conhecidas com site oficial (ficha técnica e foto oficial do fabricante), link de afiliado (tag
  `saudenaminhavida-20`). A página da Amazon não abre no ambiente: o preço e a nota de compradores vêm de busca na
  internet inteira (não só da Amazon), como "faixa de preço consultada em dd/mm/aaaa", com pelo menos 2 fontes; sem
  fonte, "Consulte na Amazon" (pedido do dono em 16/10). Sem produto viável, a rodada termina em silêncio.
- **20 produtos da Shopee por dia** (`docs/rotinas/shopee.md`, 2 rodadas de 10: 11:37 e 15:37 Brasília, em adição à Amazon): mesmas regras da rotina de
  produtos, só Shopee Mall com marca conhecida e ficha oficial, link de afiliado `offerLink` da API de Afiliados da Shopee, preço e nota vindos da própria
  Shopee. As credenciais (`SHOPEE_APP_ID`, `SHOPEE_SECRET`) ficam FORA do repositório; nunca as comite.
- **Notícias do dia com fonte** (`docs/rotinas/noticias.md`, a cada 2 horas, sem teto por rodada): fatos
  do dia verificáveis sobre benefícios, golpes, regulação e produtos, com `sourceUrl` conferida.
- **Manutenção diária** (`docs/rotinas/manutencao.md`): checa e corrige erros (build, lint, links
  quebrados, imagens, regras de afiliado) e faz a checagem de segurança do site (npm audit, segredos,
  cabeçalhos, rotas de API). Sem defeito, termina em silêncio.

Todas validam (`check:content`, `lint`, `build`), abrem PR para a branch de produção e mesclam por
squash sozinhas (autorizado pelo usuário, como no Portal da IA).

## Deploy

Vercel (a configurar). Domínio previsto: `www.saudenaminhavida.com.br`. O workflow do GitHub
Pages é só preview auxiliar.

@AGENTS.md
