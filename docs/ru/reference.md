# События, медиа и команды

[Содержание](../../README.ru.md) · [English](../en/reference.md)

Права задает раздел `backend` [манифеста](register.md). Фильтр SDK сужает набор данных. Для новых прав опубликуйте новую версию и подключите ее в звонке

## События

`subscribeEvents(callId, filter, listener)` принимает `EventFilter.all()` или `EventFilter.of("participant.joined", "participant.left")`. Для второго варианта добавьте оба имени в `events.available-event-types`. Для одного участника добавьте `.withParticipant(identity)`

У `CallEvent` есть `id()`, `type()`, `occurredAt()`, `callId()`, `roomName()`, `participantId()`, `trackId()` и `source()`. В Meet `callId` содержит SID комнаты LiveKit. Используйте значение из запроса на запуск

## Медиа

Для аудио добавьте `"media": {"input": ["AUDIO"]}` в `backend`. Передайте техническое имя комнаты LiveKit из `event.roomName()`, если оно доступно. Название на экране может отличаться

```java
var audio = client.subscribeMedia(callId, roomName, pluginsdk.MediaFilter.audio(),
    packet -> System.out.println(packet.track().mimeType() + " " + packet.sequenceNumber()));
```

`MediaFilter.video()` выбирает видео, `all()` выбирает все виды. Фильтры `withTrack` и `withParticipant` ограничивают поток. `rtp()` возвращает пакет, `payload()` возвращает полезную нагрузку. Для декодирования используйте параметры кодека из `track()`

## Команды

Добавьте нужные имена в массив `backend.actions`. Передайте UUID текущей активации и LiveKit identity получателя. Примеры независимы

```java
client.sendEvent(callId, activationId, "subtitle.updated", java.util.List.of(identity), "Hello");
client.muteMicrophone(callId, activationId, identity);
client.removeParticipant(callId, activationId, identity);
client.updateParticipantPermissions(callId, activationId, identity,
    java.util.Map.of("canPublish", false));
```

По порядку нужны `subtitle.updated`, `microphone.mute`, `participant.remove` и `participant.permissions.update`. Для пользовательского события передайте непустой список получателей и строку данных. Успех подтверждает отправку в LiveKit. Обработку на клиенте проверяйте отдельно

Можно изменить `canPublish`, `canSubscribe`, `canPublishData` и `canUpdateMetadata`. Остальные права сохраняются. Участник с действующим токеном может вернуться после удаления

## Диагностика

При ошибке команды смотрите `ActionException.code()`. Если доступ отклонен, сверьте права опубликованной версии, `callId`, UUID и секрет одной активации. Если соединение не открывается, проверьте поддержку gRPC и HTTP/2 на прокси. Для внутреннего адреса без TLS используйте `.plaintext()` только в доверенной сети

При `UNAVAILABLE` клиент вызывает `onDisconnected` и повторяет подключение. Следите за `onConnected`, `onFailed` и `subscription.completion()`. Завершение возвращает `CLOSED` или `REMOTE_COMPLETED`, при ошибке результат завершается с исключением. Вызов `client.close()` закрывает все подписки клиента

---

[Быстрый старт](start.md) · [Регистрация](register.md) · **Справочник**
