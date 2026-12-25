# Vim / Nvim

## Help

- `help index`
- `help motion.txt`
- [Vim: help.txt](https://vimhelp.org/)
- [Neovim: help.txt](https://neo.vimhelp.org/)

## Modes

- Normal mode
- Insert mode
- Command mode
- Visual mode
  - Character: `v`
  - Line: `S-v`
  - Block: `C-v`
- Select mode
- Exec mode
- Term mode
  - `:edit term://bash` to launch the terminal in split-window form
  - `<C-\><C-N>` to exit terminal-mode (after exiting terminal mode `<C-W><W>` can be used to switch windows)

## General keystrokes and motions

- `G` - last line
- `gg` - first line
- `4w` to go to the 4th word from the current position
- `b` to move to the previous word
- `$` to move to the end-of-line in visual-mode
- `da[` to Delete Around `[` ("Around" => Inside + end-points included)
- `ci[` to Change Inside `[` (this puts the cursor into insert-mode after deleting)
- `dw` to delete the current word
- `gcc` to comment a line
- `e` goes to the end of a word
- `W`, `B`, `E` (the uppercase motions) use space for word demarcation; lowercase uses `iskeyword` options
- To comment: Ctrl V + Shift+I + '// ' + Esc (similar controls for uncommenting)
- `gu{motion}` to convert to lowercase
- [Fix indentation](https://vimtricks.com/p/vimtrick-indenting-code/)
  - `gg`, then `=G` to indent the whole file
  - `4==` to indent the upcoming 4 line
  - `=%` to indent a specific block
  - `V` + `3j` (to select 3 lines) + `=` to indent specific lines using visual-selection
  - `<<` / `>>` / `==` to indent current-line
- Jump to matching brace: press `%`
- Go to previous line: `Ctrl` + `O`
  - For more related shortcuts, see [this StackOverflow thread](https://stackoverflow.com/questions/4837532/returning-to-previous-line-with-vim)

## Copy / Paste / Select / Delete

- Copy to other registers (`+` and `*`)
  - `"*y` to copy current line
  - `n"*yy` to copy `n` lines
  - `"*p` to paste
  - Use the `+` register to copy to external (global?) clipboard; use `*` to
        copy-paste between different vim applications.
  - <https://stackoverflow.com/questions/3961859/how-to-copy-to-clipboard-in-vim>

- Copy (all contents) to clipboard: `:%y+` or `gg"+yG` or `gg"*yG`
  - <https://superuser.com/questions/227385/how-do-i-select-all-text-in-vi-vim/1230483>
  - <https://vim.fandom.com/wiki/Copy,_cut_and_paste>

- Copy to system clipboard in visual mode
  - Select text and type `"+y`

- Copying to clipboard (if not complied with `xclip`)
  - Install `xclip` (`sudo apt install xclip`)
  - Yank the required lines: this will be stored in the `"0` register
  - `:call system('xclip -sel clipboard', @0)`

- Copying selected pattern
  - `y//e`
  - <https://superuser.com/questions/288659/vim-yank-highlighted-text>

- Select all: `ggVG` (<https://linuxtect.com/how-to-select-all-in-vim-vi/>)
- Select and Copy: `:%y`
- Select and Delete: `:%d`
- Delete from current line: `dG`
- Delete from cursor-position: ?

## Patterns (`help patterns.txt`)

- Find and replace
  - `%s/to_replace/replacement/g`
  - If the expression to replace contains `.`, use `\\.`

- Remove special characters: `%s/^M//g`
  - <https://its.ucsc.edu/unix-timeshare/tutorials/clean-ctrl-m.html>
  - Press `<C-v>` and then `M` to get `^M`

- `:g`
  - Remove lines starting with special characters: `:g/^$/d`
    - <https://stackoverflow.com/questions/706076/vim-delete-blank-lines>
  - `%g/pattern/d[n]` - deletes line matching pattern

- Find a pattern: `/<pattern>`
  - Press n to go forward; N to go backward
  - <https://www.cyberciti.biz/faq/find-a-word-in-vim-or-vi-text-editor/>

- Find and replace across files

  ```vim
  # filepaths set in `wildignore` will be ignored while searching
  :set wildignore+=*/node_modules/*
  :vimgrep /pattern-to-search/ files/**/*.js  # this populates the Quickfix list
  :cwindow # to display search results
  :cdo s/pattern/replacment/g 
  :cfdo update  # to write changes to files
  ```

- To add a line after a specific pattern

  ```vim
  let line_to_add="myUrl: '\\/my\\/home\\/v1\\?qp1={val1}\\&qp2={val2}'"
  let pattern_to_match='\(\(.*\)wordToMatch:.*\)'
  cdo exec "%s" .. printf("/%s\\n/\\1\\r\\2%s\\r/g", pattern_to_match, line_to_add)
  ```

### Advanced Regex

- `\v`: "Very magic" mode - Use this to avoid using `\` to bypass reserved regex-chars
- Lookaheads:
  - Forward (`(PATTERN)@<=`) and backward (`(PATTERN)@=`)
  - Positive (`(PATTERN)@=`) and negative (`(PATTERN)@!`)
- Non-greedy matching: To match the very first pattern, use `(PATTERN){-}`
- Advanced example: Replace white-spaces with `_` for a phrase beginning and ending with specific words - `%s/\v((Purchase |ECOM_NP ).{-})@<= (.{-} USD)@=/_/g`

## Other Options and Functions

- **Note**: Anything after `:set` is considered a vim "option"

- Show special characters: `:set list` (`:set nolist`)

- Set numbering for lines: `:set number` or `:set nu` (`:set nonumber` or `:set nu!`)
  - <https://www.cyberciti.biz/faq/vi-show-line-numbers/>

- To use mouse: `:set mouse=a`

- Character limit indicator: `:set colorcolumn=80`

- Wrapping
  - `:set textwidth=80` will ensure character-line limit *as* you type
  - If this property is already set, but the line is not wrapped, go to
        visual mode and type `gq`

- Disable preview
  - <https://stackoverflow.com/questions/15962421/how-can-i-disable-scratch-preview-window>

- Copy filename
  - [Reference](https://stackoverflow.com/a/64225287/13711617)

  ```vim
  " relative path
  :let @+ = expand("%")
  
  " full path
  :let @+ = expand("%:p")
  
  " just filename
  :let @+ = expand("%:t")
  ```

- Highlight
  - `:set hlsearch`
  - `:noh` to turn off highlight until next search

- Recording
  - `q<letter>` (recording starts) &rarr; `q` (recording stops) &rarr; `n@<letter>` to playback the recording `n` times
  - [Reference](https://stackoverflow.com/questions/1527784/what-is-vim-recording-and-how-can-it-be-disabled)

- Multi-cursor: `Q` to toggle cursor(s) on / off

- `:r !<command>` pastes the stdout of the command into the current buffer

## Windows, Tabs and Buffers

- [Tabs vs. Windows vs. Buffers](https://vi.stackexchange.com/questions/11072/is-it-possible-to-open-a-tab-in-a-window-and-not-a-window-in-a-tab)
- [Switching tabs](https://www.vimfromscratch.com/articles/vim-switching-tabs)
  - `gt` or `gT` for sequential switching
  - `xgt` or `xgT` or `:tabn x` to move to the tab number `x`
  - `:tabmove x` to physically move the tab
  - `wqa` or `qa` to close all tabs
- `:new filename` for a horizontal split; `:vert new filename` (OR) `vnew filename` for horizontal split
  - `:set splitbelow` and `:set splitright` to change default behaviour respectively
- To execute the currently open `.sh` file and redirect output to a vertical window, do `:vnew | read !bash #`
  - [Reference](https://superuser.com/a/868955/1653516)

## Registers

- [How do I use vim registers? - StackOverflow](https://stackoverflow.com/questions/1497958/how-do-i-use-vim-registers)
- [brianstorti.com](https://www.brianstorti.com/vim-registers/)
- `<C-R>` - Ctrl + R (["insert" register contents](https://vim.fandom.com/wiki/Paste_registers_in_search_or_colon_commands_instead_of_using_the_clipboard))
- `=` is the expression register (See "Searching for selected text" SuperUser link)

## Autocommands

TODO

## Other concepts

- Marks (TODO)

- Quickfix (TODO)

## Plugins

### [Using the Netrw File Explorer](https://vonheikemen.github.io/devlog/tools/using-netrw-vim-builtin-file-explorer/)

- `:Explore` to open the file explorer
- `-` to go one level up
- `mt` to mark a target directory
- `mf` to mark a file or directory
- `mm`, `mc`, ... to perform the required operation on the marked files/ directories (into the target directory)
- `d` to create a new directory
- `D` to delete a file or an empty directory
- `%` to create a new file
- `t` to open in a new tab
- Configuring
  - [Set autonumbering](https://stackoverflow.com/questions/8730702/how-do-i-configure-vimrc-so-that-line-numbers-display-in-netrw-in-vim): Add `let g:netrw_bufsettings = 'noma nomod nu nobl nowrap ro'` to ~/.vimrc
- For tree-view listing of directory, set `g:netrw_liststyle` to 3
- [Quick Reference Guide](https://gist.github.com/t-mart/610795fcf7998559ea80)

### Conquer of Completion (`coc.nvim`)

- Use vim-plug and the `release` branch
- Update Node path if needed (`g:coc_node_path`)
- [List of extensions](https://github.com/neoclide/coc.nvim/wiki/Using-coc-extensions#implemented-coc-extensions)
- For key mappings in lua, see [coc.nvim discussion](https://github.com/neoclide/coc.nvim/discussions/3776)
- `coc-format-json` for JSON fomatting. (`:CocCommand formatJson`)

### Debugging

- [Using vimspetor](https://dev.to/iggredible/debugging-in-vim-with-vimspector-4n0m)
  - `pip3 install pynvim`
  - For NodeJS, use the gadget `vscode-js-debug`
- [Using vim-dap (and vim-dap-ui)](https://miguelcrespo.co/posts/how-to-debug-like-a-pro-using-neovim/)
  - It may be required to patch/ change the terminal font to render icons for vim-dap-ui
  - See `linux_commands.markdown` and [this link](https://github.com/rcarriga/nvim-dap-ui/issues/257).
- Use `persisted-breakpoints.nvim` for breakpoints-persistance. Check [this](https://github.com/mfussenegger/nvim-dap/issues/198) issue for more details.

## Scripting

- `:lua print(vim.inspect(vim.api.nvim_list_runtime_paths()))` to view runtimepaths
- Viewing Variables
  - `:set all`
  - [Variables associated with a plugin](https://stackoverflow.com/questions/62943877/how-to-view-all-variables-associated-with-a-plugin-in-vim)
- How to find out what args are accepted in `require(plugin).setup({...})`?

### Key Bindings and Mappings

- `<CR>` - Carriage-Return
- `<Leader>` - `\` key by default
- Copying: `vnoremap cc "+yy` ([Reference](https://stackoverflow.com/questions/61177658/mapping-select-all-copy-paste-in-vim))
- [Key mapping in lua - GitHub](https://github.com/LunarVim/Neovim-from-scratch/blob/02-keymaps/lua/user/keymaps.lua)
- [Searching for selected text - SuperUser](https://superuser.com/questions/41378/how-to-search-for-selected-text-in-vim)

## Misc

- Install `build-essential` and `libncurses-dev` before compiling vim from source
- ❗️(**Important**) Compile vim with x-clip support
  - [Commands for compilation](https://stackoverflow.com/questions/11416069/compile-vim-with-clipboard-and-xterm)
  - [Specifying the necessary flags](https://superuser.com/questions/235505/compiling-vim-with-xterm-clipboard-support)
- Refer [this link](https://github.com/ycm-core/YouCompleteMe/wiki/Building-Vim-from-source) to compile vim from source so that it is compatible with YouCompleteMe
- Backspace not working: Add `:set backspace=indent,eol,start` to ~/.vimrc
- Launch in "log-capturing" mode: `vim -V20vimlog`

## References

- [Lua guide - neovim](https://neovim.io/doc/user/lua-guide.html)
- [Using VimPlug with Lua](https://dev.to/vonheikemen/neovim-using-vim-plug-in-lua-3oom)
- [Neovim config sample - 1](https://github.com/miltonllera/neovim-config)
- [Ujjwaleshwar's config](https://github.com/Ujs113/nvim-config/tree/main)
- [learnbyexample.github.io](https://learnbyexample.github.io/vim_reference/Normal-mode.html)
- [vimhelp.org](https://vimhelp.org/windows.txt.html#window-tag)
- [VimAwesome](https://vimawesome.com/) for plugin documentation
- [freeCodeCamp - 7 "life-changing" tips](https://www.freecodecamp.org/news/7-vim-tips-that-changed-my-life/)

## Add comments/ answers

- [Can't open /tmp/...](https://stackoverflow.com/q/19697710/13711617)
