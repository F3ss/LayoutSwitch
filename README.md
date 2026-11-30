# RU ↔ EN

Утилита для Windows 11, которая исправляет раскладку выделенного текста по **Ctrl+Alt+F8**. Например, `йцуasd%^&123` превращается в `qweфыв%:?123`.

## Запуск

Откройте `LayoutSwitch.exe`, выделите текст в редактируемом поле и нажмите **Ctrl+Alt+F8**. Для выхода откройте меню значка `RU ↔ EN` в области уведомлений. Сборка x64 использует .NET Desktop Runtime 10.

Поддерживаются стандартные US и Russian. Для знака, который набирается по-разному в обеих раскладках, направление задаёт ближайшая буква. При равном расстоянии выбирается буква слева. Если букв нет, используется язык ввода активного окна.

Утилита работает локально, без буфера обмена. Для замены редактор должен предоставлять выделенный диапазон через Windows UI Automation. Переносы строк предусмотрены для Блокнота и обычных многострочных полей Edge. Поля с паролем и поля только для чтения пропускаются.

## Сборка и тесты

Из корня проекта выполните команды с .NET 10 SDK. Если SDK распакован в `.dotnet` в корне проекта, используйте `.\.dotnet\dotnet.exe` вместо `dotnet`.

```powershell
dotnet run --project tests/LayoutSwitch.Tests -c Release

dotnet publish src/LayoutSwitch -c Release -r win-x64 --self-contained false `
  -p:PublishSingleFile=true -p:DebugType=embedded `
  -p:EnableSingleFileAnalyzer=false -p:EnableRuntimePackDownload=false `
  -o artifacts/LayoutSwitch
```

Готовый файл появится в `artifacts/LayoutSwitch/LayoutSwitch.exe`.
