任何时候，使用 termtunnel 启动 bash 都可以获得增强 shell。

```termtunnel bash```

愿意常驻可以使用 Termtunnel 托管本地 Shell，当使用 Ubuntu Terminal、MacOS 等原始终端时，不需要提前使用termtunnel 启动 bash，就可以获得创建隧道和文件上传下载的能力。


~/.zshrc
```
if [ $NO_TERMTUNNEL ];then
    
else
    export NO_TERMTUNNEL=1
    exec termtunnel zsh
fi
```

不过当前存在副作用：当本机作为 ssh server 时的会话将不能正常使用 termtunnel，会导致 termtunnel 嵌套。

额外好处？ 可以给 Ubuntu 默认终端增加图形化的文件上传能力。