# Prompt para o Lovable: "Biblioteca Bíblica — Los 4 Evangelios Explicados"

Base: os 4 criativos, as 2 pastas do Drive (7 produtos principais + 4 bônus, todos PDF em espanhol) e a pasta de mockups.
As imagens ficam no repositório `lp-evangelios-explicados` do GitHub (cópia local em `lp-evangelios-explicados/`), e o prompt usa as URLs de lá. Não precisa anexar nada no Lovable.

## Checklist antes de colar
- [ ] Subir o repositório no GitHub como **público** e trocar `querofazer02-cloud` pelo seu usuário em todas as URLs (buscar e substituir)
- [ ] Confirmar o preço: usei **$6,90** (o do criativo 3)
- [ ] Confirmar os dias de garantia: usei **7 días**
- [ ] Trocar `LINK_CHECKOUT` pelo link real do checkout
- [ ] Trocar `NOMBRE_DEL_SITIO` (rodapé) pelo nome que vai aparecer

## Como colar
Mande o **Prompt 1** e, quando o Lovable terminar, mande o **Prompt 2**.

---

## Prompt 1

```
Crie uma landing page de vendas de uma página só (sem menu), mobile first, com todo o texto em ESPANHOL, para um pacote de e-books em PDF chamado "Biblioteca Bíblica: Los 4 Evangelios Explicados Versículo por Versículo". Público: cristianos, predicadores, pastores y líderes de iglesia de América Latina. Preço em dólar, pagamento único.

IMAGENS (use exatamente estas URLs, não gere imagens nem use banco de imagens)
Base: https://raw.githubusercontent.com/querofazer02-cloud/lp-evangelios-explicados/main
- Anúncios (só referência visual, não exibir na página): /criativos/criativo-1.jpg, /criativos/criativo-4.jpg
- Mockups 3D com fundo transparente (PNG): /mockups/mateo.png, /mockups/marcos.png, /mockups/lucas.png, /mockups/juan.png, /mockups/exegesis.png, /mockups/historia.png
- Capas planas (JPG): /capas/comunicacion.jpg

REFERÊNCIA VISUAL
Abra os 2 anúncios acima. A página precisa parecer continuação deles:
- Fundo marrom-escuro com textura de pergaminho/couro envelhecido (#1E130D a #3A2418, com ruído sutil e vinheta nas bordas)
- Títulos em serifa clássica dourada: fonte "Cinzel" para títulos em caixa-alta e "Cormorant Garamond" para títulos em caixa normal; corpo de texto em "Lora". Dourado: degradê de #F5D27A a #C9952E; texto claro: #F3E6CC
- Seções alternadas: escuras (couro) e claras (pergaminho #EADBBE com texto #2B1A12)
- Checks dourados nas listas
- Botão CTA: pílula grande em degradê dourado (#F7D774 → #D9A42A), texto marrom-escuro #2B1A12 em negrito, sombra suave, leve brilho no hover. Largura cheia no mobile. Texto padrão: "QUIERO MI BIBLIOTECA BÍBLICA". Todos rolam suavemente até #oferta
- Selo de preço: círculo verde (#5DBB2F → #3E8E1C) com texto "SOLO $6,90", como no anúncio
- Os mockups 3D já são livros com sombra e fundo transparente: exibir direto, sem moldura. As capas planas (JPG) vão dentro de moldura de tablet (borda escura arredondada, sombra forte), como nos anúncios
- Componentes shadcn/ui, ícones lucide-react, animações discretas de entrada no scroll (respeitar prefers-reduced-motion)

SEÇÃO 1 — HERO (escura)
- Faixa fina no topo, fundo dourado, texto marrom: "Acceso inmediato · Material digital en PDF"
- Sobretítulo pequeno em Cinzel: "UNA BIBLIOTECA BÍBLICA EN TUS MANOS"
- Título H1 (Cinzel, "BIBLIA" bem maior em dourado): "Comprende la BIBLIA versículo por versículo"
- Subtítulo: "Desde Mateo hasta Juan, explicado de forma clara y profunda. Más guías prácticas para estudiar, preparar y predicar sermones."
- Lista com check: "Contexto bíblico" / "Explicación versículo por versículo" / "Interpretación clara"
- Composição visual: os 4 mockups dos Evangelios (mateo, marcos, lucas, juan) agrupados e sobrepostos, os do meio à frente e maiores, com brilho dourado suave atrás e o selo verde "SOLO $6,90" no canto
- Botão CTA
- Microtexto abaixo do botão: "Pago único · Acceso inmediato por e-mail · Garantía de 7 días"

SEÇÃO 2 — IDENTIFICAÇÃO (clara, pergaminho)
- Título: "¿Lees la Biblia y sientes que te falta el contexto?"
- 4 cards com ícone:
  "Lees un pasaje y no sabes quién lo escribió, para quién ni por qué."
  "Encuentras versículos difíciles y no sabes cómo interpretarlos."
  "Tienes que preparar una prédica o un estudio y no sabes por dónde empezar."
  "Quieres enseñar la Palabra con seguridad, sin sacar los versículos de su contexto."
- Frase de destaque em bloco escuro, título Cinzel dourado: "CADA VERSÍCULO TIENE UN CONTEXTO." + subtítulo "Comprende mejor el mensaje antes de enseñarlo."

SEÇÃO 3 — LOS 4 EVANGELIOS (escura)
- Etiqueta: "MATERIAL PRINCIPAL"
- Título: "Los 4 Evangelios explicados versículo por versículo"
- Subtítulo: "Más de 1.600 páginas que recorren cada capítulo de Mateo, Marcos, Lucas y Juan, con explicación clara de cada versículo."
- Grid de 4 cards (1 coluna no mobile, 2 no tablet, 4 no desktop), cada um com o mockup 3D do livro, nome, nº de páginas e uma linha:
  Evangelio de Mateo — 437 páginas — "Jesús, el Rey y Mesías prometido que cumple las profecías."
  Evangelio de Marcos — 295 páginas — "Jesús, el Siervo que vino a servir y dar su vida."
  Evangelio de Lucas — 490 páginas — "Jesús, el Salvador de todos, especialmente de los marginados."
  Evangelio de Juan — 423 páginas — "Jesús, la Palabra eterna, para que creas y tengas vida."
- Bloco "En cada Evangelio encontrarás:" em 2 colunas com check:
  Autoría; Fecha de composición; Destinatarios; Contexto histórico; Propósito del libro; Temas principales; Características literarias y teológicas; Versículo clave; Esquema estructurado del libro; Aplicaciones espirituales prácticas; Explicación capítulo por capítulo, versículo por versículo
- Botão CTA

SEÇÃO 4 — GUÍAS DE ESTUDIO Y PREDICACIÓN (clara, pergaminho)
- Etiqueta: "INCLUIDO EN EL PAQUETE"
- Título: "3 guías para estudiar y comunicar la Palabra con profundidad"
- 3 cards horizontais (imagem à esquerda, texto à direita; empilhados no mobile). Imagens: mockup /mockups/exegesis.png, capa plana /capas/comunicacion.jpg em moldura de tablet, mockup /mockups/historia.png
  1. "Exégesis y Hermenéutica Bíblica" (31 págs.) — "Aprende a interpretar la Biblia con seguridad." Itens: Principios de interpretación y los 4 tipos de contexto; Métodos de estudio: inductivo, temático, de personajes y de palabras; Herramientas: Concordancia de Strong, léxicos, comentarios y atlas bíblicos; Casos prácticos con pasajes difíciles
  2. "Comunicación Eficaz en el Púlpito" (59 págs.) — "Técnicas de oratoria y retórica para predicar mejor." Itens: Estructura del discurso, pausas y énfasis; Lenguaje corporal y uso de la voz; Cómo conectar con la congregación; Uso de recursos audiovisuales
  3. "Historia de la Predicación Cristiana" (29 págs.) — "Aprende de quienes predicaron antes que tú." Itens: De los apóstoles a Agustín, Lutero, Calvino y Wesley; Spurgeon, Moody y Billy Graham; Cómo evolucionó la predicación a lo largo de los siglos; Lecciones prácticas para el predicador de hoy
```

