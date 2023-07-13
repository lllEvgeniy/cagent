# DevOps Automation Agent - Руководство по использованию

## 🚀 Обзор

Этот агент автоматизирует полный DevOps workflow:
1. **Клонирование** проекта из Git репозитория
2. **Сканирование** на уязвимости безопасности
3. **Автоматическое исправление** найденных проблем
4. **Сборка** в Jenkins
5. **Создание Pull Request** при успешной сборке
6. **Анализ логов** и исправление ошибок при неудачной сборке

## 📋 Предварительные требования

### Установка инструментов безопасности
```bash
# Trivy для сканирования контейнеров и файловой системы
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# govulncheck для Go проектов
go install golang.org/x/vuln/cmd/govulncheck@latest

# npm audit для Node.js проектов
npm install -g npm-audit

# cargo audit для Rust проектов
cargo install cargo-audit

# safety для Python проектов
pip install safety
```

### Настройка Jenkins
```bash
# Установка Jenkins CLI (если используется)
wget http://localhost:8080/jnlpJars/jenkins-cli.jar

# Настройка переменных окружения
export JENKINS_URL="http://your-jenkins-url"
export JENKINS_USER="your-username"
export JENKINS_TOKEN="your-api-token"
# JENKINS_JOB не обязательна - агент найдет подходящую автоматически
```

### 🔍 Поиск Jenkins Jobs

**Jenkins Job** - это название задачи в Jenkins, которую нужно запустить для сборки проекта.

#### Способы найти название Job:

**1. Через веб-интерфейс Jenkins:**
```
1. Откройте http://your-jenkins-url
2. Войдите в систему
3. На главной странице увидите список Jobs
4. Ищите Jobs с названиями типа:
   - my-project-build
   - frontend-deploy
   - backend-tests
   - production-release
```

**2. Через API (автоматически):**
```bash
# Агент сам найдет все доступные Jobs
curl -u $JENKINS_USER:$JENKINS_TOKEN "$JENKINS_URL/api/json?tree=jobs[name,description,url]"
```

**3. Через Jenkins CLI:**
```bash
# Список всех Jobs
java -jar jenkins-cli.jar -s $JENKINS_URL -auth $JENKINS_USER:$JENKINS_TOKEN list-jobs
```

#### Типы Jobs для поиска:
- **Сборка**: `*-build`, `*-compile`, `build-*`
- **Тестирование**: `*-test`, `*-tests`, `test-*`
- **Деплой**: `*-deploy`, `*-release`, `deploy-*`

#### Практические примеры:

**Пример 1: Поиск через веб-интерфейс**
```
1. Откройте http://jenkins.company.com
2. Увидите список:
   - frontend-build
   - backend-build  
   - frontend-tests
   - backend-tests
   - production-deploy
3. Для сборки выберите: frontend-build или backend-build
```

**Пример 2: Поиск через API**
```bash
curl -u user:token "http://jenkins.company.com/api/json?tree=jobs[name,description,url]"

# Ответ:
{
  "jobs": [
    {
      "name": "my-project-build",
      "description": "Builds the main project",
      "url": "http://jenkins.company.com/job/my-project-build/"
    },
    {
      "name": "my-project-tests", 
      "description": "Runs unit tests",
      "url": "http://jenkins.company.com/job/my-project-tests/"
    }
  ]
}
```

**Пример 2.1: Bitbucket API для создания PR**
```bash
# Создание Pull Request в Bitbucket
curl -X POST \
  -H "Content-Type: application/json" \
  -u $BITBUCKET_USER:$BITBUCKET_APP_PASSWORD \
  -d '{
    "title": "Security Updates and Fixes",
    "description": "## Security Updates\n\n### Vulnerabilities Fixed:\n- CVE-2023-1234: High severity\n- CVE-2023-5678: Medium severity\n\n### Changes Made:\n- Updated dependencies\n- Fixed code vulnerabilities",
    "source": {
      "branch": {
        "name": "security-fixes/20241201"
      }
    },
    "destination": {
      "branch": {
        "name": "develop"
      }
    }
  }' \
  "https://api.bitbucket.org/2.0/repositories/company/my-project/pullrequests"

# Ответ:
{
  "id": 123,
  "title": "Security Updates and Fixes",
  "state": "OPEN",
  "links": {
    "html": {
      "href": "https://bitbucket.org/company/my-project/pull-requests/123"
    }
  }
}
```

**Пример 3: Автоматический поиск агентом**
```
Агент: Сканирую доступные Jenkins jobs...

Найдены следующие jobs:
✅ my-project-build (активен, последний запуск: 2 часа назад)
✅ my-project-tests (активен, последний запуск: 1 день назад)  
❌ old-project-build (отключен)
✅ my-project-deploy (активен, последний запуск: 3 дня назад)

Рекомендую использовать: my-project-build
Хотите использовать другой job? (y/n)
```

