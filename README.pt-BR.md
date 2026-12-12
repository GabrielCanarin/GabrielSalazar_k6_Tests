# Testes de Performance · Grafana k6

[English](README.md) | **Português**

Teste de carga de uma API REST pública feito com Grafana k6. O script aumenta os usuários virtuais em etapas, valida cada resposta e reprova a execução se os limites de tempo ou de erro forem ultrapassados.

## O que o teste faz

- Chama o endpoint de embaralhar cartas da [Deck of Cards API](https://deckofcardsapi.com/)
- Sobe de 10 para 300 usuários virtuais em quatro etapas, em cerca de 5 minutos
- Valida o status e o tempo de resposta de cada requisição

## Limites

| Métrica | Limite |
| --- | --- |
| Requisições com sucesso | acima de 95% |
| Tempo de resposta, percentil 95 | abaixo de 5,7 s |
| Tempo médio de resposta | abaixo de 10 s |
| Requisições com falha | abaixo de 12% |

## Destaques

- **Carga em etapas** para observar como a API se comporta com o aumento do tráfego
- **Métricas próprias** com um `Trend` para a duração e um `Rate` para o sucesso
- **Relatório HTML** gerado no fim da execução em `src/output/index.html`
- **CI:** workflow no GitHub Actions com as actions oficiais do Grafana k6, iniciado manualmente

## Tecnologias

JavaScript · Grafana k6 · GitHub Actions · Prettier

## Como rodar

Instale o [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/) e rode:

```bash
k6 run src/tests/Tests.spec.js
```

O resumo aparece no terminal e o relatório HTML fica em `src/output/index.html`.

## Sobre a carga

O teste manda tráfego real para uma API pública. Rode só de vez em quando, e é por isso que o workflow do CI só começa manualmente.

## Créditos

Construído a partir de um template de k6 de Leandro Ugioni, publicado sob a licença MIT.
