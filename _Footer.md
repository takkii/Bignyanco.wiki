# Neovim / Vim対象

_dein管理から外して、deopleteでHEADを使わない方法_

※ call dein#update()で破損しないために。

### .vim または .config/nvim
* cd .vim
* wget https://github.com/Shougo/deoplete.nvim/archive/4.1.zip
* unzip 4.1.zip
* set runtimepath+=~/.vim/deoplete.nvim-4.1 (.vimrc or init.vim)

### Vim8でdeopleteを使うときは下記プラグインも同様に設置
1. nvim-yarp
2. vim-hug-neovim-rpc