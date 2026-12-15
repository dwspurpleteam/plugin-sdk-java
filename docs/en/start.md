# Receive your first event

[Contents](../../README.en.md) · [Русский](../ru/start.md)

Add this to your Java 21 project's `build.gradle.kts`. Set `GITHUB_ACTOR` to your GitHub login and `GITHUB_TOKEN` to a token with `read:packages` and access to the package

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

## Handle activation

Implement a health endpoint and a `POST /control` handler on your server. Once the health check passes, Plugin Manager sends JSON like this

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

See how [attendance handles the request](https://github.com/dwspurpleteam/plugins/blob/main/plugin-attendance/backend/src/main/java/ru/itmo/plugins/attendance/web/ControlController.java)

Restrict the handler to a trusted sender. Check the schema, plugin ID and version. Keep the secret on the server and exclude request bodies from logs. To request participants already in the call, add `"initial-state": ["participants"]` to the manifest's `backend`. Handle a missing or partial `initialContext`

## Start a subscription

Pass the request fields to the constructor. The client adds `Bearer` and uses TLS for the public StreamAPI endpoint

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

Keep one instance per `callId` and `activationId` pair. Acknowledge identical retries with 2xx without opening another stream. Respond when the plugin is ready. The manager sets `ACTIVE` after your successful response, so waiting for that state inside the handler blocks activation

## Stop the subscription

The same endpoint receives `operation: "deactivate"` with `schemaVersion`, `activationId`, `callId`, `pluginId`, `requestedBy` and `activationSecret`. Verify the IDs and secret, call `close()`, remove the instance and return 2xx. Accept duplicate stops safely

---

**Quick start** · [Registration](register.md) · [Reference](reference.md)
