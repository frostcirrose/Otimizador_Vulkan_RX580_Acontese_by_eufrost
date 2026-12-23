# Otimizador_Vulkan_RX580_Acontese_by_eufrost
# Otimizador Vulkan RX 580 para Acontese AMD Legacy

[Português](#português) | [English](#english) | [Русский](#русский)

## Português

### O que é este repositório
Um script para Windows (`.bat`) que ajusta e diagnostica o **Acontese AMD Legacy**, um port que roda um título de Xbox Series no Windows, adaptado à Radeon RX 580 (Polaris). Este repositório **não é o port** e não inclui o jogo nem o launcher.

> ⚠️ **Testado apenas em uma RX 580 (2048SP) com o Acontese.** Não há testes em outras placas, jogos ou ports.

### Como funciona
- Aplica perfis de desempenho no `rx580_env.txt` e ajusta o `settings.ini` por etapas (resolução, upscaler, Frame Generation, qualidade, nitidez, exposição e preset), com backup.
- Abre o launcher, coleta logs da sessão, gera o relatório (`resumo_vulkan.txt`) e restaura o `rx580_env.txt` anterior ao fechar o jogo.
- **Novo layout do menu:** `[1]` Auditar / Restaurar, `[2]` Perfis, `[3]` perfil fixo Equilibrado, `[4]` luz de interiores, `[5]` idioma e `[6]` Configurações / Testes.
- A correção de luz/água (wave64) agora é nativa na nova versão do `.exe`; o script não instala mais shaders. Ainda é possível verificar o status (`agua-status`) e restaurar backups antigos (`[1]` → `[2]` ou `agua-restaurar`).
- Oferece 3 níveis de luz no menu `[4]`. O nível 3 melhora o visual, mas **perde FPS**.
- Auditoria somente leitura (`auditar` / `dryrun`) e restauração de configurações, backups e shaders antigos em `[1]` → `[2]` (ou `restaurar`).
- Interface completa em português, inglês e russo (menu `[5]`); espanhol, francês, italiano e turco traduzem o menu principal e usam o inglês nas demais telas.

### Como usar
1. Feche o jogo.
2. Extraia os arquivos na pasta `AconteseAMDLegacy`.
3. Abra `otimizar_vulkan_rx580.bat`. Na primeira vez, escolha o idioma.
4. Na primeira vez, use `[6]` para aplicar as configurações recomendadas no `settings.ini` (`[R]` para restaurar os padrões e `[A]` para aplicar).
5. Use `[3]` para fixar o perfil Equilibrado e abrir pelo `.exe`, ou `[2]` → `[2]` (Equilibrado) para jogar com restauração automática ao fechar o jogo.

**Linha de comando:** `otimizar_vulkan_rx580.bat auditar nopause` (ou `dryrun`), `fixo`, `restaurar`, `settings`, `salvo`, `agua-status`, `agua-restaurar` e os perfis `equilibrado`, `2cascatas`, `turbo60`, `perfilgpu`, `diag`, `diag-isa`. Adicione `nopause` para não pausar no final.

**Bug do sol:** se o sol sumir, use `[6]` → `[4]` com qualidade `[3]` (Balanceado), nitidez `[1]` (auto), exposição `[1]` (0.0) e preset `[1]` (Seguro v5.3); em `[6]` → `[2]` escolha upscaler `[4]` (DittoSR) e aplique com `[A]`. Se os interiores ficarem claros demais, use `[4]` → `[2]`.

**Desempenho:** cerca de 14 FPS no PC de teste. Os resultados podem variar; os perfis `[5]` e `[6]` são apenas para diagnóstico e derrubam muito os FPS.

## English

### What is this repository
A Windows script (`.bat`) that tunes and diagnoses **Acontese AMD Legacy**, a port that runs an Xbox Series title on Windows, adapted to the Radeon RX 580 (Polaris). This repository **is not the port** and does not include the game or the launcher.

> ⚠️ **Tested only on one RX 580 (2048SP) with Acontese.** No tests on other cards, games or ports.

### How it works
- Applies performance profiles to `rx580_env.txt` and tunes `settings.ini` in stages (resolution, upscaler, Frame Generation, quality, sharpness, exposure and preset), with backups.
- Opens the launcher, collects session logs, generates the report (`resumo_vulkan.txt`) and restores the previous `rx580_env.txt` when the game closes.
- **New menu layout:** `[1]` Audit / Restore, `[2]` Profiles, `[3]` fixed Balanced profile, `[4]` interior lighting, `[5]` language and `[6]` Settings / Tests.
- The water/light fix (wave64) is now native in the new `.exe` version; the script no longer installs shaders. You can still check shader status (`agua-status`) and restore old backups (`[1]` → `[2]` or `agua-restaurar`).
- Offers 3 light levels in menu `[4]`. Level 3 looks better but **costs FPS**.
- Read-only audit (`auditar` / `dryrun`) and restore of settings, backups and old shaders in `[1]` → `[2]` (or `restaurar`).
- Interface fully localized in Portuguese, English and Russian (menu `[5]`); Spanish, French, Italian and Turkish translate the main menu and fall back to English on the other screens.

### How to use
1. Close the game.
2. Extract the files into the `AconteseAMDLegacy` folder.
3. Open `otimizar_vulkan_rx580.bat`. On first run, choose your language.
4. The first time, use `[6]` to apply the recommended settings to `settings.ini` (`[R]` resets defaults and `[A]` applies).
5. Use `[3]` to pin the Balanced profile and launch from the `.exe`, or `[2]` → `[2]` (Balanced) to play with automatic restore when the game closes.

**Command line:** `otimizar_vulkan_rx580.bat auditar nopause` (or `dryrun`), `fixo`, `restaurar`, `settings`, `salvo`, `agua-status`, `agua-restaurar`, plus profiles `equilibrado`, `2cascatas`, `turbo60`, `perfilgpu`, `diag`, `diag-isa`. Add `nopause` to skip the final pause.

**Sun bug:** if the sun disappears, use `[6]` → `[4]` with quality `[3]` (Balanced), sharpness `[1]` (auto), exposure `[1]` (0.0) and preset `[1]` (Safe v5.3); in `[6]` → `[2]` choose upscaler `[4]` (DittoSR) and apply with `[A]`. If interiors are too bright, use `[4]` → `[2]`.

**Performance:** about 14 FPS on the test PC. Results may vary; profiles `[5]` and `[6]` are for diagnostics only and drop FPS heavily.

## Русский

### Что это за репозиторий
Скрипт для Windows (`.bat`), который настраивает и диагностирует **Acontese AMD Legacy** — порт тайтла Xbox Series для Windows, адаптированный под Radeon RX 580 (Polaris). Этот репозиторий **не является портом** и не содержит игру или лаунчер.

> ⚠️ **Проверено только на одной RX 580 (2048SP) с Acontese.** На других видеокартах, играх и портах тесты не проводились.

### Как это работает
- Применяет профили производительности к `rx580_env.txt` и поэтапно настраивает `settings.ini` (разрешение, апскейлер, генерация кадров, качество, резкость, экспозиция и пресет) с резервными копиями.
- Открывает лаунчер, собирает логи сессии, формирует отчёт (`resumo_vulkan.txt`) и восстанавливает прежний `rx580_env.txt` после закрытия игры.
- **Новое меню:** `[1]` Аудит / Восстановление, `[2]` Профили, `[3]` фиксированный профиль «Сбалансированный», `[4]` свет в интерьерах, `[5]` язык, `[6]` Настройки / Тесты.
- Исправление освещения воды (wave64) теперь встроено в новую версию `.exe`; скрипт больше не устанавливает шейдеры. По-прежнему можно проверить статус (`agua-status`) и восстановить старые резервные копии (`[1]` → `[2]` или `agua-restaurar`).
- Предлагает 3 уровня света в меню `[4]`. Уровень 3 выглядит лучше, но **снижает FPS**.
- Аудит только для чтения (`auditar` / `dryrun`) и восстановление настроек, резервных копий и старых шейдеров в `[1]` → `[2]` (или `restaurar`).
- Полностью переведён на португальский, английский и русский (меню `[5]`); испанский, французский, итальянский и турецкий переводят главное меню и используют английский на остальных экранах.

### Как пользоваться
1. Закройте игру.
2. Распакуйте файлы в папку `AconteseAMDLegacy`.
3. Откройте `otimizar_vulkan_rx580.bat`. При первом запуске выберите язык.
4. В первый раз выберите `[6]`, чтобы применить рекомендуемые настройки в `settings.ini` (`[R]` сбрасывает значения по умолчанию, `[A]` применяет).
5. Используйте `[3]`, чтобы закрепить профиль «Сбалансированный» и запускать игру через `.exe`, или `[2]` → `[2]` («Сбалансированный») для запуска с автоматическим восстановлением после закрытия игры.

**Командная строка:** `otimizar_vulkan_rx580.bat auditar nopause` (или `dryrun`), `fixo`, `restaurar`, `settings`, `salvo`, `agua-status`, `agua-restaurar`, а также профили `equilibrado`, `2cascatas`, `turbo60`, `perfilgpu`, `diag`, `diag-isa`. Добавьте `nopause`, чтобы не делать паузу в конце.

**Баг с солнцем:** если солнце исчезло, откройте `[6]` → `[4]`: качество `[3]` (Сбалансированный), резкость `[1]` (авто), экспозиция `[1]` (0.0), пресет `[1]` (Безопасный v5.3); в `[6]` → `[2]` выберите апскейлер `[4]` (DittoSR) и примените через `[A]`. Если интерьеры слишком светлые, используйте `[4]` → `[2]`.

**Производительность:** около 14 FPS на тестовом ПК. Результаты могут отличаться; профили `[5]` и `[6]` предназначены только для диагностики и сильно снижают FPS.

## Créditos / Credits
Acontese AMD Legacy: [baianoleek2/acontese-amd-legacy](https://git.gtahub.st/baianoleek2/acontese-amd-legacy)

Otimizador / Optimizer / Оптимизатор BY: @_EUFROST
