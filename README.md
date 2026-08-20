# Qu-cia-grupo

Página de redirecionamento automático para o grupo do WhatsApp, feita para uso em anúncios (Meta Ads).

- `index.html`: página única, sem dependências externas. Mostra uma tela de carregamento por ~1.8s e redireciona automaticamente para o link do grupo. Inclui também um botão "Entrar no Grupo" e um fallback via `<meta http-equiv="refresh">` para navegadores com JavaScript desabilitado.

## Como publicar (GitHub Pages)

1. No repositório, vá em **Settings → Pages**.
2. Em "Build and deployment", selecione **Deploy from a branch**.
3. Escolha a branch `main` (ou a branch atual) e a pasta `/ (root)`.
4. Salve. Em alguns minutos o site estará disponível em `https://<usuario>.github.io/<repositorio>/`.

Para trocar o link do grupo no futuro, edite as duas ocorrências da URL em `index.html` (a tag `<meta http-equiv="refresh">`, o link do botão e o `var destino` no script).
