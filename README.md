# Overview

This is the code used to create the tutorial at <a href="https://www.kingcopeland.com/aesthetic-pca-biplot-r/" target="_blank">https://www.kingcopeland.com/aesthetic-pca-biplot-r/</a>.

## Use VS Code in a dev container

1. Start Docker and install [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) in VS Code.
2. Open this repository and run **Dev Containers: Reopen in Container** from the Command Palette. The first setup installs R 4.6.2 and Quarto, then restores the packages in `renv.lock`.
3. Open [Codex](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) from the VS Code sidebar and sign in with your ChatGPT account.
4. Open `index.html` or another HTML file and click the [Live Preview](https://marketplace.visualstudio.com/items?itemName=ms-vscode.live-server) preview button at the top right of the editor to view it inside VS Code.

The first package restore can take several minutes because R may compile
packages from source. You can preview the checked-in HTML during that time.
Once setup completes, run `sh render.sh` in the VS Code terminal to regenerate
`index.html` from `aesthetic_pca_biplot_r.qmd`.
