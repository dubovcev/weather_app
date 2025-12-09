Рассмотрим реализацию на **Python** с Flask — это просто, понятно и подходит для демонстрации концепции.

## 1. Создание веб‑приложения

### Структура проекта

```
weather-app/
├── app.py
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

### Шаг 1. Код приложения (`app.py`)

python

```python
from flask import Flask, jsonify
import requests
import os
from datetime import datetime

app = Flask(__name__)

# Настройки (можно вынести в переменные окружения)
WEATHER_API_KEY = os.getenv('WEATHER_API_KEY', 'ваш_api_ключ')
CITY = os.getenv('CITY', 'Moscow')
WEATHER_URL = f"http://api.openweathermap.org/data/2.5/weather?q={CITY}&appid={WEATHER_API_KEY}&units=metric"

@app.route('/')
def index():
    return """
    <h1>Weather App</h1>
    <p><a href="/api/weather">Get current temperature</a></p>
    """

@app.route('/api/weather')
def get_weather():
    try:
        response = requests.get(WEATHER_URL, timeout=10)
        response.raise_for_status()
        data = response.json()
        
        weather_info = {
            'city': data['name'],
            'temperature': data['main']['temp'],
            'description': data['weather'][0]['description'],
            'timestamp': datetime.now().isoformat()
        }
        return jsonify(weather_info)
    except requests.exceptions.RequestException as e:
        return jsonify({'error': str(e), 'timestamp': datetime.now().isoformat()}), 500

@app.route('/health')
def health():
    return jsonify({'status': 'healthy', 'timestamp': datetime.now().isoformat()})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### Шаг 2. Зависимости (`requirements.txt`)

```
Flask==2.3.3
requests==2.31.0
```

## 2. Упаковка в Docker

### `Dockerfile`

dockerfile

```dockerfile
# Используем официальный образ Python
FROM python:3.11-slim

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем файлы проекта
COPY . .

# Устанавливаем зависимости
RUN pip install --no-cache-dir -r requirements.txt

# Открываем порт
EXPOSE 5000

# Запускаем приложение
CMD ["python", "app.py"]
```

## 3. Запуск через Docker Compose

### `docker-compose.yml`

yaml

```yaml
version: '3.8'

services:
  weather-app:
    build: .
    ports:
      - "5000:5000"
    environment:
      - WEATHER_API_KEY=ваш_api_ключ  # замените!
      - CITY=Moscow
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Опционально: мониторинг через Prometheus + Grafana
  prometheus:
    image: prom/prometheus:v2.49.1
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    depends_on:
      - weather-app

  grafana:
    image: grafana/grafana:9.4.3
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
```

### `prometheus.yml` (для мониторинга)

yaml

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'weather-app'
    static_configs:
      - targets: ['weather-app:5000']
```

## 4. Настройка мониторинга

### Базовый мониторинг (HTTP‑check)

1. **Health endpoint** (`/health`) возвращает `200 OK` при работоспособности.
    
2. Docker `healthcheck` автоматически отслеживает статус контейнера.
    
3. Проверить статус:
    
    bash
    
    ```bash
    docker compose ps
    # или
    curl http://localhost:5000/health
    ```
    

### Расширенный мониторинг (Prometheus + Grafana)

1. Prometheus собирает метрики с `/metrics` (можно добавить через `prometheus-flask-exporter`).
    
2. Grafana визуализирует:
    
    - время отклика;
        
    - количество запросов;
        
    - ошибки;
        
    - использование ресурсов.
        

#### Как добавить метрики в приложение

1. Установите `prometheus-flask-exporter`:
    
    txt
    
    ```txt
    # В requirements.txt
    prometheus-flask-exporter==0.22.0
    ```
    
2. Добавьте в `app.py`:
    
    python
    
    ```python
    from prometheus_flask_exporter import PrometheusMetrics
    
    metrics = PrometheusMetrics(app)
    ```
    

## 5. Запуск приложения

1. Получите API‑ключ от .
    
2. Замените `ваш_api_ключ` в `docker-compose.yml`.
    
3. Соберите и запустите:
    
    bash
    
    ```bash
    docker compose up --build
    ```
    
4. Проверьте:
    
    - Приложение: `http://localhost:5000`
        
    - Здоровье: `http://localhost:5000/health`
        
    - Погода: `http://localhost:5000/api/weather`
        
    - Prometheus: `http://localhost:9090`
        
    - Grafana: `http://localhost:3000`
        

## 6. Опциональные улучшения

- **Логирование**: добавьте `logging` в Python и сбор логов через ELK/Loki.
    
- **Алерты**: настройте в Prometheus правила для оповещений (например, при 5xx ошибках).
    
- **Масштабирование**: добавьте реплики через `docker compose scale`.
    
- **Безопасность**: используйте HTTPS (например, через Nginx + Let’s Encrypt).
    

## Итог

Вы получили:

- Готовое Flask‑приложение для отображения погоды.
    
- Docker‑контейнер с healthcheck.
    
- Инфраструктуру мониторинга (Prometheus + Grafana).
    
- Масштабируемую архитектуру для дальнейших доработок.