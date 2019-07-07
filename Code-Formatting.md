This project uses [eslint](https://eslint.org/), [stylelint](https://stylelint.io/), and [prettier](https://prettier.io/) to lint and format code. Each package is a dev dependecy in yarn, so there no need to install them manually. However, you will need a plugin to make linting work with your favorite text editor.

## Vim

*We show how to setup linting using [ALE](https://github.com/w0rp/ale) but feel free to use whatever linting engine you desire.*

1.  [Install SCSS syntax highighter](https://github.com/cakebaker/scss-syntax.vim#installation)

2.  [Install Vue syntax highlighter](https://github.com/posva/vim-vue#installation)

3.  [Install ALE](https://github.com/w0rp/ale#3-installation)

4.  Setup your `~/.vimrc`:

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
    let g:ale_linter_aliases = {'vue': ['vue', 'javascript', 'scss']}
    let g:ale_linters = {
    \  'vue': ['eslint', 'stylelint'],
    \  'scss': ['stylelint'],
    \  'javascript': ['eslint']
    \}
    let g:ale_linters_explicit = 1
    let g:ale_fixers = {
    \  'vue': ['prettier'],
    \  'scss': ['prettier'],
    \  'javascript': ['prettier']
    \}
    let g:ale_fix_on_save = 1

    "Load plugin help tags"
    packloadall
    silent! helptags ALL
    ```

## VSCode

1.  [Install Vetur Plugin](https://marketplace.visualstudio.com/items?itemName=octref.vetur)

2.  [Install ESLint Plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

3.  [Install StyleLint Plugin](https://marketplace.visualstudio.com/items?itemName=shinnn.stylelint)

4.  [Install Prettier Plugin](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

5.  Setup your `settings.json`:

    ```json
    {
      "editor.detectIndentation": false,
      "editor.tabSize": 2,
      "eslint.validate": [
        "vue", "html", "javascript"
      ],
      "editor.formatOnSave": true,
      "editor.formatOnPaste": true,
      "files.insertFinalNewline": true,
      "files.trimTrailingWhitespace": true,
      "vetur.validation.template": false,
      "vetur.format.enable": false,
      "prettier.disableLanguages": []
    }
    ```

## Atom

1.  [Install vue single file component language](https://atom.io/packages/language-vue) for syntax highlighting

2.  [Install ESLint Plugin](https://atom.io/packages/linter-eslint)

3.  [Install StyleLint Plugin](https://atom.io/packages/linter-stylelint)

    In order to allow style lint to work with single file components, you must add vue to the languages that stylelint supports.

    - Click `view code` on the package page
    - Navigate to `lib/index.js`
    - Add `source.css.scss.embedded.html` to `this.baseScopes`
    - Save file and restart Atom

4.  [Install Prettier Plugin](https://atom.io/packages/prettier-atom)