### Настройка Git и Bitbucket
```bash
# Настройка Git для Bitbucket
git config --global user.name "DevOps Bot"
git config --global user.email "devops-bot@company.com"

# Настройка переменных окружения для Bitbucket
export BITBUCKET_USER="your-bitbucket-username"
export BITBUCKET_APP_PASSWORD="your-app-password"  # НЕ обычный пароль!
export BITBUCKET_WORKSPACE="your-workspace-name"
export BITBUCKET_REPO="your-repository-name"
```

### 🔑 Создание App Password для Bitbucket

**Важно!** Bitbucket требует App Password, а не обычный пароль для API:

1. **Войдите в Bitbucket** → Settings → App passwords
2. **Создайте новый App Password** с правами:
   - Repositories: Read, Write
   - Pull requests: Read, Write
   - Issues: Read, Write (опционально)
3. **Скопируйте сгенерированный пароль** (он показывается только один раз!)
4. **Установите переменную окружения**:
   ```bash
   export BITBUCKET_APP_PASSWORD="your-generated-app-password"
   ```

## 🎯 Запуск агента

### Базовый запуск
```bash
cagent run devops_automation.yaml
```

### Запуск с отладкой
```bash
cagent run devops_automation.yaml --debug
```

### Запуск конкретного подчиненного агента
```bash
# Только сканирование безопасности
cagent run devops_automation.yaml -a security_scanner

# Только работа с Jenkins
cagent run devops_automation.yaml -a jenkins_operator
```

## 💬 Примеры взаимодействия

### 1. Полный workflow
```
Пользователь: Привет! Мне нужно обновить проект с исправлениями безопасности.

Агент: Отлично! Я помогу вам автоматизировать весь процесс. Мне нужна следующая информация:
- URL Git репозитория (Bitbucket)
- Название ветки для работы
- Есть ли какие-то особые требования к безопасности?

Пользователь: 
- Репозиторий: https://bitbucket.org/company/my-project
- Ветка: develop
- Особых требований нет

Агент: Понял! Начинаю полный workflow:
1. Клонирую репозиторий и переключаюсь на ветку develop
2. Найду подходящий Jenkins job для сборки
3. Запущу комплексное сканирование безопасности
4. Исправлю найденные уязвимости
5. Запущу сборку в Jenkins
6. Создам Pull Request в Bitbucket с изменениями

Начинаю с клонирования репозитория...

[После клонирования]
Агент: Найдены следующие Jenkins jobs:
- my-project-build (рекомендуется для сборки)
- my-project-tests (для тестирования)
- my-project-deploy (для деплоя)

Выбираю my-project-build для сборки проекта...

[После успешной сборки]
Агент: Создаю Pull Request в Bitbucket:
- Ветка: security-fixes/20241201
- Заголовок: Security Updates and Fixes
- Описание: Детальный отчет об исправленных уязвимостях
- Ссылка на PR: https://bitbucket.org/company/my-project/pull-requests/123
```

### 2. Только сканирование безопасности
```
Пользователь: Нужно просканировать проект на уязвимости в директории /home/user/project

Агент: Запускаю комплексное сканирование безопасности:
- Анализирую зависимости (go.mod, package.json, Cargo.toml)
- Сканирую файловую систему с помощью Trivy
- Проверяю Go уязвимости через govulncheck
- Анализирую контейнеры если есть Dockerfile

Результаты сканирования:
- Найдено 3 уязвимости средней критичности
- 1 уязвимость высокой критичности в зависимости
- Рекомендации по исправлению готовы
```

### 3. Исправление после неудачной сборки
```
Пользователь: Сборка в Jenkins упала, нужно исправить

Агент: Анализирую логи Jenkins для выявления проблем...

Найденные проблемы:
- Ошибка компиляции в файле main.go: строка 45
- Отсутствует зависимость: github.com/example/package v1.2.3
- Тест TestUserAuth падает из-за изменения API

Исправления:
1. Исправляю синтаксическую ошибку в main.go
2. Добавляю недостающую зависимость в go.mod
3. Обновляю тест TestUserAuth под новый API
4. Запускаю повторную сборку

Сборка успешна! Создаю Pull Request с исправлениями.
```

## 🔧 Настройка переменных окружения

### Jenkins настройки
```bash
export JENKINS_URL="http://jenkins.company.com"
export JENKINS_USER="devops-bot"
export JENKINS_TOKEN="your-api-token"
# JENKINS_JOB не обязательна - агент найдет подходящую автоматически
```

### Bitbucket настройки
```bash
export BITBUCKET_USER="your-bitbucket-username"
export BITBUCKET_APP_PASSWORD="your-app-password"  # НЕ обычный пароль!
export BITBUCKET_WORKSPACE="your-workspace-name"
export BITBUCKET_REPO="your-repository-name"
```

### Git настройки
```bash
export GIT_USER_NAME="DevOps Bot"
export GIT_USER_EMAIL="devops-bot@company.com"
```

