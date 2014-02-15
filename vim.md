One of the best Text editors.  Other editors are also available.

### Tips
- Type ```vimtutor``` on the command prompt to open a tutorial session on how to use vim.
- Add a column marker (to stay within a style guide say) use ```:set colorcolumn=100``` for a marker at column 100
- Most versions of vim can browse directories directly (give a directory as the filename)
- Most versions of vim can browse tar files, even if they're compressed.  It can even open files contained in the tar for reading and editing.

### Links 
- http://www.vim.org/
- http://vim.wikia.com/wiki/Vim_Tips_Wiki
- http://www.derekwyatt.org/vim/vim-tutorial-videos/
- http://www.viemu.com/a_vi_vim_graphical_cheat_sheet_tutorial.html

### Customisation
The following are suggestions from Ray's demonstration (test them on the command line (in ex mode) or put them into an ```.vimrc```):
- ```set mouse=a``` allows you to use the mouse with vim, for cursor placement and text selection
- ```set ve=all``` will open virtual edit mode to allow the cursor to move to past the end of the line
- Commands can be mapped to key combinations:
    * For normal mode commands use ```nmap :<short_cut> <ex_mode_commands>```
    * For insert mode commands use ```imap <short_cut> <text_to_insert>```
- To display all customised options type just: ```:set``` and hit return.  All options (including non-customised ones) can be displayed with ```:set all```.
- Plugins can be downloaded and easily added to Vim to add functionality.  See [below](vim#plugins) for more info on plugins.

### Spell checking
Vim can spell check as you type, highlighting spelling mistakes and some grammatical errors.  It's amazing!
- To toggle  spell checking on and off, use: `:setlocal spell! spelllang=en_gb`. 
- Skip to the next highlighted word with `]s` or backwards with `[s`.
- Skip to the next mispelled word with `]S` and backwards `[S`.
- To view a list of suggested spellings for the current word, do: `z=`.
- Use vim's built in help for a full summary: `:help spell`

### Plugins
Plugins offer the ability to extend the normal vim functionality.  
They're simple to add too, either by using a 'vimball' to install which vim install's itself, or by copying the script into the `~/.vim/plugin` directory yourself.  For more info, open vim and type `:help plugin`.
#### Useful Plugins
- [vcscommand](http://www.vim.org/scripts/script.php?script_id=90) let's you use various different version control system tools directly within vim.  Most notably, with this plugin installed, type `:VCSVimDiff` and the current buffer will be diffed against it's last revision in the repository, and displayed using vimdiff alongside the current file.
- [Align](http://www.vim.org/scripts/script.php?script_id=294) let's you automatically align columns around a given delimiter. Simply select a range of rows in visual mode and then type `:'<,'>Align |` if you wish to align on all `|`.
- [camelcasemotion](http://www.vim.org/scripts/script.php?script_id=1905) adds `,w`,`,b` and `,e` controls to help navigation among words that use either CamelCase: `AnIdentifier`, or are underscore_separated: `an_identifier`.  SERIOUSLY useful for coding.