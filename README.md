# Qu-cia-grupo

Página de redirecionamento automático (sem conteúdo visível) para o grupo do WhatsApp, feita para uso em anúncios (Meta Ads).

- `index.html`: página simples com a mensagem "Você está sendo direcionado(a) em 5 segundos..." e um contador regressivo. Após 5 segundos, `window.location.replace(...)` dispara o redirecionamento, com `<meta http-equiv="refresh" content="5;...">` como gatilho de fallback caso o JavaScript esteja desabilitado. A mensagem não menciona "grupo" para não afastar quem prefere não entrar.

## Como publicar (GitHub Pages)

1. No repositório, vá em **Settings → Pages**.
2. Em "Build and deployment", selecione **Deploy from a branch**.
3. Escolha a branch `main` (ou a branch atual) e a pasta `/ (root)`.
4. Salve. Em alguns minutos o site estará disponível em `https://<usuario>.github.io/<repositorio>/`.

Para trocar o link do grupo no futuro, edite as duas ocorrências da URL em `index.html` (a tag `<meta http-equiv="refresh">`, o link do botão e o `var destino` no script).
