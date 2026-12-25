# Media Cleaner

Free up disk space by reviewing photos and videos one at a time, **heaviest first**: keep, delete or copy each file with one click.

**[Open the app](https://media-cleaner.vercel.app)** (Chrome, Edge or Opera on desktop) · *[Leia em português](#português)*

![Media Cleaner home screen](docs/home.png)

> [!WARNING]
> **Delete is permanent.** Files do not go to the Recycle Bin. Undo only works for the last file you marked, until you act on the next one, and the last file in the list is deleted right away. Try it on a copy of a folder first.

## What it does

- Scans a folder for images and videos, with or without subfolders, and sorts them by size.
- Previews images and videos, with zoom.
- Works in two modes:
  - **Clean a folder:** keep or delete each file.
  - **Copy to another folder:** choose a destination, then copy or skip. The originals stay where they are.
- Saves your progress to a `.json` file, so you can stop and resume a large folder later.
- Shows how many files you kept and deleted at the end.

## Privacy

Files are read and changed by your browser, on your computer, through the [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API). There is no upload and no backend. The app asks for read access first and requests write access only when you delete a file or choose a destination folder.

## Known limitations

- Firefox and Safari are not supported, because they do not let a page open a local folder this way.
- When copying, a file with the same name in the destination is **overwritten**. This can happen with files of the same name from different subfolders.
- Only files the browser recognizes as image or video are listed.

## Run locally

Requires Node.js.

```bash
npm install
npm run vite:dev   # web version at http://localhost:3000
npm run dev        # same interface in an Electron window
```

Built with React, TypeScript, Vite, Tailwind CSS and Electron.

---

## Português

Libere espaço em disco revisando fotos e vídeos um por vez, **do mais pesado para o mais leve**: mantenha, apague ou copie cada arquivo com um clique.

**[Abrir o app](https://media-cleaner.vercel.app)** no Chrome, Edge ou Opera, no computador.

- **Atenção:** apagar é definitivo, o arquivo não vai para a Lixeira. O desfazer só vale para o último arquivo marcado, até você agir no próximo, e o último arquivo da lista é apagado na hora.
- Ao copiar, um arquivo com o mesmo nome na pasta de destino é **substituído**.
- Você pode salvar o progresso em um `.json` e continuar depois.
- Tudo acontece no seu computador: nenhum arquivo é enviado.
