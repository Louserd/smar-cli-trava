# smar-cli-trava

Interruptor dos programas. Cada programa le `trava.json` ao abrir e antes de consultar ou gravar.

```json
{
  "travado": false,
  "mensagem": "",
  "programas": {
    "superavit": { "travado": false, "mensagem": "" }
  }
}
```

- `travado` na raiz: `true` trava **todos** os programas e mostra `mensagem`.
- `programas.<nome>.travado`: `true` trava so aquele programa; usa a mensagem dele (ou a da raiz, se ele nao tiver).
- So o valor `true` (verdadeiro, sem aspas) trava.

Para travar ou liberar, edite `trava.json` aqui no GitHub (tambem pelo celular). Vale em ate cerca de 5 minutos.
Este repositorio e publico: nao escreva nada sigiloso na mensagem.
