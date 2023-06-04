# VSCode 配置文档 #

常用扩展

1. [Chinese (Simplified) (简体中文) Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-zh-hans)
1. [Material Theme](https://marketplace.visualstudio.com/items?itemName=Equinusocio.vsc-material-theme)
1. [vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)
1. [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced)
1. [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
1. [小程序开发助手](https://marketplace.visualstudio.com/items?itemName=overtrue.miniapp-helper)
1. [Easy WXLESS](https://marketplace.visualstudio.com/items?itemName=yunfeizuo.easy-wxless)
1. [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
1. [Vue Language Features (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
1. [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin)
1. [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
1. [Go](https://marketplace.visualstudio.com/items?itemName=golang.Go)
1. [phpfmt - PHP formatter](https://marketplace.visualstudio.com/items?itemName=kokororin.vscode-phpfmt)
1. [PHP DocBlocker](https://marketplace.visualstudio.com/items?itemName=neilbrayfield.php-docblocker)
1. [PHP Getters & Setters](https://marketplace.visualstudio.com/items?itemName=phproberto.vscode-php-getters-setters)


settings.json

```json
{
    "go.toolsManagement.autoUpdate": true,
    "files.autoSave": "afterDelay",
    "explorer.autoReveal": "focusNoScroll",
    "editor.rulers": [
        100
    ],
    "editor.wordWrapColumn": 100,
    "editor.wordWrap": "wordWrapColumn",
    "editor.indentSize": "tabSize",
    "editor.mouseWheelZoom": true,
    "editor.semanticTokenColorCustomizations": {},
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
    "workbench.iconTheme": "vscode-icons",
    "files.eol": "\n",
    "files.insertFinalNewline": true,
    "files.trimTrailingWhitespace": true,
    "files.trimFinalNewlines": true,
    "vsicons.dontShowNewVersionMessage": true,
    "workbench.colorTheme": "Material Theme Palenight",
    "editor.renderWhitespace": "trailing",
    "window.titleBarStyle": "custom",
    "window.title": "${dirty}${activeEditorMedium}${separator}${rootName}${separator}${profileName}${separator}${appName}",
    "phpfmt.psr1": true,
    "phpfmt.psr1_naming": true,
    "phpfmt.enable_auto_align": true
}
```