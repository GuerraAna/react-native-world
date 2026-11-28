<div align="center">

# ⚛️ React Native World

**Documentação pessoal de estudos: React Native para quem vem do Android/Kotlin**

[![Site](https://img.shields.io/badge/site-guerraana.github.io-3DDC84?style=for-the-badge)](https://guerraana.github.io/react-native-world/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/GuerraAna/react-native-world/deploy.yml?branch=main&style=for-the-badge&label=deploy)](https://github.com/GuerraAna/react-native-world/actions/workflows/deploy.yml)
[![Docusaurus](https://img.shields.io/badge/Docusaurus-3.x-3ECC5F?style=for-the-badge&logo=docusaurus&logoColor=white)](https://docusaurus.io)
[![React Native](https://img.shields.io/badge/React%20Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev)
[![Licença: CC BY-SA 4.0](https://img.shields.io/badge/Licença-CC%20BY--SA%204.0-lightgrey?style=for-the-badge)](LICENSE)

🔗 **Acesse a documentação:** https://guerraana.github.io/react-native-world/

</div>

---

## 📖 Sobre

Site estático construído com [Docusaurus](https://docusaurus.io), escrito do ponto de vista de uma **dev Android/Kotlin**: cada página traduz conceitos de React Native usando pontes mentais com o mundo nativo — tabelas `Android/Kotlin → React Native`, abas comparativas de código e callouts `:::tip Equivalente Android`.

O tema visual segue o conceito de **transição**: paleta Android `#3DDC84` → React `#61DAFB`, com estética de jornada/game.

## 🗺️ Trilha de conteúdo

| Bloco | Ponte mental Android → RN |
|---|---|
| **🏗️ Fundamentos** | Arquitetura por baixo do capô: JNI, Gradle e build do Android vs. Metro, Expo e bridge |
| **🔤 Kotlin → TypeScript** | Mapeamento direto de recursos do Kotlin para TypeScript/JavaScript |
| **🎨 UI e Layout** | Views/XML e Jetpack Compose → componentes RN e Flexbox |
| **🔄 Ciclo de Vida e Estado** | Activity/Fragment lifecycle, ViewModel e Flow → hooks e estado no React |
| **🗺️ Navegação** | Intents e Navigation Component → React Navigation |
| **💾 Dados** | Retrofit, Room e SharedPreferences → rede e persistência em RN |
| **⚙️ Mundo Nativo** | TurboModules em Kotlin, Gradle e a pasta `android/` |
| **🛠️ Tooling e Qualidade** | Debug, testes e código específico por plataforma |
| **🌐 RN na Web** | Um código, três destinos: app nativo, navegador mobile e Next.js |

## 🚀 Rodando localmente

```bash
npm install        # instala dependências
npm start          # dev server em http://localhost:3000/react-native-world/
npm run build      # build de produção em ./build
npm run serve      # serve o build localmente
npm run typecheck  # checa tipos TS
```

## 📁 Estrutura

```
docs/                  # conteúdo (markdown) — cada pasta = um segmento na sidebar
  fundamentos/         # arquitetura, Expo vs CLI, Metro
  linguagem/           # Kotlin → TypeScript
  ui/                  # componentes, Flexbox, StyleSheet, listas
  estado/              # ciclo de vida, estado, DI/Context
  navegacao/           # React Navigation
  dados/               # rede e armazenamento
  nativo/              # TurboModules em Kotlin, Gradle
  tooling/             # debug, testes, código por plataforma
examples/              # código de referência dos docs (não executável), comentado
src/pages/index.tsx    # homepage
src/css/custom.css     # tema de transição Android → React
static/llms.txt        # índice estruturado para IAs
docusaurus.config.ts   # configuração do site
sidebars.ts            # sidebar (autogerada a partir de docs/)
```

## ✍️ Convenções de conteúdo

- Tabelas de mapeamento `Android/Kotlin → React Native` em cada página
- Abas comparativas de código com `<Tabs>`/`<TabItem>` (Kotlin vs TypeScript)
- Callouts `:::tip Equivalente Android` para pontes mentais
- `sidebar_label` com emoji + thin space; `title` limpo no front matter
- **"O que anotar depois"** — checklist de estudo ao final de cada página
- **"Referências oficiais"** — links canônicos ao final de toda página
- `static/llms.txt` atualizado a cada página criada/movida
- `examples/` = código de referência comentado (não executável)

## 🚢 Deploy

Push para `main` dispara deploy automático no GitHub Pages via
`.github/workflows/deploy.yml`. Requer **Settings → Pages → Source: GitHub Actions**.

## 📄 Licença

Este projeto está licenciado sob **[CC BY-SA 4.0](LICENSE)** (Creative Commons Attribution-ShareAlike 4.0 International) — você pode compartilhar e adaptar o conteúdo, desde que dê o crédito apropriado e distribua sob a mesma licença.
