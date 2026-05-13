# Claude Code — Múltiplas Contas no Mac

Guia de como configurar 3 contas do Claude Code isoladas no macOS (MacBook Air M3, zsh).

## Contas configuradas

| Alias    | Diretório config      | Conta                        |
|----------|-----------------------|------------------------------|
| `claude` | `~/.claude`           | emmanuelgaboardi@gmail.com   |
| `claude2`| `~/.claude-webi`      | mktd@webi.com.br             |
| `claude3`| `~/.claude-bravor`    | bravorfightlab@gmail.com     |

## Como funciona

Cada conta usa a variável de ambiente `CLAUDE_CONFIG_DIR` para apontar para um diretório isolado. Isso garante que histórico, projetos e autenticação fiquem completamente separados.

## Configuração do ~/.zshrc

```zsh
export PATH="$HOME/.local/bin:$PATH"

# Claude Code - Multiplas Contas
alias claude2='CLAUDE_CONFIG_DIR=$HOME/.claude-webi command claude'
alias claude3='CLAUDE_CONFIG_DIR=$HOME/.claude-bravor command claude'
```

## Passo a passo para replicar

### 1. Fazer backup do .zshrc

```zsh
cp ~/.zshrc ~/.zshrc.backup
```

### 2. Adicionar aliases ao .zshrc

```zsh
echo '
# Claude Code - Multiplas Contas
alias claude2="CLAUDE_CONFIG_DIR=$HOME/.claude-webi command claude"
alias claude3="CLAUDE_CONFIG_DIR=$HOME/.claude-bravor command claude"' >> ~/.zshrc
```

### 3. Criar os diretórios de configuração isolada

```zsh
mkdir -p ~/.claude-webi ~/.claude-bravor
```

### 4. Recarregar o zsh

```zsh
source ~/.zshrc
```

### 5. Fazer login em cada conta

```zsh
claude2 login   # abre OAuth para mktd@webi.com.br
claude3 login   # abre OAuth para bravorfightlab@gmail.com
```

> **Dica:** Use uma janela anônima no Chrome para cada login, garantindo que o OAuth use a conta Google correta.

### 6. Verificar qual conta está autenticada

```zsh
cat ~/.claude.json          | python3 -c "import json,sys; d=json.load(sys.stdin); print(d.get('oauthAccount',{}).get('emailAddress',''))"
cat ~/.claude-webi/.claude.json  | python3 -c "import json,sys; d=json.load(sys.stdin); print(d.get('oauthAccount',{}).get('emailAddress',''))"
cat ~/.claude-bravor/.claude.json | python3 -c "import json,sys; d=json.load(sys.stdin); print(d.get('oauthAccount',{}).get('emailAddress',''))"
```

## Configuração do Git (conta principal)

```zsh
git config --global user.name "gaboarrdi"
git config --global user.email "emmanuelgaboardi@gmail.com"
git config --global credential.helper osxkeychain
```

## Autenticação GitHub

Usa HTTPS + osxkeychain com o `gh` CLI:

```zsh
gh auth login
# GitHub.com → HTTPS → Login with a web browser
```

O token fica salvo no Keychain do Mac e o git usa automaticamente via `credential.helper=osxkeychain`.
