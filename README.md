# ⚔️ Projeto Ascensão

Sistema gamificado de tarefas e desenvolvimento pessoal, inspirado em interfaces de RPG (estilo "Sistema" de Solo Leveling). Você cria missões, ganha XP, sobe de nível, evolui atributos e acompanha metas, calendário e biblioteca de livros.

É um site **estático de um único arquivo** (`index.html`), sem build e sem dependências para instalar.

## Funcionalidades

- **Hoje**: painel do jogador (foto, nome, nível, rank e resumo da semana), missões diárias (com lista "Como fazer"), metas do mês e calendário de datas importantes.
- **Tarefas**: lista por dia e visão semanal; frequência única, diária, semanal ou mensal; prioridade; XP; categoria; atributo.
- **Evolução**: níveis e ranks (E a S) com simulador, **radar hexagonal de atributos**, conquistas e gráficos.
- **Biblioteca**: envio de PDFs, leitor integrado, categorias editáveis, status de leitura e progresso.
- **Ajustes**: categorias, atributos, modelos de missão, fórmula de XP, ranks, backup manual e restauração.
- Tudo é personalizável: nomes, cores e siglas de categorias e atributos, XP, metas e datas.
- Sons e animações no estilo Sistema (com botão para silenciar) e layout responsivo para celular.

## Como usar

Abra o `index.html` no navegador, ou publique com o GitHub Pages:

1. Crie um repositório e envie estes arquivos.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, selecione `main` e a pasta `/ (root)`.
4. Aguarde alguns minutos e acesse `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Onde ficam os dados

Nenhum dado fica no repositório nem em servidor. Tudo é guardado **no navegador de quem usa**:

| O quê | Onde |
| --- | --- |
| Tarefas, XP, metas, calendário, configurações, lista de livros, foto | `localStorage` |
| Backups automáticos (último + 1 por dia, 14 dias) e arquivos PDF | `IndexedDB` |
| Som e painel recolhido | `localStorage` (preferência do aparelho) |

Limitações importantes:

- Limpar os dados do navegador apaga o progresso daquele aparelho. Use o **backup manual** (Ajustes → Backup: copiar e colar o texto) para guardar uma cópia.
- Não há sincronização entre aparelhos nesta versão. Para levar os dados para outro aparelho, use o backup manual.
- Os PDFs ficam apenas no aparelho onde foram enviados.

> A versão original roda dentro do Claude (artefato) e usa recursos extras de lá: login pela conta, backup na nuvem e armazenamento de PDFs. Esses recursos são desativados automaticamente fora do Claude.

## Tecnologias

HTML, CSS e JavaScript puro (sem framework). Gráficos em SVG e sons gerados com a Web Audio API.
Carregados da internet quando necessário: fontes [Orbitron e Rajdhani](https://fonts.google.com/) (Google Fonts) e [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174 (cdnjs), usado apenas ao abrir um PDF.

## Estrutura

```
index.html   # aplicação completa (HTML + CSS + JS)
README.md
LICENSE
.gitignore
```

## Personalização rápida

- Cores do tema: variáveis no início do `<style>` (`--bg`, `--card`, `--gold`, etc.).
- Valores iniciais (rotina de exemplo, metas, categorias, atributos): função `seed()` e constantes no início do `<script>`.
- Chave de armazenamento: `ascensao-v1` (altere se quiser separar dados de versões diferentes).

## Licença

MIT. Veja o arquivo `LICENSE`.
