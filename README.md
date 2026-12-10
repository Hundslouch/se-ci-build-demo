# se-ci-build-demo

Небольшой кроссплатформенный CLI на Go для демонстрации непрерывной интеграции (CI) в GitHub Actions.

Студент: Кузнецова Ксения, группа БСТ2451  
Дисциплина: «Программная инженерия»

## Что это за проект

Программа печатает приветствие. Имя можно передать аргументом командной строки:

```bash
go run .               # Hello, SE CI Demo!
go run . Kseniya       # Hello, Kseniya!
```

Путь модуля в `go.mod` задан как заглушка:

```text
github.com/Hundslouch/se-ci-build-demo
```

Перед публикацией замените `Hundslouch` на свой логин GitHub (например, `Hundslouch`). Для локальной сборки и тестов менять путь не обязательно.

## Локальная сборка на Linux / macOS

Нужен Go 1.22 или новее (`go version`).

```bash
cd se-ci-build-demo
go test ./...
go build -o se-ci-build-demo .
./se-ci-build-demo
./se-ci-build-demo Kseniya
```

## Локальная сборка на Windows

В PowerShell или «Командной строке»:

```powershell
cd se-ci-build-demo
go test ./...
go build -o se-ci-build-demo.exe .
.\se-ci-build-demo.exe
.\se-ci-build-demo.exe Kseniya
```

## Что делают пайплайны CI

В каталоге `.github/workflows/` два отдельных workflow:

| Файл | Раннер | Артефакт |
|------|--------|----------|
| `build-linux.yml` | `ubuntu-latest` | `se-ci-build-demo-linux` → файл `se-ci-build-demo` |
| `build-windows.yml` | `windows-latest` | `se-ci-build-demo-windows` → файл `se-ci-build-demo.exe` |

Триггеры у обоих: `push`, `pull_request`, `workflow_dispatch`.

Шаги каждого пайплайна:

1. `actions/checkout@v4` — клонирование репозитория;
2. `actions/setup-go@v5` — установка Go 1.22.x;
3. `go test ./...` — unit-тесты;
4. `go build` — сборка бинарника под целевую ОС;
5. дымовой запуск собранного файла;
6. `actions/upload-artifact@v4` — выгрузка артефакта.

## Где скачать артефакты

После успешного прогона: вкладка **Actions** → нужный run (Build Linux / Build Windows) → блок **Artifacts** → скачать `se-ci-build-demo-linux` или `se-ci-build-demo-windows`.
