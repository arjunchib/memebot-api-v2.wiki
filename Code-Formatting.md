This project uses [eslint](https://eslint.org/) and [prettier](https://prettier.io/) to lint and format code. Each package is a dev dependecy in yarn, so there no need to install them manually. However, you will need a plugin to make linting work with your favorite text editor.

## Vim

*We show how to setup linting using [ALE](https://github.com/w0rp/ale) but feel free to use whatever linting engine you desire.*

1.  [Install ALE](https://github.com/w0rp/ale#3-installation)

2.  Setup your `~/.vimrc`:

    ```vim
    "Highlighting"
    syntax on

    "Tabs"
    :set tabstop=2
    :set shiftwidth=2
    :set expandtab

    "Keybinds"
    nmap <silent> <C-k> <Plug>(ale_previous_wrap)
    nmap <silent> <C-j> <Plug>(ale_next_wrap)

    "ALE"
    let g:ale_linters = { 'javascript': ['eslint'] }
    let g:ale_linters_explicit = 1
    let g:ale_fixers = { 'javascript': ['prettier'] }
    let g:ale_fix_on_save = 1

    "Load plugin help tags"
    packloadall
    silent! helptags ALL
    ```

## VSCode

1.  [Install ESLint Plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

2.  [Install Prettier Plugin](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

3.  Setup your `settings.json`:

    ```json
    {
      "editor.detectIndentation": false,
      "editor.tabSize": 2,
      "eslint.validate": [ "javascript" ],
      "editor.formatOnSave": true,
      "editor.formatOnPaste": true,
      "files.insertFinalNewline": true,
      "files.trimTrailingWhitespace": true,
      "prettier.disableLanguages": []
    }
    ```

## Atom

1.  [Install ESLint Plugin](https://atom.io/packages/linter-eslint)

2.  [Install Prettier Plugin](https://atom.io/packages/prettier-atom)