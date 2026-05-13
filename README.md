# RetainBeat — MVP предсказания оттока подписчиков (KKBox)

ML-сервис, который ранжирует пользователей по риску оттока, чтобы тратить промо-бюджет только на тех, кто действительно собирается уйти. MVP на открытых данных Kaggle KKBox Churn Prediction Challenge.

- Бейзлайн: Logistic Regression
- Прод-кандидат: CatBoost (`auto_class_weights='Balanced'`)
- Метрика качества: ROC-AUC
- Бизнес-метрика: экономия бюджета на удержание vs. подход «скидка всем»

## Структура

```
.
├── notebooks/
│   └── mvp_retainbeat.ipynb
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Запуск

### 1. Клонируй и поставь зависимости

```bash
git clone <repo-url>
cd retainbeat
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Настрой доступ к Kaggle API

Нужен токен с https://www.kaggle.com/settings → API → **Create New Token** (скачается `kaggle.json` с полями `username` и `key`).

Дальше выбери **один** из вариантов:

**A. Через `.env` (рекомендуется для этого проекта)**

```bash
cp .env.example .env
# открой .env и подставь свои KAGGLE_USERNAME и KAGGLE_KEY
```

Ноутбук сам подтянет переменные через `python-dotenv`.

**B. Через стандартный `~/.kaggle/kaggle.json`**

```bash
mkdir -p ~/.kaggle
mv /path/to/kaggle.json ~/.kaggle/kaggle.json
chmod 600 ~/.kaggle/kaggle.json
```

**C. В Google Colab**

В левой панели открой *Secrets* (значок ключа) и добавь два секрета: `KAGGLE_USERNAME` и `KAGGLE_KEY`. В начале ноутбука прокинь их в `os.environ`:

```python
from google.colab import userdata
import os
os.environ['KAGGLE_USERNAME'] = userdata.get('KAGGLE_USERNAME')
os.environ['KAGGLE_KEY']      = userdata.get('KAGGLE_KEY')
```

### 3. Прими правила соревнования

Зайди на https://www.kaggle.com/competitions/kkbox-churn-prediction-challenge/rules и нажми **I Understand and Accept**, иначе API вернёт 403.

### 4. Запусти ноутбук

```bash
jupyter notebook notebooks/mvp_retainbeat.ipynb
```

## Безопасность

- Никаких ключей и токенов в коде или ноутбуке.
- `.env`, `kaggle.json`, выгруженные данные и обученные модели — в `.gitignore`.
- Перед коммитом ноутбука желательно очищать выводы: `jupyter nbconvert --clear-output --inplace notebooks/mvp_retainbeat.ipynb` (или поставить pre-commit hook `nbstripout`).

## Если ключ всё-таки утёк

1. Немедленно отзови токен в https://www.kaggle.com/settings → **Expire API Token**.
2. Сгенерируй новый.
3. Удаление файла из последнего коммита **не** удаляет его из истории git — используй `git filter-repo` или BFG Repo-Cleaner и сделай force-push, а в идеале считай ключ скомпрометированным навсегда.
