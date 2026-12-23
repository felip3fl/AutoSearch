# AGENTS.md — AutoSearch / FLexSearch

Guia de referência para agentes de IA e desenvolvedores que atuam neste repositório.

## 1. Visão Geral

**AutoSearch** (aplicação desktop distribuída como **FLexSearch**) é uma solução .NET 10 para Windows escrita em C# para automatizar pesquisas periódicas na web (voltada principalmente a pesquisas no navegador desktop / Microsoft Rewards).

A automação funciona sorteando termos de listas locais e simulando interação real de desktop:
1. Copia o termo para a área de transferência (`TextCopy`).
2. Move e clica com o mouse em coordenadas configuradas na barra de pesquisa (`user32.dll`).
3. Envia atalhos de teclado (`Ctrl+A`, `Ctrl+V`, `Enter`) via `SendKeys`.
4. Ao finalizar (ou em caso de erro), pode enviar notificação por e-mail (SMTP) e agendar o desligamento do Windows (`shutdown -s`).

---

## 2. Estrutura da Solução (`AutoSearch.sln`)

A solução organiza 4 projetos em 3 pastas virtuais:

```text
AutoSearch.sln
├── 1 UI
│   ├── WindowsApp/   # [Principal] App desktop WinUI 3 (Assembly: FLexSearch)
│   └── Terminal/     # [Legado] App console interativo (Assembly: AutoSearch)
├── 2 Core
│   └── Search/       # Biblioteca de automação (mouse, teclado, clipboard, e-mail, cmd)
└── 3 Infra
    └── LocalFile/    # Leitura de arquivos e metadados das listas locais
```

### Detalhamento dos Projetos

- **`WindowsApp/` (`net10.0-windows10.0.19041.0`, WinUI 3, `LangVersion=preview`)** — **aplicação ativa**:
  - `App.xaml` / `App.xaml.cs`: inicialização WinUI 3, recursos globais e dicionários de tema Light/Dark.
  - `MainWindow.xaml` / `MainWindow.xaml.cs`: janela principal (`700x475` escalada por DPI via `GetDpiForWindow`), `DesktopAcrylicBackdrop`, `ExtendsContentIntoTitleBar = true`, sempre no topo (`IsAlwaysOnTop = true`) e botão para alternar tema Light/Dark.
  - `MainViewModel.cs`: ViewModel MVVM (`CommunityToolkit.Mvvm` com `[ObservableProperty]` em propriedades `partial`). Gerencia configuração de quantidade/intervalo, seleção automática de lista por dia da semana, execução assíncrona, atualização de logs na UI via `SynchronizationContext`, envio de e-mail e desligamento.
  - `Model/FrontText.cs`: textos exibidos na UI (`pt-BR`).
  - `Command/DelegateCommand.cs`: implementação de `ICommand` usada no botão principal (`AddCommand`).
  - `Resources/Styles.xaml`: estilos e brushes de tema (`FontColorBrushTitle`).
  - `Controls/HeaderControl.xaml(.cs)`: controle de exemplo não referenciado na `MainWindow`.
  - `Lists/v1/*.txt`: 7 listas em texto puro (1 termo por linha): `City.txt`, `Company.txt`, `Country.txt`, `Game.txt`, `Music.txt`, `Pokemon.txt`, `Word.txt`.
  - `appsettings.json`: estrutura de `EmailSettings` (credenciais devem ficar em User Secrets).

- **`Terminal/` (`net10.0-windows7.0`, Console + WinForms)** — **cliente CLI legado**:
  - `Program.cs`: fluxo interativo no terminal que lê listas `.json` em `Terminal/Lists/v1/*.json`, sorteia termos e abre `https://rewards.bing.com/redeem/pointsbreakdown` ao final.
  - `Tools/Terminal.cs`: manipulação de foco da janela via `user32.dll`, título e banner ASCII.
  - `Tools/Watch.cs`: cronômetro (`Stopwatch`) para tempo total.
  - `Tools/SettingsConfig.cs`: leitura de `appsettings.json` (incompleta/em desuso).