---

## Prompt 2

```
Continue a mesma página, mantendo exatamente o mesmo design.

IMAGENS (base: https://raw.githubusercontent.com/querofazer02-cloud/lp-evangelios-explicados/main)
- Capas dos bônus (JPG, exibir em moldura de tablet): /capas/sermones.jpg, /capas/expositiva.jpg, /capas/tematica.jpg, /capas/desarrollo.jpg
- Páginas reais de dentro dos e-books: /amostras/mateo-autoria.jpg, /amostras/mateo-esquema.jpg, /amostras/mateo-cap1.jpg, /amostras/juan-proposito.jpg, /amostras/lucas-versiculo-clave.jpg

SEÇÃO 5 — MIRA POR DENTRO (escura)
- Título: "Mira cómo es el material por dentro"
- Carrossel (shadcn Carousel, com setas e swipe no mobile) com as 5 páginas de amostra, em cards claros com sombra; ao tocar, abre a imagem ampliada num Dialog
- Legenda: "Contenido organizado, ilustrado y fácil de leer en el celular, la tablet o la computadora."

SEÇÃO 6 — BONOS (clara, pergaminho)
- Título: "Y además, recibes 4 bonos exclusivos"
- Grid de 4 cards (1 coluna mobile, 2 tablet, 4 desktop). Cada card: etiqueta dourada "BONO #N", capa em moldura de tablet, título, nº de páginas e descrição:
  #1 (/capas/sermones.jpg) "Preparación de Sermones — Guía Práctica para Predicadores" (45 págs.) — "Paso a paso: elección del texto, estructura, ilustraciones, aplicación práctica y preparación espiritual del predicador."
  #2 (/capas/expositiva.jpg) "Predicación Expositiva" (29 págs.) — "Cómo preparar un sermón fiel al texto, con ejemplos completos del Salmo 23 y Efesios 2:1-10."
  #3 (/capas/tematica.jpg) "Predicación Temática" (29 págs.) — "Cómo elegir temas relevantes para tu congregación y estructurarlos, con ejemplos sobre perdón, esperanza, fe y amor."
  #4 (/capas/desarrollo.jpg) "Desarrollo Espiritual del Predicador" (25 págs.) — "Vida de oración, disciplina espiritual, estudio de la Biblia, integridad y ética en el ministerio."

SEÇÃO 7 — PARA QUIÉN ES (escura)
- Título: "Perfecto para cristianos y predicadores"
- 4 itens com ícone: "Cristianos que quieren entender lo que leen en la Biblia" / "Pastores y predicadores que preparan mensajes cada semana" / "Líderes de célula, maestros de escuela dominical y ministerios" / "Estudiantes de teología y de la Palabra"

SEÇÃO 8 — OFERTA (id="oferta", escura, com o card central claro)
- Título: "Todo en un solo paquete"
- Card de oferta único, destacado (borda dourada, fundo pergaminho):
  - Composição com os 4 mockups dos Evangelios agrupados no topo
  - Lista com check do que recebe:
    Evangelio de Mateo explicado versículo por versículo
    Evangelio de Marcos explicado versículo por versículo
    Evangelio de Lucas explicado versículo por versículo
    Evangelio de Juan explicado versículo por versículo
    Exégesis y Hermenéutica Bíblica
    Comunicación Eficaz en el Púlpito
    Historia de la Predicación Cristiana
    BONO: Preparación de Sermones
    BONO: Predicación Expositiva
    BONO: Predicación Temática
    BONO: Desarrollo Espiritual del Predicador
  - Destaque: "11 materiales · Más de 1.800 páginas · Formato PDF"
  - Preço grande: "$6,90" com a linha "pago único" abaixo
  - Botão CTA "QUIERO MI BIBLIOTECA BÍBLICA" → abre LINK_CHECKOUT em nova aba
  - Linha com ícones: cadeado "Pago seguro" · raio "Acceso inmediato" · escudo "Garantía de 7 días"
- Abaixo do card, selo de garantia (escudo dourado) com o texto: "Garantía de 7 días. Si el material no es para ti, pides el reembolso dentro de los 7 días y te devolvemos el 100% de tu dinero."

SEÇÃO 9 — FAQ (clara)
- Título: "Preguntas frecuentes"
- Accordion:
  "¿Cómo recibo el material?" — "Después de confirmar el pago, recibes en tu e-mail el acceso a todos los materiales para descargar."
  "¿En qué formato está?" — "Todo está en PDF. Puedes leerlo en el celular, la tablet o la computadora, y también imprimirlo."
  "¿Necesito conocimientos previos?" — "No. Las explicaciones usan un lenguaje claro, pensado tanto para quien está empezando como para quien ya predica."
  "¿El pago es único?" — "Sí. Pagas una sola vez y el material es tuyo, sin mensualidades."
  "¿El pago es seguro?" — "Sí. El pago se procesa en una plataforma de pagos reconocida y tus datos están protegidos."
  "¿Tiene garantía?" — "Sí, 7 días. Si no te gusta, pides el reembolso y te devolvemos el 100%."
- CTA final abaixo do FAQ, com o título "Comienza hoy a estudiar la Palabra con contexto"

SEÇÃO 10 — RODAPÉ (#120B07, texto pequeno #A89880, centralizado)
- "© 2026 NOMBRE_DEL_SITIO. Todos los derechos reservados."
- "Este sitio no está afiliado a Facebook ni a Meta. Producto digital: no se envía nada por correo físico."

EXTRAS
- Botão CTA fixo na base da tela no mobile, que aparece depois do hero e some quando #oferta estiver visível
- <title> "Los 4 Evangelios Explicados Versículo por Versículo", meta description em espanhol, lang="es", imagem Open Graph: https://raw.githubusercontent.com/querofazer02-cloud/lp-evangelios-explicados/main/criativos/criativo-4.jpg
- Imagens com loading="lazy" (menos as do hero) e alt text em espanhol
- Conferir que nada quebra em 360px de largura
```
