# Ju Studio

Interface do gerador de modelos com IA da Comunidade da Ju.

Por enquanto é só o layout: serve para captura de tela em criativos e como
esqueleto da ferramenta que vai rodar sobre a API do Gemini.

## Rodar

```bash
python3 -m http.server 8080
```

Depois abra http://localhost:8080

## Estrutura da tela

- **Sidebar** — Criar (gerar, modelos, poses, cenários, guarda-roupa),
  Publicar (galeria, agendador, respostas) e Conta (ganhos, configurações)
- **Painel de controle** — 3 passos: escolher a modelo, descrever a cena,
  ajustes rápidos. Sliders de fidelidade do rosto, realismo e variação
- **Galeria** — grade das gerações, uma em andamento, e histórico de prompts

As imagens da galeria estão desfocadas via CSS (`.card img { filter: blur() }`),
porque a tela é fotografada para anúncio. As miniaturas dos presets ficam nítidas.

## Quando ligar no Gemini

O layout já mapeia para o que a API espera:

| elemento da tela | vira o quê na chamada |
|---|---|
| campo "descreva a cena" | prompt do usuário |
| tags (+ realismo de pele, etc) | sufixos concatenados ao prompt |
| seletores de cenário/roupa/luz | sufixos concatenados ao prompt |
| preset da modelo | imagem de referência |
| fidelidade do rosto | peso da referência |
| seed no canto do card | regerar variações da mesma pessoa |
| gerar 4 variações | número de candidatos por chamada |
