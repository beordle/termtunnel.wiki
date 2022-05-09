~/.zshrc
```
if [ $NO_TERMTUNNEL ];then
    
else
    export NO_TERMTUNNEL=1
    exec termtunnel zsh
fi
```