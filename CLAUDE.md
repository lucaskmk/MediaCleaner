# MediaCleaner

App desktop (Electron + React + Vite + Tailwind, TypeScript) para limpar mídia: navegar por uma pasta e decidir o que
manter ou apagar, achar arquivos duplicados e analisar o espaço em disco.
Repositório: lucaskmk/MediaCleaner (PÚBLICO).

## Estrutura
- App.tsx, index.tsx, components/ (MediaViewer, SpaceAnalyzer), services/fs-helpers.ts, types.ts: interface React.
- electron/main.cjs + preload.cjs: processo principal e ponte segura (contextBridge).
- electron/duplicates.cjs: duplicados em funil (tamanho → hash do início → hash completo só nos empates).
- electron/space.cjs + space-scan-worker.cjs + space-paths.cjs: análise de espaço e exclusão.
- electron/main.js e preload.js são versões antigas; confirme com o usuário antes de usar ou apagar.

## Como rodar e testar
- npm install; npm run dev (abre o Electron). Só a interface: npm run vite:dev.
- Testes: npm test (node --test test/duplicates.test.cjs). Rode depois de mexer em duplicates ou space e mostre o resultado.
- Instalador Windows: npm run dist:win (electron-builder, sai em dist/).

## Segurança (não afrouxar)
- BrowserWindow com contextIsolation: true, nodeIntegration: false e sandbox: true. Nada de expor fs ou shell direto ao renderer: só funções específicas pelo preload.
- O app apaga arquivos do usuário: sempre Lixeira primeiro (shell.trashItem). Exclusão definitiva só em unidade sem Lixeira e com confirmação explícita, como já está em space.cjs.
- Nunca apagar nada sem confirmação na interface. Teste exclusão só em pastas temporárias (mkdtemp), nunca nas pastas reais do usuário.

## Convenções
- Interface em inglês, mensagens de confirmação de exclusão em português (como já está). Siga o arquivo que estiver editando.

## Não fazer
- O repositório é público: nunca versionar caminhos pessoais, mídia do usuário ou builds (dist/).
- Sem commit, push ou PR sem pedir. Sem linha Co-Authored-By nas mensagens.
