<div align="center">

# 🪄 Sorticus

### The Hogwarts Sorting Experience

*Sorticus isn't just about choosing a house — it's about discovering where you belong in the Wizarding World.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/dependencies-none-2ea44f)
![Build step](https://img.shields.io/badge/build%20step-none-2ea44f)

[**Live demo**](https://sorticus.vercel.app) · [**Report a bug**](https://github.com/Adrish1100/Sorticus/issues) · [**How the sorting works**](#how-the-sorting-works)

</div>

---

## Table of contents

- [About](#about)
- [Why Sorticus?](#why-sorticus)
- [Features](#features)
- [How the sorting works](#how-the-sorting-works)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Customising](#customising)
- [Browser support](#browser-support)
- [Credits](#credits)
- [Inspiration](#inspiration)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## About

**Sorticus** is a Harry Potter–inspired web experience that recreates the moment every first-year waits for: being sorted into one of the four Hogwarts houses — **Gryffindor**, **Slytherin**, **Hufflepuff** or **Ravenclaw**.

Instead of a quick personality test, Sorticus stages a small ceremony. You introduce yourself, learn about the houses, answer a series of questions about your personality, values and decision-making, and receive an official parchment certificate with your house, crest and motto. You can then browse the **Peer Allocation Registry**, a gallery of famous students and the houses they were sorted into, where your own card joins the list.

## Why Sorticus?

Most online house quizzes feel like a form: pick an answer, get a label. Sorticus was built to bring a small piece of the Wizarding World into an interactive digital experience — one that rewards curiosity, feels atmospheric, and gives Harry Potter fans a way to explore their personalities, discover where they belong, and share their Hogwarts identity with others.

It is also a deliberate showcase of what modern **vanilla web technologies** can do on their own: no framework, no build tooling, no package manager — just HTML, CSS and JavaScript that anyone can read, open and deploy.

## Features

| | |
|---|---|
| **🎩 Interactive sorting ceremony** | A personality-based quiz with a 14-question bank. Each attempt asks 7 questions, drawn and ordered at random, with the answers shuffled every time. |
| **⚖️ Balanced, transparent scoring** | Every house is equally likely to win. The logic is explained [below](#how-the-sorting-works), and the question data is validated automatically when the quiz loads. |
| **📜 Official parchment certificate** | Your result appears as a certificate with your name, house crest and house motto, "signed" by the Headmaster and Deputy Headmistress. |
| **📤 Save & share your parchment** | Download your certificate as a high-resolution PNG, or send it straight to friends through your device's share sheet. Browsers without sharing support get a download instead. |
| **🏰 House guide** | A dedicated page introducing all four houses, their values and their mottos. |
| **🧙 Peer Allocation Registry** | A scroll-snap carousel of well-known students and their allocation dates. Your own card is added first once you've been sorted. |
| **🧭 Guided onboarding** | Set up your profile → explore the houses → take the quiz. Each step unlocks the next. |
| **🕯️ Atmosphere** | Looping background music, smooth cross-page transitions, candle-gold typography and a dark, parchment-inspired design. |
| **♿ Accessible by design** | Semantic landmarks, `aria-current` step and page indicators, labelled controls, native `<dialog>` for the profile form, and focus moved to each new question for screen readers. |
| **🔒 Private by default** | No sign-up and no accounts. Your name and result stay in your own browser. |

## How the sorting works

1. **Questions.** Each attempt draws 7 of the 14 questions at random. Every question offers four answers — one for each house — shown in a random order, so the answer position never gives anything away.
2. **Traits.** Each answer carries weighted points for the traits of its house:

   | House | Traits |
   |---|---|
   | Gryffindor | bravery · courage · honor |
   | Slytherin | ambition · cunning · strategy |
   | Hufflepuff | loyalty · patience · fairness |
   | Ravenclaw | wisdom · wit · intellect |

3. **Result.** The house you chose most often wins. If two houses tie, the tie goes to the house whose answers were *strongest for that house* (each answer is compared with that house's own typical strength, so no house has a built-in advantage). Only a complete tie is settled at random.
4. **Fairness check.** With purely random answers, simulated over 200,000 quiz attempts, each house comes out at roughly 25 %.

## Tech stack

| Layer | Details |
|---|---|
| **Markup** | Semantic HTML5 — `main`, `nav`, `section`, `article`, `ol`, native `<dialog>` with Invoker Commands (`command` / `commandfor`) and a JavaScript fallback |
| **Styling** | Hand-written CSS3 split into base, layout, components and animations · custom properties (design tokens) · Grid and Flexbox · fluid sizing with `clamp()` · native CSS nesting · `:has()` · scroll-snap · `backdrop-filter` · `@starting-style` · cross-document **View Transitions** |
| **Behaviour** | Vanilla JavaScript (ES2020), no frameworks or libraries · Canvas 2D API (parchment image) · Web Share API · Web Storage API · HTMLAudioElement |
| **Typography** | [Playfair Display](https://fonts.google.com/specimen/Playfair+Display), [EB Garamond](https://fonts.google.com/specimen/EB+Garamond), [Astloch](https://fonts.google.com/specimen/Astloch), [Beau Rivage](https://fonts.google.com/specimen/Beau+Rivage), [Kalam](https://fonts.google.com/specimen/Kalam), [Patrick Hand](https://fonts.google.com/specimen/Patrick+Hand), [Handlee](https://fonts.google.com/specimen/Handlee), [Victor Mono](https://fonts.google.com/specimen/Victor+Mono) |
| **Icons** | [Material Symbols Outlined](https://fonts.google.com/icons) |
| **Hosting** | Plain static files — works on GitHub Pages, Netlify, Vercel or any static host |

## Project structure

```text
Sorticus/
├── index.html            # Home: introduction, house previews, profile setup
├── houses.html           # The four houses
├── quiz.html             # The sorting ceremony
├── profile.html          # Result certificate + Peer Allocation Registry
│
├── Base-style.css        # Design tokens, base styles, typography
├── Layout.css            # Page structure, fluid layout, registry carousel
├── Components.css        # Buttons, dialog, quiz options, quotes
├── Animations.css        # Keyframes and page transitions
│
├── main.js               # Shared settings, profile dialog, onboarding, music (load first)
├── quizData.js           # The question bank (data only)
├── quiz.js               # Quiz engine: questions, scoring, result
├── profile.js            # Certificate, parchment export, registry
│
└── *.jpg / *.mp3         # House crests, Sorting Hat image, background music
```

Scripts are plain (non-module) files and must be loaded in this order:

| Page | Scripts |
|---|---|
| `index.html`, `houses.html` | `main.js` |
| `quiz.html` | `main.js` → `quizData.js` → `quiz.js` |
| `profile.html` | `main.js` → `profile.js` |

```html
<script src="main.js" defer></script>
<script src="quizData.js" defer></script>
<script src="quiz.js" defer></script>
```

## Getting started

Sorticus has **no dependencies and no build step.**

```bash
# 1. Get the code
git clone https://github.com/Adrish1100/Sorticus.git
cd Sorticus

# 2. Serve it with any static server, for example:
python3 -m http.server 8080
#   or
npx serve .

# 3. Open http://localhost:8080
```

You can also open `index.html` directly in a browser, but serving over `http(s)` is recommended — page transitions only work on served pages.

### Deploy to Vercel

1. Push the project to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Leave the framework preset as **Other** — no build command and no output directory are needed.
4. Click **Deploy**. Every push to `main` redeploys automatically.

The live site is at **[sorticus.vercel.app](https://sorticus.vercel.app)**. Because Sorticus is plain static files, GitHub Pages, Netlify and any other static host work just as well.

## Customising

**Add or edit quiz questions** — everything lives in `quizData.js`:

```js
{
  category: "Instinctual Reflex Test",
  question: "Your question text",
  description: "A line of context shown under the question",
  quote: "What the Sorting Hat whispers",
  options: [
    {
      house: "gryffindor",
      text: "The answer",
      description: "A short explanation",
      scores: { bravery: 20, courage: 15, honor: 12 }
    }
    // …exactly one option for each of the four houses
  ]
}
```

On load, `quiz.js` checks the data and reports problems in the console — for example a question that doesn't have exactly one option per house, or an answer that scores a trait belonging to another house.

**Change the number of questions per attempt** — edit `QUESTIONS_PER_ATTEMPT` in `quizData.js`, and keep the progress list in `quiz.html` the same length.

**Edit house names, mottos or crest images** — the `HOUSES` object in `main.js`.

**Change the parchment's wording** — the downloadable image is drawn from the certificate in `profile.html`, so editing the text there updates the image as well. Colours and sizes live at the top of the parchment section in `profile.js`.

**Add people to the Peer Allocation Registry** — add another `<article>` to the registry in `profile.html`, copying an existing card.

## Browser support

Sorticus targets current versions of Chrome, Edge, Safari and Firefox. A few features are progressive enhancements and degrade gracefully:

- **View Transitions** between pages — browsers without support simply navigate without the animation.
- **Invoker Commands** for the profile dialog — a JavaScript fallback is included.
- **Sharing the parchment** — uses the Web Share API where files can be shared (most phones); other browsers download the image.
- **Background music** — browsers only allow audio after a first click, tap or key press.

## Credits

| Role | Contributor |
|---|---|
| **HTML, CSS, pagination & deployment** | **Adrish** ([@Adrish1100](https://github.com/Adrish1100)) |
| **JavaScript** | AI-assisted development with [Claude](https://claude.ai) by Anthropic, integrated by the author |

## Inspiration

Sorticus is inspired by the Sorting Hat ceremony in **J.K. Rowling's *Harry Potter*** books and films, and by the many fan-made sorting quizzes that ceremony has inspired. Its visual language — candle-gold lettering on a dark background, and a parchment certificate — aims to capture the feeling of that first night in the Great Hall.

## Disclaimer

Sorticus is an **unofficial fan project** created for entertainment and education. It is not affiliated with, endorsed by or sponsored by J.K. Rowling, Warner Bros. Entertainment Inc., Wizarding World or any of their licensors.

*Harry Potter* and all related names, characters, house crests and music are the property of their respective owners. Any third-party assets bundled with this repository (such as crest images and music) are used for illustration only — replace them with licensed or original material before any commercial use.

## License

<!-- Add a LICENSE file to the repository and update this line, e.g. "Released under the MIT License. See LICENSE for details." -->
License to be added.

---

<div align="center">

*Mischief managed.* ✦

</div>