- **`Search/` (`net10.0-windows`, Class Library + WinForms)**:
  - `AutomateSearch.cs`: lógica de sorteio sem repetição (`DrawName`, filtrando caracteres não alfabéticos via regex), loop de pesquisas (`SearchAsync`), execução na tela (`SearchAndUpdatePage`) e verificação de erro (`CheckThereIsSearchError`), com eventos `runningSearch`, `processCompleted` e `errorTask`.
  - `Tools/Mouse.cs` (`MouseTools`): P/Invoke `SetCursorPos` e `mouse_event` (`user32.dll`).
  - `Tools/KeyTools.cs`: envio de teclas via `System.Windows.Forms.SendKeys.SendWait`.
  - `Tools/ClipboardHelper.cs`: wrapper sobre `TextCopy.ClipboardService`.
  - `Tools/EmailService.cs`: envio de e-mail assíncrono via `System.Net.Mail.SmtpClient`.
  - `Tools/CmdExecutor.cs`: execução de `cmd.exe /c shutdown -s -t <segundos>` e `shutdown -a`.
  - `Models/`: `EmailSettings`, `ListOfSearch`, `MousePosition`, `ThreadSleep`.

- **`LocalFile/` (`net10.0`, Class Library)**:
  - `LocalFile.cs` (`JsonLocalFile.GetListFileName`): lê os arquivos de um diretório e retorna `List<Record>` com `Id`, `Name`, `NameWithExtension`, `Path`, `Extension` e `Size` (total de linhas).
  - `Models/Record.cs`: modelo dos metadados de cada lista.

---

## 3. Build, Execução e Publicação

### Pré-requisitos
- Windows 10/11 (Windows SDK `10.0.19041.0`+)
- .NET 10 SDK
- Windows App SDK 1.8 (restaurado via NuGet)

### Comandos Principais

```powershell
# Build do app principal WinUI 3 (requer Platform explícita: x64, x86 ou ARM64)
dotnet build WindowsApp\WindowsApp.csproj -p:Platform=x64

# Build das bibliotecas compartilhadas
dotnet build LocalFile\LocalFile.csproj
dotnet build Search\Search.csproj

# Publicação WinUI 3 (Release x64, unpackaged e self-contained)
dotnet publish WindowsApp\WindowsApp.csproj -p:PublishProfile="Release win64"
```

### Configuração de Segredos (SMTP)
O `WindowsApp` carrega `appsettings.json` e `UserSecrets` (`UserSecretsId`: `36a12e19-fa96-44d3-a99c-80f1dc49b5e3`):

```powershell
dotnet user-secrets --project WindowsApp\WindowsApp.csproj set "EmailSettings:Username" "<email>"
dotnet user-secrets --project WindowsApp\WindowsApp.csproj set "EmailSettings:Password" "<senha-ou-app-password>"
```

> **Nunca** grave senhas ou credenciais reais em `appsettings.json` ou no código-fonte.

---

## 4. Pontos de Atenção e Limitações Conhecidas (Gotchas)

Antes de modificar o código, esteja ciente das peculiaridades atuais da base:

1. **Incompatibilidade de compilação no projeto `Terminal` (legado)**:
   - `Search\AutomateSearch.DrawName` foi atualizado para receber `List<string>` (usado pelo `WindowsApp`), mas `Terminal\Program.cs` ainda passa `ListOfSearch` (`listOfSearch` em vez de `listOfSearch.Name`).
   - Por isso, `dotnet build AutoSearch.sln` pode falhar no projeto `Terminal` mesmo quando `WindowsApp`, `Search` e `LocalFile` compilam corretamente.
   - `Terminal.csproj` também declara `<None Update="Lists\V1\List.json">` que não existe no disco.

