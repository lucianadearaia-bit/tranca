# PRD - Tranca: placar do dia

| Item | Valor |
|---|---|
| Produto | App web Tranca |
| Versão do documento | 1.0 |
| Data | 30/11/2026 |
| Base | Adaptado do Baravilhosas (Magali Bernal) |

---

## 1. Contexto

Partidas avulsas de tranca em duplas. A cada encontro, a lista de jogadores é montada na hora. Não há grupo fixo, temporada anual nem ranking acumulado: o que importa é o **ranking do dia** daquele jogo.

## 2. Objetivo

App leve para lançar pontos (súmula ou direto), ver o ranking do encontro, imprimir e gerar imagem para WhatsApp.

**Metas**
- Montar a lista de jogadores e lançar um encontro em poucos minutos pelo celular.
- Ranking do dia calculado automaticamente.
- Impressão A4 e PNG com um clique.

## 3. Personas e acesso

| Persona | Acesso | O que faz |
|---|---|---|
| Editora | Senha de edição | Cria jogos, inclui jogadores, lança pontos, corrige e exclui |
| Participante | Senha de leitura | Consulta jogos, ranking do dia, imprime e compartilha |

Nenhuma tela de dados abre sem uma das duas senhas (exceto modo demonstração sem Firebase).

## 4. Escopo

### 4.1 Dentro do MVP

1. **Jogos**: data e lista de jogadores do encontro. Status "agendado" ou "realizado".
2. **Lançamento de pontos**:
   - **Súmula**: duas duplas, até 4 rodadas, conversão automática pela tabela de diferença.
   - **Lançamento direto**: ponto de cada jogador em cada jogo da noite (1º a 4º).
3. **Ranking do dia** apenas (sem ranking geral).
4. **Impressão e compartilhamento**: A4 e PNG do ranking do dia; folha de anotações em branco.
5. **Pessoas**: nomes reaproveitáveis ao montar listas; sem tipo integrante/convidada.

### 4.2 Fora do escopo

- Temporadas anuais, arquivamento, ranking acumulado.
- Grupo fixo e filtro "só o grupo / com convidadas".
- Importação de planilha histórica.
- Sorteio de duplas, rateio, notificações.

## 5. Regras de negócio

### 5.1 Conversão da diferença em pontos (súmula)

| Diferença | Vencedores | Perdedores |
|---|---|---|
| 0 a 100 | 10 | 10 |
| 110 a 300 | 11 | 9 |
| 310 a 500 | 12 | 8 |
| 510 a 800 | 13 | 7 |
| 810 a 1000 | 14 | 6 |
| 1010 a 1300 | 15 | 5 |
| 1310 a 1500 | 16 | 4 |
| 1510 a 1800 | 17 | 3 |
| 1810 a 2000 | 18 | 2 |
| 2010 a 2300 | 19 | 1 |
| 2310 a 2500 | 20 | 0 |
| 2510 a 2800 | 21 | -1 |
| 2810 ou mais | 22 | -2 |

A tabela fica em `scoreTable` no documento do jogo.

### 5.2 Totais e ranking

- **Total do dia** = soma dos pontos nos jogos da noite.
- Ordem decrescente; empate divide posição (1º, 2º, 2º, 4º); empatados em ordem alfabética.
- Totais e rankings são **calculados**, nunca gravados.

## 6. Requisitos funcionais

| ID | Requisito | Quem |
|---|---|---|
| RF01 | Entrar com senha de edição ou leitura | Todas |
| RF02 | Ver lista de jogos | Todas |
| RF03 | Abrir o ranking do dia de um jogo | Todas |
| RF04 | Imprimir e salvar imagem do ranking do dia | Todas |
| RF05 | Criar, editar e excluir jogos (data e jogadores) | Editora |
| RF06 | Lançar súmula com conversão automática | Editora |
| RF07 | Lançar ou corrigir pontos direto | Editora |
| RF08 | Folha de anotações em branco | Editora |
| RF09 | Gerenciar nomes e baixar backup | Editora |

## 7. Requisitos não funcionais

- Um único `index.html` na raiz; restante em pastas.
- Responsivo mobile-first; texto ≥ 16 px; toque ≥ 44 px.
- Visual baseado nos naipes (`assets/img/logo.jpeg`): vermelho, carvão, fundo claro.
- Firebase exclusivo do Tranca.

## 8. Arquitetura

```mermaid
flowchart LR
  user[Participante no celular] --> page[index.html]
  page --> auth[Firebase Auth]
  auth --> db[Firestore]
```

- **Hospedagem**: GitHub Pages (ou similar).
- **Dados**: Firebase Firestore.
- **Senhas**: contas `leitura@tranca.app` e `editora@tranca.app`.
- Sem `FIREBASE_CONFIG`, modo demo com `localStorage`.

### Estrutura

```
index.html
assets/img/logo.jpeg
firebase/firestore.rules
docs/PRD.md
docs/CONFIGURACAO.md
```

## 9. Modelo de dados

| Caminho | Campos |
|---|---|
| `persons/{id}` | `id`, `name` |
| `games/{id}` | `date`, `players[]`, `status`, `scores`, `sumulas[]`, `scoreTable[]`, `attendees[]` (folha) |

Item de `sumulas[]`: `game`, `table`, `pairA[]`, `pairB[]`, `roundsA[]`, `roundsB[]`, `totalA`, `totalB`, `difference`, `pointsA`, `pointsB`.
