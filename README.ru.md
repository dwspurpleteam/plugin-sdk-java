# Java Plugin SDK

[English](README.en.md)

Начните с обработчика запуска. Затем опубликуйте плагин и пригласите участника в звонок, чтобы увидеть первое событие

1. [Установить SDK и получить событие](docs/ru/start.md)
2. [Зарегистрировать плагин и подключить его в Meet](docs/ru/register.md)
3. [Настроить фильтры, медиа и команды. Разобрать ошибки](docs/ru/reference.md)

## Примеры и исходный код

* [Frontend SDK](https://github.com/dwspurpleteam/frontend-sdk/tree/dev)
* [PluginClient](src/main/java/pluginsdk/PluginClient.java)
* [Java](examples/consumer/src/main/java/SdkExample.java) · [StreamListener](src/main/java/pluginsdk/StreamListener.java)
* [Attendance](https://github.com/dwspurpleteam/plugins/tree/main/plugin-attendance/backend)

## Собрать SDK из исходников

```sh
./gradlew build
./gradlew publishSdkPublicationToTestRepository
./gradlew -p examples/consumer build
```

Для форматирования используйте `./gradlew spotlessApply`, для генерации классов `./gradlew generateProto`. Обновите зависимости через `./gradlew dependencies --write-locks` и проверьте их командой `osv-scanner scan source --lockfile=gradle.lockfile`
