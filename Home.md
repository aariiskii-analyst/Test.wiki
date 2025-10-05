{
  "openapi": "3.0.3",
  "info": {
    "title": "Message Processing API",
    "version": "1.0.0",
    "description": "API сервиса для получения сообщений о событиях из сторонних систем и запуска соответствующих процессов. Все запросы содержат обязательные технические заголовки и тело в формате JSON."
  },
  "servers": [
    {
      "url": "https://api-test.example.com",
      "description": "TEST — тестовое окружение"
    },
    {
      "url": "https://api-psi.example.com",
      "description": "PSI — предпрод окружение"
    },
    {
      "url": "https://api.example.com",
      "description": "PROD — продуктивное окружение"
    }
  ],
  "paths": {
    "/event": {
      "post": {
        "summary": "Получение и обработка события",
        "description": "Принимает сообщение о событии от внешней системы и инициирует процесс обработки данных. Требует обязательных технических заголовков и авторизации через API-Key.",
        "security": [
          {
            "ApiKeyAuth": []
          }
        ],
        "parameters": [
          {
            "name": "messageID",
            "in": "header",
            "required": true,
            "description": "Уникальный идентификатор сообщения (GUID без скобок и разделителей). Пример: 5061796D656E74735075545075726368",
            "schema": {
              "type": "string",
              "maxLength": 32
            }
          },
          {
            "name": "messageDT",
            "in": "header",
            "required": true,
            "description": "Дата и время формирования сообщения в UTC. Формат ISO 8601 с указанием смещения часового пояса. Пример: 2025-10-05T13:40:00Z",
            "schema": {
              "type": "string",
              "format": "date-time"
            }
          },
          {
            "name": "correlationID",
            "in": "header",
            "required": false,
            "description": "Уникальный идентификатор цепочки сообщений (GUID без скобок и разделителей). Если сообщение первое — совпадает с messageID.",
            "schema": {
              "type": "string",
              "maxLength": 32
            }
          },
          {
            "name": "sourceCode",
            "in": "header",
            "required": false,
            "description": "Код системы-отправителя (например, MIBOS). Используется для идентификации источника сообщения.",
            "schema": {
              "type": "string",
              "maxLength": 50
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "event": {
                    "type": "string",
                    "maxLength": 50,
                    "description": "Тип события (например, full_approved)"
                  },
                  "filename": {
                    "type": "string",
                    "maxLength": 50,
                    "description": "Название файла"
                  },
                  "bucketname": {
                    "type": "string",
                    "maxLength": 50,
                    "description": "Бакет загрузки файлов в S3 (необязательный параметр)"
                  }
                },
                "required": ["event", "filename"]
              },
              "example": {
                "event": "full_approved",
                "filename": "invoice_2025_10_05.csv",
                "bucketname": "incoming-files"
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Событие успешно обработано",
          },
          "400": {
            "description": "Некорректный запрос — отсутствуют обязательные поля или заголовки."
          },
          "401": {
            "description": "Отсутствует или недействительный API-Key."
          },
          "500": {
            "description": "Внутренняя ошибка сервера при обработке события."
          }
        }
      }
    }
  },
  "components": {
    "securitySchemes": {
      "ApiKeyAuth": {
        "type": "apiKey",
        "in": "header",
        "name": "API-Key",
        "description": "API ключ, идентифицирующий систему-отправителя. Пример: MIBOS"
      }
    }
  },
  "security": [
    {
      "ApiKeyAuth": []
    }
  ]
}

