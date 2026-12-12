# Planejamento — Página de serviços Cris Freitas (Micropigmentação · Ponta Porã–MS)

Base técnica: template da skill **pagina-de-beleza** (HTML/CSS/JS estático + GSAP + ScrollTrigger + Lenis), adaptado.
Diferença importante do template: **não é curso, é página de serviços** (gerar conversa/agendamento de avaliação no WhatsApp).
Então saem: conteúdo programático, preço/parcelas, certificado/kit, alunas formadas. Entram: serviços, antes/depois, como funciona o atendimento, localização.

Foco geográfico: **somente Ponta Porã–MS** (nada de Pedro Juan Caballero/Paraguai — SEO e copy).

---

## Decisões confirmadas (12/12/2026)
- WhatsApp: **5567999945382** (55 67 99994-5382).
- Hero **igual à Mayara**: foto em tela cheia, véu escuro, texto claro; resto da página claro.
- Paleta **creme + rosé + dourado, sem vinho**.
- **Sem preços**: todos os serviços com "Agendar avaliação" no WhatsApp.

## Paleta (creme + rosé + dourado, sem vinho)

| Papel | Cor |
|---|---|
| Fundo principal (claro) | creme rosado `#F8F1EE` / cartões `#FFFAF8` |
| Destaque | rosé `#C4868B` → rosé profundo `#9E5A63` |
| Seções de contraste | rosé profundo `#9E5A63` / `#7E4650` (sem vinho) |
| Véu da hero (escuro, para leitura) | rosé profundo escurecido sobre a foto P&B |
| Dourado (linhas, ícones, botão sobre fundo escuro) | `#C9A36A` / `#E8CF9F` |
| Texto | `#2B1D21` |

Tipografia: Cormorant Garamond (títulos, itálico com gradiente rosé→dourado) + Manrope (texto) + Allura (assinatura "Cris Freitas").

---

## Imagens disponíveis (17)

| Grupo | Arquivos |
|---|---|
| Foto da Cris (recortar fundo) | `565FA476-….png` |
| Cris atendendo (bastidores) | IMG_1963, IMG_1965 |
| Antes / depois (mesma cliente) | 1971 → 1972 (sobrancelha + lábios) · 1975 → 1974 (sobrancelha) |
| Sobrancelhas (micro / nanofios) | 1962, 1966 (recém-feito), 1968 ("Nanofios"), 1969, 1970, 1976 |
| Lábios (Micro Lips) | 1973, 1977, 1967 (+ 1964 close) |

Tratamento: WebP 1600/900/420, corte dos ícones do Instagram (contador "1/2", "2/2", ícone de som), recorte de fundo da Cris.
Observação: as fotos têm 1179px de largura (prints). Na hero em tela cheia no desktop ela será ampliada — o P&B + véu disfarçam bem, mas se a Cris tiver o **arquivo original** de algum resultado, fica mais nítido.

Não há fotos de **delineado** nem de **remoção a laser** → esses cards usam ícone/ilustração até chegarem fotos.

---

## Estrutura da página

### 0. Intro de entrada (igual à Mayara)
- Tela cheia, fundo vinho. 6 fotos de resultado se alternam rápido (230 ms cada) em P&B sépia com "flash" (zoom 1.22→1 + brilho), contador `01 / 06` no canto, barra de progresso dourada embaixo.
- Depois o nome surge com revelação lateral: **CRIS** / *Freitas* (itálico rosé) + "Micropigmentação · Ponta Porã–MS".
- Cortina abre do centro para as laterais (máscara), total ~3,3 s. Clique pula. Só 1× por sessão (`sessionStorage`). Desliga com "reduzir movimento".
- Os elementos da hero entram em cascata logo após a cortina.
- ⚠️ Isso substitui a regra padrão da skill ("sem efeito de entrada") — porque você pediu.

### 1. Hero (idêntica à Mayara, sem vídeo)
- Foto de resultado **em tela cheia** (candidata: IMG_1976 — close da sobrancelha com o olhar; alternativa IMG_1969).
- Foto em **P&B**; um **círculo colorido segue o cursor** e "clareia/colore" a foto (máscara radial, raio 180 px; 20vw tablet; 34vw celular). Sem mouse (celular), a luz **passeia sozinha** devagar. Clicar aumenta a luz. Cursor em mira.
- Véu em gradiente (vinho) para leitura do texto, zoom suave da foto ao entrar.
- Chip "✦ Micropigmentação em Ponta Porã–MS", H1 animado palavra a palavra, subtítulo, botão WhatsApp, dica "mova o cursor" no desktop.
- Sem menu/cabeçalho fixo (regra sua) — só o WhatsApp flutuante.

