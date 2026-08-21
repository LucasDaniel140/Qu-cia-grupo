# Qu-cia-grupo

Página de redirecionamento automático (sem conteúdo visível) para o grupo do WhatsApp, feita para uso em anúncios (Meta Ads).

- `index.html`: sem landing page, sem botão, sem tela de carregamento. A página abre em branco e, após 3 segundos, `window.location.replace(...)` dispara o redirecionamento para o link do grupo, com `<meta http-equiv="refresh" content="3;...">` como gatilho de fallback caso o JavaScript esteja desabilitado.

## Como publicar (GitHub Pages)

1. No repositório, vá em **Settings → Pages**.
2. Em "Build and deployment", selecione **Deploy from a branch**.
3. Escolha a branch `main` (ou a branch atual) e a pasta `/ (root)`.
4. Salve. Em alguns minutos o site estará disponível em `https://<usuario>.github.io/<repositorio>/`.

Para trocar o link do grupo no futuro, edite as duas ocorrências da URL em `index.html` (a tag `<meta http-equiv="refresh">`, o link do botão e o `var destino` no script).
