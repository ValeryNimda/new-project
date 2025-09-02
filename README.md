# new-project — репозиторій та гілка `development`

Цей файл — покрокова інструкція для виконання задачі **PROM-42164**: створити публічний репозиторій GitHub `new-project`, додати гілку `development` та внести початкові зміни з використанням Smart Commits для Jira.

> **Передумови**
> - Встановлено **Git** (перевірка: `git --version`).
> - Є обліковий запис GitHub та налаштовано SSH або HTTPS доступ.
> - **[Рекомендовано]** Встановлено GitHub CLI (`gh`) і виконано вхід `gh auth login`.
> - Jira інтегрована з GitHub та **увімкнено Smart Commits** (це робить Jira адміністратор).

---

## 1) Створити каталог і ініціалізувати репозиторій

```bash
mkdir new-project
cd new-project

# Ініціалізація локального репозиторію з основною гілкою 'main'
git init -b main
```

> Якщо ваша версія Git не підтримує `-b main`:
> ```bash
> git init
> git checkout -b main
> ```

---

## 2) Створити публічний репозиторій GitHub і підключити remote `origin`

### Варіант A — **через GitHub CLI (швидко)**
```bash
# Створить public репозиторій 'new-project' на GitHub і одразу підключить/запушить
gh repo create new-project --public --source=. --remote=origin --push
```

### Варіант B — **через веб-інтерфейс**
1. Відкрийте GitHub → **New repository** → назва: `new-project` → **Public** → **Create**.
2. Скопіюйте URL (SSH або HTTPS) і додайте як `origin`:
   ```bash
   git remote add origin <URL_вашого_репозиторію>
   ```

---

## 3) Створити файл `README.md` і додати початковий текст

```bash
echo "# new-project" > README.md
echo "" >> README.md
echo "Initial setup for PROM-42164" >> README.md
```

Підготуємо та закомітимо зміни в `main`:
```bash
git add README.md
git commit -m "init"
git push -u origin main
```

---

## 4) Створити гілку `development` і перейти на неї

```bash
git switch -c development
# якщо старіша версія Git:
# git checkout -b development
```

Переконайтесь, що ви у правильній гілці:
```bash
git branch --show-current
# очікувано: development
```

---

## 5) Додати детальні інструкції в `README.md`

Відкрийте `README.md` в улюбленому редакторі і **замініть** секцію вище на цей повний гайд (або додайте нижче). Потім підготуйте зміни:

```bash
git add README.md
```

---

## 6) Зробити коміт у форматі **Smart Commit** для Jira

> Формат Smart Commit дозволяє додавати коментарі до задачі, логувати час і (за потреби) виконувати перехід статусів. Базовий синтаксис:
> `ISSUE_KEY <commit message> #comment <текст> #time <1h 30m> #<transition-name>`
>
> **Приклади:**  
> - `PROM-42164 #comment Add setup instructions to README #time 30m`  
> - Якщо у вашому воркфлоу є перехід, наприклад `Done`:  
>   `PROM-42164 #comment Added docs #time 30m #done`  
> (назва переходу має існувати у вашому Jira‑воркфлоу)

Зробіть коміт та пуш у `development`:
```bash
git commit -m "PROM-42164 #comment Add setup instructions to README #time 30m"
git push -u origin development
```

---

## 7) Об’єднати зміни з `development` у `main`

**Варіант A — через Pull Request (рекомендовано):**
```bash
gh pr create --title "Merge development into main (PROM-42164)" --body "Merging docs and initial setup" --base main --head development
gh pr merge --merge --delete-branch
```

**Варіант B — локальний merge:**
```bash
git checkout main
git merge --no-ff development -m "Merge development into main for PROM-42164"
git push origin main
```

---

## 8) Перевірити статус та історію

```bash
git status
git log --oneline --decorate --graph --all -n 10
git branch -a
```

> Очікувано: зміни з `development` присутні в `main`. Якщо робили merge локально — гілка `development` може залишитися для подальшої розробки.

---

## 9) Definition of Done (DoD) — як підтвердити

- **Гілка `development`** створена і на неї можна переключитися:  
  ```bash
  git switch development
  ```
- **`README.md`** існує та містить цю інструкцію.  
- Зміни закомічені з повідомленням у форматі **Smart Commit** (див. вище).  
- Зміни з `development` **об'єднані** у `main`.  
- **Посилання на `README.md`** у публічному репозиторії (URL на GitHub).

---

## Додатково: корисні команди

```bash
# Налаштування користувача (разово)
git config --global user.name "Ваше Ім'я"
git config --global user.email "you@example.com"

# Перевірити підключений remote
git remote -v

# Відв'язати локальну гілку від remote tracking (за потреби)
git branch --unset-upstream

# Видалити віддалену гілку (за потреби)
git push origin --delete development
```

---

### Примітки щодо Smart Commits
- `#comment` — додасть коментар у задачу Jira, пов’язану з ключем (напр., `PROM-42164`).  
- `#time 1h 30m` — залогує витрачений час.  
- `#<transition-name>` — виконає перехід стану (наприклад, `#done`, якщо такий перехід існує у вашому воркфлоу).  
Адреса email автора коміту має відповідати акаунту в Jira, а інтеграцію з GitHub має бути налаштовано адміністратором.

---

Успіхів! Якщо потрібна автоматизація, можна винести кроки у makefile або shell‑скрипт.