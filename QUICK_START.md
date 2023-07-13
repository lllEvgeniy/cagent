# 🚀 Быстрый старт с DevOps агентом

## 📋 Пошаговая инструкция

### 1️⃣ Установка cagent

**Вариант A: Через Go (если у вас установлен Go)**
```bash
go install github.com/docker/cagent@latest
```

**Вариант B: Скачать готовый бинарник**
```bash
# Скачайте с https://github.com/docker/cagent/releases
# Для Linux:
wget https://github.com/docker/cagent/releases/latest/download/cagent-linux-amd64
chmod +x cagent-linux-amd64
sudo mv cagent-linux-amd64 /usr/local/bin/cagent
```

**Проверка установки:**
```bash
cagent --version
```

### 2️⃣ Установка инструментов безопасности

```bash
# Trivy (сканирование уязвимостей)
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# govulncheck (для Go проектов)
go install golang.org/x/vuln/cmd/govulncheck@latest

# npm audit (для Node.js проектов)
npm install -g npm-audit

# cargo audit (для Rust проектов)
cargo install cargo-audit

# safety (для Python проектов)
pip install safety
```

**Проверка установки:**
```bash
trivy --version
govulncheck --version
npm audit --version
cargo audit --version
safety --version
```

### 3️⃣ Настройка OpenRouter API ключа

**ВАЖНО!** Агент настроен для работы через OpenRouter - единый API для доступа к множеству ИИ моделей.

#### Получение OpenRouter API ключа:
```bash
# Получите API ключ на https://openrouter.ai/keys
export OPENAI_API_KEY="sk-or-ваш-ключ-здесь"
```

#### Преимущества OpenRouter:
- **Множество моделей**: Claude, GPT-4, Gemini, Llama, Mistral
- **Конкурентные цены**: часто дешевле оригинальных API
- **Единый API**: совместим с OpenAI API
- **Простая настройка**: один API ключ для всех моделей

### 4️⃣ Настройка остальных переменных окружения

Создайте файл `.env` в вашей рабочей директории:

```bash
# Создайте файл с переменными
cat > .env << 'EOF'
# OpenRouter API ключ (единый для всех моделей)
export OPENAI_API_KEY="sk-or-ваш-ключ-здесь"

# Jenkins настройки
export JENKINS_URL="http://your-jenkins-url"
export JENKINS_USER="your-username"
export JENKINS_TOKEN="your-api-token"

# Bitbucket настройки
export BITBUCKET_USER="your-bitbucket-username"
export BITBUCKET_APP_PASSWORD="your-app-password"
export BITBUCKET_WORKSPACE="your-workspace-name"
export BITBUCKET_REPO="your-repository-name"

# Git настройки
export GIT_USER_NAME="DevOps Bot"
export GIT_USER_EMAIL="devops-bot@company.com"
EOF

# Загрузите переменные
source .env
```

### 4️⃣ Создание App Password для Bitbucket

1. **Войдите в Bitbucket** → Settings → App passwords
2. **Создайте новый App Password** с правами:
   - ✅ Repositories: Read, Write
   - ✅ Pull requests: Read, Write
   - ✅ Issues: Read, Write (опционально)
3. **Скопируйте пароль** и обновите `BITBUCKET_APP_PASSWORD` в `.env`

### 5️⃣ Запуск агента

```bash
# Перейдите в директорию с агентом
cd /home/jakins/project/cagent

# Запустите агента
cagent run devops_automation.yaml
```

## 🎯 Первое использование

### Пример диалога:

```
Пользователь: Привет! Нужно обновить проект с исправлениями безопасности.

Агент: Отлично! Мне нужна следующая информация:
- URL Git репозитория (Bitbucket)
- Название ветки для работы
- Есть ли особые требования к безопасности?

Пользователь: 
- Репозиторий: https://bitbucket.org/company/my-project
- Ветка: develop
- Особых требований нет

Агент: Понял! Начинаю workflow:
1. Клонирую репозиторий...
2. Найду подходящий Jenkins job...
3. Просканирую на уязвимости...
4. Исправлю найденные проблемы...
5. Запущу сборку в Jenkins...
6. Создам PR в Bitbucket...

[Агент автоматически выполнит все шаги]
```

## 🔧 Проверка готовности

### Тест OpenRouter API ключа:
```bash
# Проверьте, что OpenRouter API ключ установлен
echo $OPENAI_API_KEY     # Должен показать ключ, начинающийся с sk-or-
```

### Тест подключения к Jenkins:
```bash
curl -u $JENKINS_USER:$JENKINS_TOKEN "$JENKINS_URL/api/json"
```

