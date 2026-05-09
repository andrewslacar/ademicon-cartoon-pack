# ademicon-cartoon-pack

Pacote **complementar** de 12 Agent Skills para design cartoonizado, ilustração SVG rica e motion design de alta fidelidade. Skills dos melhores do mundo, fundamentação prática.

> Use em **paralelo** ao `ademicon-skills` (foundation/stack/language/documents/meta). Esse pacote NÃO substitui — adiciona camada visual rica.

## As 12 skills

### 🎨 Illustration / Art objects (4)

| Skill | Origem | Pra que serve |
|---|---|---|
| **canvas-design** | Anthropic oficial | Art objects (PNG/PDF) com filosofia de design — referências Polish poster, Brutalism, Le Corbusier, "expert craftsmanship, labored over with care" |
| **algorithmic-art** | Anthropic oficial | Arte gerativa em SVG — formas, padrões, composições matemáticas |
| **svg-logo-designer** | rknall | Logos SVG profissionais com 3-5 conceitos, variações horizontal/vertical/icon, monochrome/reversed |
| **theme-factory** | Anthropic oficial | Variações de tema, factory de styling pra produzir múltiplas abordagens visuais |

### 🎬 Motion design (7)

Stack baseado nos motion designers referência: **Emil Kowalski**, **Jakub Krehel**, **Jhey Tompkins**.

| Skill | Origem | Pra que serve |
|---|---|---|
| **motion-framer** | freshtechbro | Framer Motion (industry standard React). Gestures, springs, layout animations, AnimatePresence, SVG morphing |
| **gsap-scrolltrigger** | freshtechbro | GSAP + ScrollTrigger. Timelines complexas, bezier curves, scroll-driven animations |
| **lottie-animations** | freshtechbro | Lottie (Airbnb). Animações vetoriais leves usadas por Apple/Google/Netflix em produção |
| **animejs** | freshtechbro | anime.js — animação JS pura, lightweight, easings ricos |
| **react-spring-physics** | freshtechbro | Spring physics (stiffness/damping/mass) — animação natural, não baseada em duração fixa |
| **scroll-reveal-libraries** | freshtechbro | Animações scroll-based (AOS-like) — entradas dramáticas com lazy-load |
| **wiggle-logo-animation** | talknerdytome | Workflow Lottie 6 etapas: motion philosophy → structure → assets → animação → preview → render GIF/MP4 |

### 🎭 UI styling (1)

| Skill | Origem | Pra que serve |
|---|---|---|
| **ui-styling** | nextlevelbuilder | 50+ estilos visuais: claymorphism, neumorphism, glassmorphism, brutalism, bento, skeuomorphism. **Claymorphism é o mais cartoon-adjacent.** |

## Plugins agrupados (3)

| Plugin | Skills | Quando usar |
|---|---|---|
| **ademicon-illustration** | 4 | Ilustração estática rica (logos, art, SVG) |
| **ademicon-motion** | 7 | Animação UI / motion design |
| **ademicon-styling** | 1 | Aplicar estilo cartoon-friendly (clay/neumorph/glass) |

## Instalação

Mesma lógica do pacote anterior. Sobe como repo separado `andrewslacar/ademicon-cartoon-pack` no GitHub e:

```
/plugin marketplace add andrewslacar/ademicon-cartoon-pack
/plugin install ademicon-illustration@ademicon-cartoon-pack
/plugin install ademicon-motion@ademicon-cartoon-pack
/plugin install ademicon-styling@ademicon-cartoon-pack
```

## Stack-fit pro altofee

| Skill | Compatível com Next.js + Tailwind do altofee? |
|---|---|
| motion-framer | ✅ Direto — `npm i motion` |
| gsap-scrolltrigger | ✅ — `npm i gsap` |
| lottie-animations | ✅ — `npm i lottie-react` |
| animejs | ✅ — `npm i animejs` |
| react-spring-physics | ✅ — `npm i @react-spring/web` |
| scroll-reveal-libraries | ✅ — várias opções |
| svg-logo-designer | ✅ — produz SVG puro |
| canvas-design | ⚠️ Produz PNG/PDF, não componente — pra peça gráfica isolada (mascote, hero illustration) |
| algorithmic-art | ⚠️ Mesmo caso — SVG isolado |
| theme-factory | ⚠️ Genérico — adapta para tokens do altofee |
| wiggle-logo-animation | ✅ — Lottie JSON renderizável em React via lottie-react |
| ui-styling | ✅ — Tailwind + CSS variables |

## Referências dos autores

- **Emil Kowalski** — emilkowal.ski — referência de microinteractions
- **Jakub Krehel** — sofisticação em motion UI
- **Jhey Tompkins** — twitter @jh3yy — playful CSS/JS animation
- **Sarah Drasner** — pioneer GSAP + SVG
- **Joshua Comeau** — react-spring patterns

## Aviso de não-contradição com o pacote 1

O `ademicon-skills` (anterior) tinha `frontend-design` (Anthropic) e `web-design-guidelines` (Vercel) que pregam restraint visual. **Esse pacote pode contradizer** quando aplicado num produto que adotou o canônico ALTOFEE Linear/Notion/Monzo.

**Use seletivamente.** Cartoon-pack pra:
- Landing pública / marketing
- Empty states ilustrados
- Mascote / hero illustration
- Onboarding animado
- 404 / error pages
- Material de pitch

**NÃO use** pra dashboard authenticated, tabela financeira, telas de uso 8h/dia — ali o canônico Linear ainda vale.

Se a decisão é pivotar TUDO pro cartoon, atualize antes:
- `_canon/08-DESIGN-TOKENS.md` (remover regras invioláveis incompatíveis)
- `_canon/06-PIVOTS_E_DECISOES.md` (registrar pivot + data + motivo)

## Licenças

MIT no agregado. Skills individuais retêm: Apache 2.0 (Anthropic), MIT (rknall, freshtechbro, talknerdytome, nextlevelbuilder).
