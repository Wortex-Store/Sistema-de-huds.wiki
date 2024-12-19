# Sistema de huds

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de logs!**


### wortex_huds

```lua

-- Apenas client-side

exports['wortex_huds']:toggleHud( state ) -- mostrar/ocultar a hud (true para mostrar, false para ocultar)


-- Exemplo de uso:

addCommandHandler('hud', function (player, state)
    exports['wortex_huds']:toggleHud (state)
end)
```

