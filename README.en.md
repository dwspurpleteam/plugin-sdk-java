# Java Plugin SDK

[Русский](README.ru.md)

Start with the activation handler. Publish the plugin and invite a participant to the call to see your first event

1. [Install the SDK and receive an event](docs/en/start.md)
2. [Register the plugin and launch it in Meet](docs/en/register.md)
3. [Configure filters, media and commands. Diagnose errors](docs/en/reference.md)

## Examples and source

* [Frontend SDK](https://github.com/dwspurpleteam/frontend-sdk/tree/dev)
* [PluginClient](src/main/java/pluginsdk/PluginClient.java)
* [Java](examples/consumer/src/main/java/SdkExample.java) · [StreamListener](src/main/java/pluginsdk/StreamListener.java)
* [Attendance](https://github.com/dwspurpleteam/plugins/tree/main/plugin-attendance/backend)

## Build the SDK from source

```sh
./gradlew build
./gradlew publishSdkPublicationToTestRepository
./gradlew -p examples/consumer build
```

Format with `./gradlew spotlessApply` and generate classes with `./gradlew generateProto`. Update locks with `./gradlew dependencies --write-locks` and scan with `osv-scanner scan source --lockfile=gradle.lockfile`
