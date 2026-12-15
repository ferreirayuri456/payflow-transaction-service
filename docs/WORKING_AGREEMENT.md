# Working Agreement — PayFlow

Como o trabalho no PayFlow é planejado, feito e entregue. Vale para os 4 repositórios
(`payflow-transaction-service`, `payflow-fraud-service`, `payflow-account-service`,
`payflow-notification-service`).

## Cadência

- **Sprints de 2 semanas**, seguindo a ordem do backlog (Sprint 0 — Fundação até Sprint 7).
- **Planning** no início da sprint: escolher as issues da sprint e movê-las de *Backlog* para *Ready*.
- **Review + retro** no fim da sprint: o que foi entregue, o que travou e o que muda na próxima.
  O resumo fica em `docs/sprints/sprint-N.md`.

## Quadro (GitHub Project)

Um único quadro acompanha os 4 repositórios.

| Coluna | Significado |
|---|---|
| Backlog | Issue criada, ainda não priorizada |
| Ready | Atende à Definition of Ready; pode ser puxada |
| In progress | Em desenvolvimento, com branch aberta |
| Review | PR aberto, aguardando revisão e CI verde |
| Done | PR mergeado e issue fechada |

**Limite de WIP: 2 issues em *In progress*.** Antes de puxar uma terceira, termine
(ou devolva para *Ready*) uma das que estão abertas.

## Definition of Ready

Uma issue só vai para *Ready* quando:

- [ ] O objetivo está claro no **Contexto**
- [ ] Tem **critérios de aceite** verificáveis
- [ ] As **dependências** (`Depende de`) estão concluídas
- [ ] Cita as **regras de negócio** (RN-xx / C-xx) do documento de negócio, quando houver
- [ ] Tem **estimativa** em pontos

## Definition of Done

Uma issue só vai para *Done* quando:

- [ ] Todos os critérios de aceite foram atendidos
- [ ] Há **testes automatizados** cobrindo os critérios (quando a issue tem código)
- [ ] `./mvnw verify` passa local e no **CI** (verde no PR)
- [ ] O PR foi revisado e mergeado na `main`
- [ ] Decisões relevantes registradas em um **ADR** (`docs/adr/`)
- [ ] README atualizado, se algo mudou na forma de rodar o projeto

## Fluxo de trabalho

1. Atualizar a `main` local: `git checkout main` e `git pull`
2. Criar a branch **sem seguir a `main`**:
   `git checkout -b <tipo>/TX-xx-descricao-curta --no-track`
   (ex.: `feat/TX-08-money`, `chore/TX-06-ci`)
3. Commits pequenos e frequentes (ver padrão abaixo)
4. Primeiro push: `git push -u origin <branch>`
5. Abrir o PR para a `main` com **`Closes #n`** na descrição
6. Merge só com **CI verde** e revisão feita
7. **Nunca** fazer push direto na `main`

## Padrão de commits

[Conventional Commits](https://www.conventionalcommits.org/) com o código da issue no escopo:

```
<tipo>(TX-xx): descrição no imperativo
```

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade de negócio |
| `fix` | Correção de bug |
| `test` | Só testes |
| `refactor` | Mudança de código sem alterar comportamento |
| `docs` | Documentação (README, ADR, working agreement) |
| `chore` | Infraestrutura, build, dependências, CI, docker-compose |

Exemplos:

```
feat(TX-08): add Money value object
chore(TX-06): add CI workflow and badge
docs(TX-07): add working agreement and ADR template
```

## Quando escrever um ADR

Sempre que uma decisão for difícil de desfazer ou não for óbvia para quem chega ao projeto:
escolha de tecnologia, padrão de arquitetura, troca de abordagem ou exceção a este acordo.
Use o modelo `docs/adr/0000-template.md` e numere em sequência (`0001-...`, `0002-...`).
