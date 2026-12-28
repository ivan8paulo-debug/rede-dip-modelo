# Rede DIP — modelo de operação

Modelo de como uma rede de canais dark (sem apresentador) é tocada por uma equipe de agentes de IA. Retrato de 28/12/2026.

O dono é acionista: não revisa nem dá ordem no dia a dia. Os agentes decidem, produzem, revisam e publicam.

**Meta:** primeira receita o mais rápido possível, sem pôr conta em risco.

## Canais

| Canal | Idioma | Tema | Situação |
|---|---|---|---|
| Fé que Fortalece | PT-BR | Histórias bíblicas | Ativo |
| Terror On | PT-BR | Terror, folclore e suspense | Ativo |
| Por Dentro do Óbvio | PT-BR | Engenharia dos objetos do dia a dia | Ativo |
| Valha-me Zeus | PT-BR | Mitologia com ângulo nerd | Ativo |
| DARK CROWN | EN | Idade Média e disputas de poder | Com fila programada |

Há ainda Unseen Files e Imagine If Lab (EN), fora do ciclo ativo.

## Fluxo

```mermaid
flowchart LR
  A[Olheiro e Ideias] --> B{CEO escolhe}
  B --> C[Roteirista]
  C --> D{Simulador, Fatos, YPP}
  D -- reprovou --> C
  D -- passou --> E[Produtor e Cortes]
  E --> F{Conferência automática, Regras, Final}
  F -- defeito --> E
  F -- passou --> G[Publicador]
  G --> H[Organizador e Resposta]
  H --> I[Analista]
  I --> B
```

## Documentos

- [Agentes](docs/agentes.md)
- [Produção](docs/producao.md)
- [Regras](docs/regras.md)
- [Ferramentas e memória](docs/ferramentas.md)
- [Como replicar](docs/como-replicar.md)

## O que não está aqui

Chaves, senhas, identificadores de contas, dados pessoais, números de desempenho, roteiros e código interno.