### Тест подключения к Bitbucket:
```bash
curl -u $BITBUCKET_USER:$BITBUCKET_APP_PASSWORD "https://api.bitbucket.org/2.0/user"
```

### Тест инструментов безопасности:
```bash
# Создайте тестовый проект
mkdir test-project && cd test-project
echo 'package main' > main.go

# Запустите сканирование
govulncheck ./...
trivy fs .
```

## 🚨 Устранение проблем

### Проблема: "ANTHROPIC_API_KEY environment variable is required"
```bash
# Установите OpenRouter API ключ
export OPENAI_API_KEY="sk-or-ваш-ключ-здесь"

# Проверьте, что ключ установлен
echo $OPENAI_API_KEY
```

### Проблема: "cagent: command not found"
```bash
# Добавьте cagent в PATH
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bashrc
source ~/.bashrc
```

### Проблема: "Permission denied" для инструментов
```bash
# Дайте права на выполнение
chmod +x /usr/local/bin/trivy
chmod +x /usr/local/bin/govulncheck
```

### Проблема: "Authentication failed" для Bitbucket
```bash
# Проверьте App Password
echo $BITBUCKET_APP_PASSWORD
# Должен быть длинный строковый пароль, не обычный пароль
```

### Проблема: "Connection refused" для Jenkins
```bash
# Проверьте доступность Jenkins
curl -I $JENKINS_URL
# Должен вернуть HTTP 200
```

## 📝 Готовые команды для копирования

### Полная установка одной командой:
```bash
# Установка cagent
go install github.com/docker/cagent@latest

# Установка инструментов
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
go install golang.org/x/vuln/cmd/govulncheck@latest
npm install -g npm-audit
cargo install cargo-audit
pip install safety

# Установка OpenRouter API ключа (замените на свой!)
export OPENAI_API_KEY="sk-or-ваш-ключ-здесь"

# Создание .env файла
cat > .env << 'EOF'
# OpenRouter API ключ (единый для всех моделей)
export OPENAI_API_KEY="sk-or-ваш-ключ-здесь"

# Jenkins настройки
export JENKINS_URL="http://your-jenkins-url"
export JENKINS_USER="your-username"
export JENKINS_TOKEN="your-api-token"

# Bitbucket настройки
export BITBUCKET_USER="your-bitbucket-username"
export BITBUCKET_APP_PASSWORD="your-app-password"
export BITBUCKET_WORKSPACE="your-workspace-name"
export BITBUCKET_REPO="your-repository-name"

# Git настройки
export GIT_USER_NAME="DevOps Bot"
export GIT_USER_EMAIL="devops-bot@company.com"
EOF

# Загрузка переменных
source .env

# Запуск агента
cagent run devops_automation.yaml
```

## 🔗 OpenRouter интеграция

**OpenRouter** - это агрегатор ИИ моделей, который предоставляет доступ к множеству моделей через единый API.

### ✅ Агент полностью настроен на OpenRouter!

Все модели в агенте используют OpenRouter:
- **Claude 3.5 Sonnet** - для основной работы
- **GPT-4 Omni** - для сложных задач
- **Gemini Pro 1.5** - для анализа
- **Llama 3.1 405B** - для специализированных задач

### Преимущества OpenRouter:
- **Множество моделей**: Claude, GPT-4, Gemini, Llama и другие
- **Конкурентные цены**: часто дешевле оригинальных API
- **Единый API**: совместим с OpenAI API
- **Простая настройка**: один API ключ для всех моделей

### Настройка OpenRouter:

1. **Получите API ключ** на https://openrouter.ai/keys
2. **Установите переменную окружения**:
   ```bash
   export OPENAI_API_KEY="sk-or-ваш-ключ-здесь"
   ```
3. **Готово!** Агент автоматически использует OpenRouter

### Доступные модели в агенте:
- `claude` - Claude 3.5 Sonnet (основная модель)
- `gpt4` - GPT-4 Omni (для сложных задач)
- `gemini` - Gemini Pro 1.5 (для анализа)
- `llama` - Llama 3.1 405B (для специализированных задач)

### Пример использования:
```bash
# Установите OpenRouter API ключ
export OPENAI_API_KEY="sk-or-..."

# Запустите агента
cagent run devops_automation.yaml
```

## ✅ Готово!

Теперь у вас есть полностью настроенный DevOps агент, который может:
- Клонировать проекты из Bitbucket
- Сканировать на уязвимости безопасности
- Автоматически исправлять проблемы
- Запускать сборки в Jenkins
- Создавать Pull Requests в Bitbucket
- **Использовать OpenRouter** для доступа к множеству ИИ моделей (Claude, GPT-4, Gemini, Llama)

Просто запустите `cagent run devops_automation.yaml` и следуйте инструкциям! 🎉