### 2. Faixa pós-hero
Selos (Avaliação individual · Atendimento em Ponta Porã · Resultado natural) + faixa de palavras gigantes vazado/cheio: *Microblading · Nanofios · Micro Lips · Delineado · Remoção a laser*.

### 3. Serviços (pasta, palavra gigante "SERVIÇOS")
4 cartões grandes com foto, título e "Ver detalhes" → âncora: Sobrancelhas · Micro Lips · Delineado · Remoção a laser. Hover com zoom e brilho que segue o mouse.

### 4. Interativo "fio a fio" (Rejane / Tata)
SVG de sobrancelha cujos fios se desenham com a rolagem: mapeamento → fios (nanofios) → resultado. Paquímetro que acompanha o cursor no desktop.

### 5. Detalhe de cada serviço (blocos alternados foto/texto, com chips)
- **Sobrancelhas** (Microblading / Nanofios): o que é, para quem, como é o procedimento.
- **Micro Lips**: cor e contorno, resultado natural.
- **Delineado**.
- **Remoção a laser**: explicação, avaliação obrigatória, número de sessões variável — **sem prometer remoção total**.
Tudo com texto curto; detalhes técnicos não confirmados ficam genéricos e entram na lista PENDENTE.

### 6. Antes e depois (comparador arrastável) — seção nova
Slider com alça (arrastar/tocar) para 1971→1972 e 1975→1974, troca por miniaturas.

### 7. Portfólio — carrossel cilíndrico 3D (Mayara) + lightbox
Todas as fotos de resultado com legenda por procedimento (Sobrancelhas / Lábios).

### 8. Lupa "de pertinho" (Sabrina)
Close com zoom 2×/3×/4× numa foto de nanofios (IMG_1968) para mostrar o fio a fio.

### 9. Como funciona (passos com linha que se preenche no scroll — Viver de IA)
1. Conversa no WhatsApp → 2. Avaliação → 3. Procedimento → 4. Cuidados e acompanhamento.

### 10. Quem é a Cris (pasta Nil, palavra gigante "CRIS FREITAS")
Foto recortada sobre arco rosé com contorno dourado, etiquetas no tronco, chips dos serviços, fotos de bastidores (1963/1965), assinatura, CTA. **Sem números/anos/certificados até a Cris confirmar.**

### 11. Autoridade (TrueFocus: *Técnica · Cuidado · Naturalidade*)
Sem contadores inventados — cards de diferenciais em vez de números (se ela mandar números reais, viram contadores).

### 12. Dúvidas (FAQ acordeão) + card de WhatsApp
Dói? Quanto tempo dura? Precisa de retoque? Como funciona a avaliação? A remoção apaga tudo? Cuidados pós. — respostas prudentes, marcadas como PENDENTE de validação.

### 13. Localização
"Atendimento em Ponta Porã–MS" com cartão do endereço (PENDENTE) e botão "Como chegar"/WhatsApp.

### 14. CTA final com parede de fotos em movimento (Elizandra)
"Seu olhar merece *esse cuidado.*" + botão XL.

### 15. Rodapé final (La Beauty) + WhatsApp flutuante
Foto em arco, botões redondos Instagram (@crisfreitas.brows) e WhatsApp.

---

## Técnico
- SEO local: title/description com "Micropigmentação em Ponta Porã–MS", schema `BeautySalon`/`LocalBusiness` (sem endereço até confirmar), OG 1200×630.
- WhatsApp com mensagem: "Olá, Cris! Vi sua página e gostaria de agendar uma avaliação." (+ mensagens específicas por serviço).
- Testes em 320 / 375 / 768 / 1440 px; sem rolagem horizontal; botões sem quebra.
- Publicação GitHub + Vercel pelo navegador **só depois do seu ok**.

## PENDENTE com a Cris (não entra na copy até confirmar)
Endereço · anos de experiência/formação · Microblading × Nanofios (mesma coisa?) · tipos de delineado · regiões e tecnologia da remoção · serviço "D..." da bio · retoque incluso? · depoimentos autorizados · autorização das fotos · valores (sugestão: "Consultar pelo WhatsApp").