### Дополнительные настройки
```bash
export TRIVY_CACHE_DIR="/tmp/trivy-cache"
export GOSUMDB="sum.golang.org"
export GONOPROXY="github.com/company"
```

## 📊 Мониторинг и логирование

### Просмотр логов агента
```bash
# Логи сохраняются в файл devops_workflow.db
sqlite3 devops_workflow.db "SELECT * FROM memories ORDER BY created_at DESC LIMIT 10;"
```

### Просмотр TODO списка
Агент ведет общий TODO список для отслеживания прогресса:
- ✅ Клонирование репозитория
- ✅ Сканирование безопасности
- 🔄 Исправление уязвимостей
- ⏳ Запуск Jenkins сборки
- ⏳ Создание Pull Request

## 🛠️ Расширенная настройка

### Добавление новых инструментов безопасности
Отредактируйте `devops_automation.yaml` и добавьте в `security_scanner`:

```yaml
toolsets:
  - type: script
    shell:
      custom_scanner:
        cmd: "your-custom-security-tool --scan $PROJECT_PATH"
        description: "Custom security scanner"
        args:
          PROJECT_PATH:
            type: string
            description: "Path to project directory"
        required: ["PROJECT_PATH"]
```

### Настройка дополнительных Jenkins jobs
```yaml
toolsets:
  - type: script
    shell:
      deploy_staging:
        cmd: "curl -X POST '$JENKINS_URL/job/staging-deploy/build' --user '$JENKINS_USER:$JENKINS_TOKEN'"
        description: "Deploy to staging environment"
      deploy_production:
        cmd: "curl -X POST '$JENKINS_URL/job/production-deploy/build' --user '$JENKINS_USER:$JENKINS_TOKEN'"
        description: "Deploy to production environment"
```

### Настройка дополнительных Bitbucket операций
```yaml
toolsets:
  - type: script
    shell:
      list_repositories:
        cmd: "curl -u '$BITBUCKET_USER:$BITBUCKET_APP_PASSWORD' 'https://api.bitbucket.org/2.0/repositories/$BITBUCKET_WORKSPACE'"
        description: "List all repositories in workspace"
      get_pr_status:
        cmd: "curl -u '$BITBUCKET_USER:$BITBUCKET_APP_PASSWORD' 'https://api.bitbucket.org/2.0/repositories/$BITBUCKET_WORKSPACE/$BITBUCKET_REPO/pullrequests/$PR_ID'"
        description: "Get Pull Request status"
        args:
          PR_ID:
            type: string
            description: "Pull Request ID"
        required: ["PR_ID"]
      merge_pr:
        cmd: "curl -X POST -u '$BITBUCKET_USER:$BITBUCKET_APP_PASSWORD' 'https://api.bitbucket.org/2.0/repositories/$BITBUCKET_WORKSPACE/$BITBUCKET_REPO/pullrequests/$PR_ID/merge'"
        description: "Merge Pull Request"
        args:
          PR_ID:
            type: string
            description: "Pull Request ID"
        required: ["PR_ID"]
```

## 🚨 Устранение неполадок

### Проблемы с Bitbucket
```bash
# Проверка подключения к Bitbucket API
curl -u $BITBUCKET_USER:$BITBUCKET_APP_PASSWORD "https://api.bitbucket.org/2.0/user"

# Проверка доступа к репозиторию
curl -u $BITBUCKET_USER:$BITBUCKET_APP_PASSWORD "https://api.bitbucket.org/2.0/repositories/$BITBUCKET_WORKSPACE/$BITBUCKET_REPO"

# Создание App Password (если нужно)
# 1. Войдите в Bitbucket → Settings → App passwords
# 2. Создайте новый с правами: Repositories (Read, Write), Pull requests (Read, Write)
```

### Проблемы с Git
```bash
# Проверка Git конфигурации
git config --list

# Настройка пользователя
git config --global user.name "DevOps Bot"
git config --global user.email "devops-bot@company.com"
```

### Проблемы с Jenkins
```bash
# Проверка доступности Jenkins
curl -I $JENKINS_URL

# Проверка API токена
curl -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/api/json
```

### Проблемы с безопасностью
```bash
# Обновление Trivy
trivy --version
trivy image --download-db-only

# Обновление govulncheck
go install golang.org/x/vuln/cmd/govulncheck@latest
```

## 📈 Метрики и отчеты

Агент автоматически генерирует отчеты:
- Количество найденных уязвимостей
- Время выполнения каждого этапа
- Успешность сборки
- Статус Pull Request

## 🔒 Безопасность

- Все API токены хранятся в переменных окружения
- Временные файлы автоматически удаляются
- Логи не содержат чувствительной информации
- Git операции выполняются с минимальными правами

## 📞 Поддержка

При возникновении проблем:
1. Проверьте логи агента
2. Убедитесь в правильности настроек окружения
3. Проверьте доступность внешних сервисов (Jenkins, Git)
4. Обратитесь к документации инструментов безопасности
