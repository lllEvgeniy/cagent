# 🚨 Устранение ошибки 422 в DevOps агенте

## Что такое ошибка 422?

**HTTP 422 Unprocessable Entity** означает, что сервер понимает запрос, но не может его обработать из-за семантических ошибок.

## 🔍 Возможные причины ошибки 422:

### 1. **Конфликт моделей**
- Все подчиненные агенты используют одну модель
- Модель `deepseek/deepseek-chat-v3.1:free` может иметь ограничения

### 2. **Проблемы с OpenRouter API**
- Неправильный API ключ
- Превышение лимитов запросов
- Неподдерживаемая модель

### 3. **Конфликт конфигурации**
- Дублирование настроек между агентами
- Неправильные параметры модели

## ✅ Решения:

### Решение 1: Использовать разные модели для каждого агента

```yaml
models:
  claude:
    provider: openai
    model: anthropic/claude-3.5-sonnet
    base_url: "https://openrouter.ai/api/v1"
    max_tokens: 64000
  gpt4:
    provider: openai
    model: openai/gpt-4o-mini
    base_url: "https://openrouter.ai/api/v1"
    max_tokens: 64000
  gemini:
    provider: openai
    model: google/gemini-pro-1.5
    base_url: "https://openrouter.ai/api/v1"
    max_tokens: 64000
  llama:
    provider: openai
    model: meta-llama/llama-3.1-8b-instruct
    base_url: "https://openrouter.ai/api/v1"
    max_tokens: 64000

agents:
  root:
    model: claude
  project_manager:
    model: gpt4
  security_scanner:
    model: gemini
  vulnerability_fixer:
    model: llama
  jenkins_operator:
    model: gpt4
  git_manager:
    model: gemini
```

### Решение 2: Использовать стабильную конфигурацию

```bash
# Используйте стабильную версию агента
cagent run devops_automation_stable.yaml
```

### Решение 3: Проверить API ключ

```bash
# Проверьте OpenRouter API ключ
echo $OPENAI_API_KEY

# Должен начинаться с sk-or-
# Если нет, получите новый ключ на https://openrouter.ai/keys
```

### Решение 4: Использовать нативные провайдеры

```yaml
models:
  claude:
    provider: anthropic
    model: claude-sonnet-4-0
    max_tokens: 64000
  openai:
    provider: openai
    model: gpt-4o-mini
    max_tokens: 64000
```

## 🔧 Диагностика:

### Проверка API ключа:
```bash
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
     -H "Content-Type: application/json" \
     https://openrouter.ai/api/v1/models
```

### Проверка доступности моделей:
```bash
curl -H "Authorization: Bearer $OPENAI_API_KEY" \
     -H "Content-Type: application/json" \
     https://openrouter.ai/api/v1/models | grep -E "(claude|gpt|gemini|llama)"
```

### Тест простого запроса:
```bash
curl -X POST https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "anthropic/claude-3.5-sonnet",
    "messages": [{"role": "user", "content": "Hello"}],
    "max_tokens": 10
  }'
```

## 📋 Пошаговое устранение:

1. **Проверьте API ключ**:
   ```bash
   echo $OPENAI_API_KEY
   ```

2. **Используйте стабильную конфигурацию**:
   ```bash
   cagent run devops_automation_stable.yaml
   ```

3. **Если проблема остается, используйте нативные провайдеры**:
   ```bash
   export ANTHROPIC_API_KEY="sk-ant-..."
   export OPENAI_API_KEY="sk-..."
   ```

4. **Проверьте логи**:
   ```bash
   cagent run devops_automation.yaml --debug
   ```

## 🎯 Рекомендации:

- **Используйте разные модели** для каждого агента
- **Проверяйте API ключи** перед запуском
- **Используйте стабильные модели** вместо экспериментальных
- **Мониторьте лимиты** OpenRouter API

## 📞 Если проблема остается:

1. Проверьте логи агента с флагом `--debug`
2. Убедитесь в правильности API ключей
3. Попробуйте использовать нативные провайдеры
4. Обратитесь к документации OpenRouter
