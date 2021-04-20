# Instructions for how to get VS Code, with Prettier-EsLint installed, Vetur installed. 

1. Delete the `.vscode` file from your repo
2. Install the [Prettier-ESlint](https://marketplace.visualstudio.com/items?itemName=rvest.vs-code-prettier-eslint) extension
3. Install the [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur) extension

## Set Prettier-ESLint as the default formatter
1. Open a component such as `ExampleComponent.vue` and CMD + Shift + P to open the command palette
2. Search `Format Document With` and select it
3. Choose the bottom item `Configure Default Formatter`
4. Choose `Prettier ESLint`

## Set Format on Save
1. Open Code > Preferences > Settings
2. Type `Format on` and select it
3. Check `Format on Save`

## Set JS formatter within Vetur
1. Go to Code > Preferences > Settings
2. Under Extensions, select Vetur
3. Set Formatter > Default Formatter: JS as `Prettier ESLint`

