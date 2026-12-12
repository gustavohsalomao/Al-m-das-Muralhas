# Além da Muralha

Jogo em primeira pessoa, feito para o navegador, sobre a vida em uma vila feudal cercada por muralhas.

Aqui, todos nascem, vivem e morrem dentro das muralhas. A paz depende da rotina: cada um tem sua tarefa e sua hora. Quem falta, atrasa ou muda de caminho vira assunto, e o que vira assunto chega aos ouvidos da Igreja. E quando a noite cair, corra para casa.

## Como jogar

| Ação | Teclado | Toque ou mouse |
|---|---|---|
| Andar | W / S ou setas para cima e para baixo | botões ▲ ▼ |
| Virar | A / D ou setas laterais | botões ↶ ↷ ou arrastar a tela |
| Interagir | E ou espaço | botão **Agir (E)** |

**Menu** (☰, ou Esc / P): controles, objetivo, diário de pistas, som e volta ao último salvamento. O banco da praça (🪑) deixa esperar uma hora. Os minigames explicam as regras na primeira vez.

Cada hora do jogo dura cerca de 30 segundos. Para salvar, entre em casa e abra o **baú**. O progresso fica guardado neste navegador.

No celular, use a alavanca à esquerda para andar, arraste a tela para olhar e toque no botão redondo para agir. Deitado fica melhor.

## Rotina da vila

| Horário | Tarefa |
|---|---|
| 05h–06h | Dar feno à cabra |
| 06h–07h | Comprar alimento na feira |
| 07h–08h | Assistir à missa |
| 08h–09h | Recolher o esterco |
| 08h–10h | Entregar o esterco e cuidar da horta |
| 10h–11h | Pegar água no poço |
| 11h–12h | Almoçar na taverna |
| 14h–15h | Ajudar na forja |
| 15h–16h | Treinar arco e flecha |
| 16h–18h | Relaxar na taverna |
| 18h | Voltar para casa |

## Rodar no computador

Abra o arquivo `index.html` no navegador. Não há instalação nem dependências para baixar. A fonte vem do Google Fonts e, sem internet, o jogo usa uma fonte do sistema.

## Publicar com GitHub Pages

1. Crie um repositório no GitHub, por exemplo `alem-da-muralha`.
2. Envie `index.html` e `README.md` para a raiz do repositório (**Add file → Upload files**).
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
5. Aguarde alguns minutos. O endereço será `https://SEU-USUARIO.github.io/alem-da-muralha/`.

## Tecnologia

HTML, CSS e JavaScript puros, com renderização 3D por raycasting em `canvas` e sons gerados pela Web Audio API.

## Créditos

Criação, história e direção: Gust.
Programação feita com auxílio do Claude (Anthropic).
