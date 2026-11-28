# История команды

## Проект

Сериал «Орион: потерянная связь».

Команда из восьми участников совместно разработала
восемь серий второго сезона.

## Чек-лист событий

- [ ] Атомарные коммиты от каждого участника — требуется сверка.
- [ ] Естественный конфликт в index.md — требуется хеш разрешения.
- [ ] Внутренняя несогласованность: обнаружено дублирование
  пятой серии после eea23d2. Нарушение S1 не доказано.
- [x] Git bisect: good=62a928f, bad=eea23d2, culprit=eea23d2.
- [x] Fix: устранено дублирование пятой серии — a4396a1.
  Подтяжка: уточнено аварийное питание шлюза — a10e543.
- [ ] Rebase — требуется подтверждение старого и нового хешей.
- [x] PR + review:
  https://github.com/Taragi-GG/p105-fork/pull/22
- [ ] Cherry-pick / backport.
- [ ] Тег v0.4 и release notes.
- [x] TBD: короткоживущая ветка fix/airlock-power — a10e543.
- [ ] GitFlow: release-ветка и backport.

## Рефлексия

Наиболее сложным этапом оказалось объединение изменений
участников в общих файлах канона и оглавления.
При интеграции пятой серии возникло дублирование текста,
причину которого удалось установить с помощью git bisect.
Дублирование было устранено настоящим исправлением,
а механизм аварийного питания шлюза объяснён дополнительным
правилом канона — «подтяжкой».
Практика позволила освоить совместную работу с ветками,
pull request, review и поиск проблемных коммитов.

## Схема истории

Упрощённая схема ключевых событий истории Git.
Промежуточные коммиты опущены.

```mermaid
gitGraph
  commit id: "7d12e1a"
  branch canon-v1
  commit id: "955343b"
  checkout main
  merge canon-v1 id: "62a928f"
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
```
