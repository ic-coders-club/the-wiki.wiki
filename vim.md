One of the best Text editors.  Other editors are also available.

### Tips
- Type ```vimtutor``` on the command prompt to open a tutorial session on how to use vim.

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
- To displat all customised options type just: ```:set``` and hit return.  All options (including non-customised ones) can be displayed with ```:set all```.