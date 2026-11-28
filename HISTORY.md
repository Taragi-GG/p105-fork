# История команды

## Проект

Сериал «Орион: потерянная связь».
Команда из восьми участников совместно разработала восемь серий второго сезона.

## Чек-лист событий

- [x] Атомарные коммиты участников:
  - @NaVi-4oK (капитан): `a10e543`
  - @Dragunov37: `a3112e6`
  - @va-podd: `d3ff515`
  - @kollossjoms: `04d9b64`
  - @mishany777: `e852aea`
  - @Taragi-GG: `55d3cc5`
  - @VFlovOne: `42217d0`
  - @calyakinegor-eng: `ea0f7ed`

- [x] Естественный конфликт разрешён:
  `abf92fe8d984e350c5b749621331fe50796fbf34`.
  Объединены две версии release-notes.md при восстановлении stash.
  Дополнительно разрешён конфликт HISTORY.md при объединении изменений PR #25 и PR #26.

- [x] Внутренняя несогласованность:
  обнаружено дублирование пятой серии после `eea23d2`.
  Нарушение конкретного сценария S1–S6 не доказано.

- [x] Git bisect:
  - good: `62a928fd73a4d0c4eebf9c55beafb21004273c6d`
  - bad: `eea23d2ee72ac7fca315391a2baa788577eb0a4f`
  - culprit: `eea23d2ee72ac7fca315391a2baa788577eb0a4f`

- [x] Решение:
  - Fix: `a4396a1de364709abcfc4e195c4ffe40add94e99` — устранено дублирование пятой серии.
  - Подтяжка: `a10e54365747b1475a295f22e95c29ee02c9b31c` — дополнен канон правилом автономного аварийного питания шлюза.

- [ ] Rebase: старый и новый хеши не зафиксированы.

- [x] PR + review:
  https://github.com/Taragi-GG/p105-fork/pull/1

- [ ] Cherry-pick / backport: не подтверждён.

- [x] Тег v0.4 и release notes:
  release-notes.md и Тег v0.4 подготовлен, Git-тег пока не создан.

- [x] TBD: короткоживущая ветка fix/airlock-power,
  коммит `a10e543`, быстрое объединение с main.
  https://github.com/Taragi-GG/p105-fork/pull/22

- [ ] GitFlow: backport в release/v0.3 не подтверждён.

## Рефлексия

Наиболее сложным этапом оказалось объединение изменений участников в общих файлах канона и оглавления.
При интеграции пятой серии возникло дублирование текста, причину которого удалось установить с помощью git bisect.
Дублирование было устранено настоящим исправлением, а механизм аварийного питания шлюза объяснён дополнительным правилом канона — «подтяжкой».
Практика позволила освоить совместную работу с ветками, pull request, review, разрешение конфликтов и поиск проблемных коммитов.

## Схема истории

Упрощённая схема ключевых событий истории Git.
Промежуточные коммиты опущены, точки ответвления показаны схематично.

```mermaid
gitGraph
  commit id: "7d12e1a"
  branch canon-v1
  commit id: "955343b"
  checkout main
  merge canon-v1 id: "62a928f"

  commit id: "9cf3ff2"

  branch scene-01
  commit id: "d6aadf9"
  checkout main
  merge scene-01 id: "3e49f98"

  branch scene-06
  commit id: "55d3cc5"
  checkout main
  merge scene-06 id: "9741646"

  branch scene-02
  commit id: "a3112e6"
  checkout main
  merge scene-02 id: "074bdd0"

  branch scene-04
  commit id: "04d9b64"
  checkout main
  merge scene-04 id: "17337f9"

  branch scene-03
  commit id: "854a5b8"
  checkout main
  merge scene-03 id: "d7f9ee7"

  branch scene-07
  commit id: "42217d0"
  checkout main
  merge scene-07 id: "307b1d2"

  commit id: "51c76da"

  branch scene-05
  commit id: "71f4f56"
  checkout main
  merge scene-05 id: "eea23d2" type: HIGHLIGHT

  branch fix-scene-05
  commit id: "a4396a1"
  checkout main
  merge fix-scene-05 id: "ec0a511"

  branch update-scene-08
  commit id: "ea0f7ed"
  checkout main
  merge update-scene-08 id: "ed632d5"

  branch update-scene-05
  commit id: "ec2083f"
  checkout main
  merge update-scene-05 id: "2c2a34b"

  branch fix-airlock-power
  commit id: "a10e543"
  checkout main
  merge fix-airlock-power id: "d7294bd"

  branch release-files
  commit id: "5bc5a05"
  commit id: "bb4065e"
  checkout main
  merge release-files id: "da1dd2c"

  branch release-notes
  commit id: "5eeff47"
  checkout main
  merge release-notes id: "0e214a9"

  branch docs-season-report
  commit id: "abf92fe"

  checkout main
  branch update-history
  commit id: "2dc09e7"
  checkout main
  merge update-history id: "c679d3d"
```