2. **Dependência do número de listas em `WindowsApp`**:
   - `MainViewModel.LoadingSelectedList()` usa `searchListOption[(int)DateTime.Now.DayOfWeek]` (índices `0` a `6`).
   - A pasta `WindowsApp\Lists\v1\` precisa conter **pelo menos 7 arquivos** (e todos marcados com `CopyToOutputDirectory=Always` no `.csproj`), caso contrário o app lança `ArgumentOutOfRangeException` na inicialização.

3. **Coordenadas fixas de mouse**:
   - `AutomateSearch.SearchAndUpdatePage` e `CheckThereIsSearchError` usam coordenadas absolutas fixas (`x = 290, y = 130`; no `Terminal`, `x = 225, y = 130`). Alterar resolução, DPI ou posição do navegador afeta diretamente o clique.

4. **Estado `static` e recursão em `AutomateSearch`**:
   - `excludedNumbers` e `IsRunning` são `static` em `AutomateSearch`. `excludedNumbers` não é limpo entre execuções, e `DrawName` é recursivo — se todos os índices válidos já tiverem sido sorteados, pode ocorrer `StackOverflowException`.
   - `SearchAsync` é `async void` com `Thread.Sleep` bloqueante (executado via `Task.Run`). `CheckThereIsSearchError` está atualmente comentado.
   - `MouseTools.MoveMouse(int, int, int threadSleep)` ignora o parâmetro `threadSleep`.

5. **Comportamentos específicos de `WindowsApp` e `Search`**:
   - `MainViewModel.TurnOffComputer` inicia como `true` e agenda `shutdown -s -t 60` (sucesso) ou `120` (erro) ao término.
   - `MainViewModel.CompleteProcess` e `ErrorProcess` possuem destinatário de e-mail hardcoded (`felip3.fl@gmail.com`).
   - `MainViewModel.UpdateTotalTime(int timeInSeconds)` usa `TimeSpan.FromMinutes(timeInSeconds)` (comportamento existente — verificar antes de ajustar).
   - `tgsUpdatePage` em `MainWindow.xaml` não está ligado a nenhuma propriedade do `MainViewModel`.
   - `MainViewModel.StartSearch(object?)` possui um bloco `catch (Exception error) {}` vazio que silencia exceções.
   - `EmailService.SendEmailAsync` passa `isHtml: false` fixo ao criar `EmailMessage` (ignorando o parâmetro `isHtml`) e não descarta explicitamente `SmtpClient`/`MailMessage`.

6. **Ausência de suíte de testes automatizados**:
   - Não há projeto de testes na solução atualmente.

---

## 5. Diretrizes para Agentes

- **Priorize `WindowsApp` + `Search` + `LocalFile`**: `WindowsApp` (`FLexSearch`) é o produto principal; só altere `Terminal` quando solicitado ou para manter compatibilidade explícita.
- **Mantenha a separação de camadas**:
  - UI/MVVM em `WindowsApp` (usando `CommunityToolkit.Mvvm`, `{x:Bind}` e atualizações de UI na thread principal).
  - Automação e serviços externos em `Search`.
  - Acesso a arquivos locais em `LocalFile`.
- **Idioma**:
  - Textos visíveis ao usuário no `WindowsApp` devem permanecer em **Português (`pt-BR`)**, centralizados em `WindowsApp/Model/FrontText.cs` quando aplicável.
  - Identificadores de código devem seguir o estilo C#/.NET existente (preferindo clareza e correção gradual sem quebras desnecessárias de API).
- **Segurança em execução e testes**:
  - **Não execute** o fluxo real de automação (`SearchAsync`, `MouseTools`, `KeyTools`, `CmdExecutor.ShutDownComputer` ou envio SMTP real) durante verificações automatizadas, pois isso controla o cursor/teclado do usuário, envia e-mails reais e pode desligar a máquina.
  - Ao adicionar novas regras de negócio (ex.: sorteio, cálculos de tempo, parsing de listas, validação de configuração), prefira isolá-las em métodos puros/testáveis desacoplados de P/Invoke e I/O.
- **Versionamento**:
  - `WindowsApp.csproj` define `<IncrementVersionOnBuild>1.yy.Mdd.Hmm</IncrementVersionOnBuild>` e `<Version>` (lido na UI por `MainViewModel.GetAssemblyVersion()`). Não altere manualmente a versão a menos que solicitado.
- **Validação após alterações**:
  - Sempre valide alterações compilando ao menos o(s) projeto(s) afetado(s), em especial `dotnet build WindowsApp\WindowsApp.csproj -p:Platform=x64`.
