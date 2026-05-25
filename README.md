# ImoLawyers · Protótipos

Esboços visuais da nova plataforma interna da ImoLawyers — para validação com a equipa antes de implementação.

> **Confidencial · uso interno.** Não partilhar fora da equipa ImoLawyers.

## Live demo

→ https://marliseguerreiroadvogada-sys.github.io/imolawyers-protos/

## Protótipos incluídos

| Ficheiro | Mostra |
|---|---|
| `index.html` | Landing page (este sítio) |
| `prototipo-registar-atividade.html` | Formulário único: tarefa + tempo + ponto de situação |
| `prototipo-tarefas-historico.html` | Lista de tarefas/tempos + timeline de pontos de situação |
| `prototipo-ficha-cliente.html` | Ficha completa de cliente ativo com tabs (Resumo, Processos, Pipeline, Comunicações, Financeiro, Equipa) |
| `prototipo-ficha-lead.html` | Ficha de lead recém-entrada (WhatsApp) com Lead Score IA |
| `whatsapp-crm-frontend.html` | App de atendimento WhatsApp + IA (original da Marlise) |

## Stack

- HTML standalone (sem build step)
- Fonts via Google Fonts CDN (Inter, JetBrains Mono)
- SVG icons inline (Lucide-style)
- Brand: preto `#0c0c0c` + bronze `#b8895a`

## Update

Para atualizar os protótipos publicados:

```bash
cd /Users/mg/Documents/ClaudeCode/imolawyers-protos
# copiar versões mais recentes
cp ../prototipo-*.html .
git add -A
git commit -m "update prototipos"
git push
```

GitHub Pages re-publica automaticamente em ~30 segundos.
