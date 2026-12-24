# Магистерская диссертация: ИИ и БПЛА в животноводстве

**Тема:** Мал шаруашылығында жасанды интеллект және ұшқышсыз ұшу аппараттарын қолдану

Этот репозиторий — рабочее место для практической части диссертации.
Руководитель готовит учебные модули, автор их выполняет и отправляет на проверку.

- План практической части: [practice/PLAN.md](practice/PLAN.md)
- Журнал исследования: [practice/journal.md](practice/journal.md)
- Учебные заметки (объяснения понятий): [practice/notes/](practice/notes/)
- Материалы по диссертации (статья, теория, требования кафедры): [materials/](materials/)

## Модули

| Модуль | Тема | Ноутбук | Ветка |
|---|---|---|---|
| 0–1 | облачная видеокарта, изображение как числа, первый запуск YOLO, почему готовая модель не видит скот с дрона | [module-01-intro-yolo.ipynb](practice/notebooks/module-01-intro-yolo.ipynb) · [в Colab](https://colab.research.google.com/github/temir8173/magistr/blob/main/practice/notebooks/module-01-intro-yolo.ipynb) | `module-1` |
| 2 | формат разметки YOLO, размеры животных, дубли и утечка данных, сборка общего датасета коров и овец | [module-02-dataset.ipynb](practice/notebooks/module-02-dataset.ipynb) · [в Colab](https://colab.research.google.com/github/temir8173/magistr/blob/main/practice/notebooks/module-02-dataset.ipynb) | `module-2` |
| 3 | свёртка и карты признаков, устройство YOLO (backbone, neck, head), модели n/s/m, дообучение против обучения с нуля, NMS | [module-03-yolo-inside.ipynb](practice/notebooks/module-03-yolo-inside.ipynb) · [в Colab](https://colab.research.google.com/github/temir8173/magistr/blob/main/practice/notebooks/module-03-yolo-inside.ipynb) | `module-3` |

Для модуля 0–1 понадобятся учебные снимки из [practice/data/samples/](practice/data/samples/).
Модуль 2 скачивает данные сам, видеокарта для него не нужна.
Модулю 3 нужны видеокарта и датасет `magistr-livestock` из модуля 2 (*Add Input* → *Your Datasets*).

---

## 1. Установка (Windows, один раз)

WSL и Docker **не нужны**. Нейросети обучаются в облаке через браузер
(Kaggle, запасной вариант — Google Colab), на компьютере нужен только лёгкий
набор программ.

### 1.1 Git
1. Скачать и установить: https://git-scm.com/download/win
   (все настройки по умолчанию подходят).
2. Открыть **PowerShell** и представиться Git'у:
   ```powershell
   git config --global user.name "Имя Фамилия"
   git config --global user.email "ваша@почта"
   ```

### 1.2 GitHub
1. Завести аккаунт на https://github.com (если нет).
2. Принять приглашение в репозиторий `temir8173/magistr` (придёт на почту).

### 1.3 Python 3.12
1. Скачать с https://www.python.org/downloads/windows/
2. **При установке обязательно поставить галочку «Add python.exe to PATH».**
   Нужна версия **3.10 или новее** (рекомендуется 3.12): на более старых
   библиотеки из `requirements.txt` не установятся.
3. Проверить в новом окне PowerShell:
   ```powershell
   python --version
   ```

### 1.4 VS Code
1. Установить: https://code.visualstudio.com
2. Во вкладке Extensions поставить расширения **Python** и **Jupyter** (от Microsoft).

### 1.5 Скачать проект и установить библиотеки
```powershell
cd ~\Documents
git clone https://github.com/temir8173/magistr.git
cd magistr
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
Если PowerShell пишет, что выполнение скриптов запрещено, один раз выполнить:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
и повторить активацию.

### 1.6 Kaggle — основная площадка для обучения
Kaggle (kaggle.com, принадлежит Google) даёт бесплатную видеокарту примерно
на **30 часов в неделю** (точный остаток виден в профиле), сессию до 12 часов
и умеет обучать модель **в фоне при закрытом браузере**.

1. Зарегистрироваться на https://www.kaggle.com (можно через Google-аккаунт).
2. **Подтвердить номер телефона:** аватар → *Settings* → *Phone verification*.
   Без этого Kaggle не даёт видеокарту и интернет в ноутбуке.
3. Сообщить руководителю свой логин Kaggle — через Kaggle будем делиться
   общим датасетом коров и овец (начиная с модуля 2).

Датасеты и обученные модели храним на Kaggle (приватные датасеты): в GitHub
они не помещаются.

### 1.7 Google Colab — запасная площадка
Нужен только обычный Google-аккаунт. Бесплатная видеокарта в Colab выдаётся
не всегда — пользуемся им, если Kaggle недоступен или закончилась недельная квота.

### 1.8 Claude Code (по желанию)
Помощник-наставник прямо в VS Code или терминале. Нужна подписка Claude.
Установка: https://docs.claude.com/en/docs/claude-code/setup

В проекте есть файл [CLAUDE.md](CLAUDE.md) — в нём правила, по которым Claude
**объясняет и помогает разобраться, но не делает работу за вас**.
Цель — чтобы вы сами понимали каждый шаг и уверенно отвечали на защите.

---

## 2. Как работаем: цикл одного модуля

```
Руководитель выкладывает модуль в main
        ↓
Автор: git pull → новая ветка module-N
        ↓
Автор: ноутбук на Kaggle → журнал → ответы на вопросы → результаты
        ↓
Автор: commit → push → Pull Request
        ↓
Руководитель: комментарии в PR  →  (если нужно — исправления)
        ↓
Короткий созвон: автор своими словами объясняет, что сделал
        ↓
PR принят → следующий модуль
```

### 2.1 Начать модуль
```powershell
cd ~\Documents\magistr
git checkout main
git pull
git checkout -b module-1
```

### 2.2 Где запускать ноутбук

Ноутбуки сами определяют, где запущены, и работают в любом из трёх мест.

**Kaggle (основной вариант)**
1. https://www.kaggle.com → *Create* → **New Notebook**.
2. *File* → **Import Notebook** → загрузить файл `.ipynb` из своей копии
   репозитория (`practice/notebooks/...`).
3. Правая панель *Session options*: **Accelerator → GPU T4 x2**,
   **Internet → On**.
4. Если модулю нужны файлы (например, учебные снимки) — правая панель *Input* →
   **Upload** → *New Dataset* → выбрать файлы. Подробности — в самом ноутбуке.
5. Когда закончили: откройте сохранённую версию (не редактор: там лежит черновик
   без результатов) → ⋮ → **Download code** → сохранить в своей ветке
   отдельным файлом `practice/results/module-N/module-0N-executed.ipynb`
   (см. п. 2.3). Файлы результатов скачиваются из панели *Output*.
6. Для долгого обучения (с модуля 4): *Save Version* → **Save & Run All (Commit)** —
   ноутбук выполнится в фоне, браузер можно закрыть. Результаты будут
   в разделе *Output* этой версии.
7. Неиспользуемую сессию останавливайте (кнопка ⏻ вверху): квота видеокарты
   тратится, пока сессия включена, даже если ничего не считается.

**Google Colab (запасной)**
- Открыть ноутбук по ссылке «в Colab» из таблицы модулей (для приватного
  репозитория Colab один раз попросит доступ к GitHub) или загрузить файл:
  *File → Upload notebook*.
- Видеокарта: *Runtime → Change runtime type → T4 GPU*.
- Сохранить: *File → Download → .ipynb* → положить как
  `practice/results/module-N/module-0N-executed.ipynb` (см. п. 2.3).

**Свой компьютер (VS Code)**
- Открыть `.ipynb` в VS Code → справа вверху *Select Kernel* → выбрать `.venv`.
- Подходит для модулей без обучения (0–1, прототип, экономика). Обучение на
  ноутбуке без видеокарты NVIDIA будет очень долгим.

### 2.3 Что сдаётся по каждому модулю
| Что | Куда |
|---|---|
| Выполненный ноутбук (с результатами запуска) | `practice/results/module-N/module-0N-executed.ipynb` |
| Запись в журнале исследования | `practice/journal.md` |
| Ответы на контрольные вопросы | `practice/answers/module-N.md` (шаблон: `_template.md`) |
| Таблицы, графики, примеры (если есть) | `practice/results/module-N/` |

Исходные ноутбуки в `practice/notebooks/` **не заменяйте** выполненными.
Руководитель их обновляет, и если в вашей ветке тот же файл изменён, при
`git merge main` возникнет конфликт, который в ноутбуке почти невозможно
разрешить вручную.

### 2.4 Отправить на проверку
```powershell
git add .
git commit -m "Модуль N: краткое описание"
git push -u origin module-N
```
Затем на GitHub нажать **Compare & pull request** → создать Pull Request в `main`.

Комментарии руководителя появятся прямо в Pull Request. Исправления —
в той же ветке: `commit` → `push`, PR обновится сам.

---

## 3. Что НЕ кладём в Git

- датасеты и обученные модели (`*.pt`, `*.onnx`) — на Kaggle (приватные датасеты);
- презентации `*.pptx` — передаём отдельно;
- папку `.venv` и служебные файлы.

Всё это уже прописано в `.gitignore`.

---

## 4. Структура

```
magistr/
  README.md            ← этот файл
  CLAUDE.md            ← правила для Claude-наставника
  requirements.txt     ← Python-библиотеки
  materials/           ← статья, теория, требования кафедры
    requirements/      ← методички и требования кафедры
  practice/
    PLAN.md            ← план практической части
    journal.md         ← журнал исследования (ведёт автор)
    notes/             ← учебные заметки: объяснения понятий
    answers/           ← ответы на контрольные вопросы по модулям
    notebooks/         ← ноутбуки (Kaggle / Colab / локально)
    data/              ← учебные образцы и описание данных (сами данные — на Kaggle)
    results/           ← таблицы, графики, примеры детекций
    app/               ← прототип Streamlit
    economics/         ← экономический расчёт
    chapter/           ← текст главы (рус → каз)
```
