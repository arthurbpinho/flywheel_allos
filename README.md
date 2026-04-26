# Flywheel Allos

Mapa mental interativo do flywheel da Associação Allos, baseado na transcrição da Reunião Geral. Pensado para ser incorporado em [allos.org.br](https://allos.org.br) posteriormente.

## O que é

Página única (`index.html`, sem build, sem dependências) que apresenta:

- O **flywheel central** com os 4 pilares: Alunos, Associados, Pacientes, Divulgadores.
- Uma **órbita externa** com as adjacências da Allos (Editora, EXYO, Prefeitura, NR1, Eventos, Self Therapy, Clínica Premium, Plataforma).
- O **conteúdo teórico da reunião**: contexto das mentorias, transição do funil linear para o modelo circular, pré-requisitos das adjacências.
- As **mudanças concretas** anunciadas: 10h obrigatórias de divulgação, Cronograma 5, plataforma com split 90/10, retorno da Clínica Allos premium, entrada via avaliados.
- O **marco do dia 5** — aniversário de 3 anos e início do Cronograma 5.

## Identidade visual

Cores e tipografia extraídas de `allos.org.br`:

- Fundo creme `#FDFBF7`, areia `#E8E2D7`, acento terra `#B85A40`.
- Verde Allos: `#1A7A6D`, `#247F73`, `#14564E`.
- Tipografia: **DM Serif Display** + **Cormorant Garamond** (títulos, ar clássico) e **DM Sans** (corpo).

## Como rodar localmente

```bash
python3 -m http.server 8080
```

Depois abra <http://localhost:8080/>.

## Interações

- Clique em qualquer **pilar** do flywheel para ver detalhes (incentivos, estrutura, proposta de valor, cultura).
- Clique em qualquer **adjacência da órbita** para descer até a seção "As adjacências da Allos".
- Botões para pausar o giro e limpar a seleção.

## Estrutura

```
.
├── index.html          # Página única (CSS + JS inline)
├── reuniaogeral.txt    # Transcrição-fonte
└── README.md
```
