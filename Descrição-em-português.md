
# JCommands
Um plugin muito simples para adicionar, mudar ou remover comandos com mensagens personalizadas!


Comandos:
```
/JCmds add COMANDO MENSAGEM
/JCmds set COMANDO MENSAGEM
/JCmds del COMANDO 
/JCmds reload<code></pre>
```

É muito fácil adicionar, alterar e remover comandos de mensagens pelo jogo ou pelo console,
mas você também pode editar facilmente pela Config.yml


Config.yml
```
#Languages available: en_US, pt_BR
#You can customize the language file!
lang: en_US

#Register commands here.
#Commands registred in-game or in console will automatically registred here.
commands:
  exemplo: '&4Isto é um exemplo de comando!'
  example: '&4This is a command example!'
  plugins: '&eThis message replace /plugins'
```

Permissões:
```
jcmds.admin - permite modificar os comandos in-game
```

É muito fácil de usar, é simples!
  
Estou trabalhando em uma nova versão com novas opções como, por exemplo, alias (atalhos) para comandos...
