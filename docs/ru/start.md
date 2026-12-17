# Получить первое событие

[Содержание](../../README.ru.md) · [English](../en/start.md)

Добавьте в `build.gradle.kts` проекта на Java 21. Для чтения GitHub Packages задайте в окружении `GITHUB_ACTOR` (логин GitHub) и `GITHUB_TOKEN` (токен с правом `read:packages` и доступом к пакету)

```kotlin
repositories {
    mavenCentral()
    maven {
        url = uri("https://maven.pkg.github.com/dwspurpleteam/plugin-sdk-java")
        credentials {
            username = System.getenv("GITHUB_ACTOR")
            password = System.getenv("GITHUB_TOKEN")
        }
    }
}
dependencies { implementation("pluginsdk:plugin-sdk:1.1.0") }
```

## Примите запрос на запуск

Реализуйте на сервере проверку готовности и обработчик `POST /control`. После проверки готовности Plugin Manager присылает JSON. Пример для одной активации

```json
{
  "schemaVersion": "1.0",
  "activationId": "2e0d4e0e-5c8b-4f4e-a0b2-5c2c4e2d1f10",
  "pluginId": "join-log",
  "pluginVersion": "1.0.0",
  "registryId": "local",
  "callId": "RM_example",
  "activationSecret": "<provided by Plugin Manager>",
  "initialContext": null
}
```

Пример обработки запроса есть в [коде attendance](https://github.com/dwspurpleteam/plugins/blob/main/plugin-attendance/backend/src/main/java/ru/itmo/plugins/attendance/web/ControlController.java)

Ограничьте доступ к обработчику доверенным источником. Сверьте схему, ID и версию плагина. Храните секрет только на сервере. Исключите тело запроса из журналов. Если нужны участники, которые уже в звонке, добавьте `"initial-state": ["participants"]` в `backend` манифеста. Учитывайте, что `initialContext` может отсутствовать или содержать неполные данные

## Откройте подписку

Передайте поля запроса в конструктор. Клиент сам добавит `Bearer`. Адрес для внешнего подключения к StreamAPI использует TLS

```java
import java.util.UUID;
import pluginsdk.EventFilter;
import pluginsdk.PluginClient;
import pluginsdk.Subscription;

final class JoinLog implements AutoCloseable {
    private final PluginClient client;
    private final Subscription events;

    JoinLog(String callId, UUID activationId, String activationSecret) {
        client = PluginClient.builder("calls.vareonix.cc:443")
            .activation(activationId, activationSecret)
            .build();
        try {
            events = client.subscribeEvents(callId, EventFilter.of("participant.joined"),
                event -> System.out.println(event.type() + " " + event.participantId()));
        } catch (RuntimeException error) {
            client.close();
            throw error;
        }
    }

    public void close() {
        events.close();
        client.close();
    }
}
```

Сохраните один экземпляр на пару `callId` и `activationId`. При повторной доставке той же команды верните 2xx без второй подписки. Подтвердите запуск после подготовки плагина. Менеджер переводит активацию в `ACTIVE` после успешного ответа, поэтому не ждите этого статуса внутри обработчика

## Остановите подписку

При остановке на тот же адрес приходит `operation: "deactivate"` с полями `schemaVersion`, `activationId`, `callId`, `pluginId`, `requestedBy` и `activationSecret`. Сверьте идентификаторы и секрет, вызовите `close()`, удалите экземпляр и верните 2xx. Обработайте повторную остановку без ошибки

---

**Быстрый старт** · [Регистрация](register.md) · [Справочник](reference.md)
