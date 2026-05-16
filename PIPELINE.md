# CI/CD Pipeline для Laravel

## Общая схема
Пайплайн запускается при push или PR в ветки `dev`, `qa`, `main`.

### Шаги:
1. **Tests (PHPUnit)**
   - Запуск всех тестов Laravel
   - Требование: покрытие кода ≥ 50%
   - Остановка пайплайна при ошибке или низком покрытии

2. **Static Analysis (PHPStan/Larastan)**
   - Уровень 5
   - Любая ошибка останавливает пайплайн

3. **Linting (Laravel Pint)**
   - Пресет PSR-12 / Laravel
   - Режим `--test` (только проверка)
   - Любое нарушение → ошибка пайплайна

4. **Deploy Simulation**
   - Выполняется только если все предыдущие шаги успешны
   - Выбор `.env` по ветке:
     - `dev` → `.env.dev`
     - `qa` → `.env.uat`
     - `main` → `.env.prod`
   - Копирует выбранный `.env` в `.env` в раннере
   - Выводит сообщение `Deploying to [ENV] with .env.[env]`
   - **Для ветки `main`**: требуется ручной аппрув через GitHub Environments (один из maintainers должен подтвердить)

5. **Notification**
   - Отправка сообщения maintainers о результате пайплайна (комментарий в коммит/PR)

## Переменные окружения
Все обязательные переменные описаны в `.env.dev`, `.env.uat`, `.env.prod`, `.env.ci`.

## Как проверить локально
```bash
# Tests with coverage
phpunit --coverage-text --min-coverage=50

# PHPStan
vendor/bin/phpstan analyse

# Pint check
vendor/bin/pint --test --preset=psr12