# Zookeeper com Java

Aplicativo de console desenvolvido em Java como parte do projeto [Zookeeper](https://hyperskill.org/projects/229). O programa permite observar diferentes animais do zoológico exibindo ilustrações em ASCII.

## Como funciona

Digite um número para escolher o habitat. O programa mostra a ilustração correspondente e continua aceitando entradas até receber `exit`.

| Entrada | Animal |
| --- | --- |
| `0` | Camelo |
| `1` | Leão |
| `2` | Cervo |
| `3` | Ganso |
| `4` | Morcego |
| `5` | Coelho |

## Requisitos

- JDK 15 ou superior.
- Não é necessário instalar o Gradle separadamente; o projeto inclui o Gradle Wrapper.

## Executar

No Windows, a partir da raiz do projeto:

```powershell
.\gradlew.bat :Zookeeper_with_Java-task:run
```

No macOS ou Linux:

```sh
./gradlew :Zookeeper_with_Java-task:run
```

Depois de iniciar, informe um número de `0` a `5` para ver um animal ou `exit` para encerrar.

## Testes

Para executar os testes automatizados:

```powershell
.\gradlew.bat :Zookeeper_with_Java-task:test
```

No macOS ou Linux, use `./gradlew :Zookeeper_with_Java-task:test`.

## Estrutura

- `Zookeeper with Java/task/src/Main.java`: código principal do aplicativo.
- `Zookeeper with Java/task/test/ZookeeperTest.java`: testes do projeto.
- `build.gradle` e `settings.gradle`: configuração do build Gradle.
- `gradle/wrapper/`: arquivos do Gradle Wrapper.