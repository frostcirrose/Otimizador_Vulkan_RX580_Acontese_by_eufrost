# Otimizador_Vulkan_RX580_Acontese_by_eufrost
# Otimizador Vulkan RX 580 para Acontese AMD Legacy

[Português](#português) | [English](#english) | [Русский](#русский)

## Português

### O que é este repositório
Um script para Windows (`.bat`) que ajusta e diagnostica o **Acontese AMD Legacy**, um port que roda um título de Xbox Series no Windows, adaptado à Radeon RX 580 (Polaris). Este repositório **não é o port** e não inclui o jogo nem o launcher.

> ⚠️ **Testado apenas em uma RX 580 (2048SP) com o Acontese.** Não há testes em outras placas, jogos ou ports.

### Como funciona
- Aplica perfis de desempenho no `rx580_env.txt` e ajusta o `settings.ini`.
- Abre o launcher, coleta logs da sessão e restaura o `rx580_env.txt` anterior ao fechar o jogo.
- Instala a correção de luz da água, com backup e verificação SHA-256.
- Oferece 3 níveis de luz no menu [L]. O nível 3 melhora o visual, mas **perde FPS**.
- Restaura as configurações pela opção [7].
- Interface completa em português, inglês e russo (menu [9]); espanhol, francês, italiano e turco usam o inglês nas telas sem tradução.

### Como usar
1. Feche o jogo.
2. Extraia os arquivos na pasta `AconteseAMDLegacy`.
3. Abra `otimizar_vulkan_rx580.bat`.
4. Na primeira vez, use [A] → 1 e depois [6].
5. Jogue pela opção [1].

**Bug do sol:** se o sol sumir, use [6] (preset 1), upscaler **A** e exposição **1**.

**Desempenho:** cerca de 14 FPS no PC de teste. Os resultados podem variar.

## English

### What is this repository
A Windows script (`.bat`) that tunes and diagnoses **Acontese AMD Legacy**, a port that runs an Xbox Series title on Windows, adapted to the Radeon RX 580 (Polaris). This repository **is not the port** and does not include the game or the launcher.

> ⚠️ **Tested only on one RX 580 (2048SP) with Acontese.** No tests on other cards, games or ports.

### How it works
- Applies performance profiles to `rx580_env.txt` and tunes `settings.ini`.
- Opens the launcher, collects session logs and restores the previous `rx580_env.txt` when the game closes.
- Installs the water lighting fix, with backup and SHA-256 verification.
- Offers 3 light levels in menu [L]. Level 3 looks better but **costs FPS**.
- Restores settings with option [7].
- Interface fully localized in Portuguese, English and Russian (menu [9]); Spanish, French, Italian and Turkish fall back to English where not translated.

### How to use
1. Close the game.
2. Extract the files into the `AconteseAMDLegacy` folder.
3. Open `otimizar_vulkan_rx580.bat`.
4. The first time, use [A] → 1, then [6].
5. Play with option [1].

**Sun bug:** if the sun disappears, use [6] (preset 1), upscaler **A** and exposure **1**.

**Performance:** about 14 FPS on the test PC. Results may vary.

## Русский

### Что это за репозиторий
Скрипт для Windows (`.bat`), который настраивает и диагностирует **Acontese AMD Legacy** — порт тайтла Xbox Series для Windows, адаптированный под Radeon RX 580 (Polaris). Этот репозиторий **не является портом** и не содержит игру или лаунчер.

> ⚠️ **Проверено только на одной RX 580 (2048SP) с Acontese.** На других видеокартах, играх и портах тесты не проводились.

### Как это работает
- Применяет профили производительности к `rx580_env.txt` и настраивает `settings.ini`.
- Открывает лаунчер, собирает логи сессии и восстанавливает прежний `rx580_env.txt` после закрытия игры.
- Устанавливает исправление освещения воды с резервной копией и проверкой SHA-256.
- Предлагает 3 уровня света в меню [L]. Уровень 3 выглядит лучше, но **снижает FPS**.
- Восстанавливает настройки через пункт [7].
- Полностью переведён на английский и русский языки (меню [9]); испанский, французский, итальянский и турецкий используют английский для непереведённых экранов.

### Как пользоваться
1. Закройте игру.
2. Распакуйте файлы в папку `AconteseAMDLegacy`.
3. Откройте `otimizar_vulkan_rx580.bat`.
4. В первый раз выберите [A] → 1, затем [6].
5. Запускайте игру через пункт [1].

**Баг с солнцем:** если солнце исчезло, используйте [6] (пресет 1), апскейлер **A** и экспозицию **1**.

**Производительность:** около 14 FPS на тестовом ПК. Результаты могут отличаться.

## Créditos / Credits
Acontese AMD Legacy: [baianoleek2/acontese-amd-legacy](https://git.gtahub.st/baianoleek2/acontese-amd-legacy)

Otimizador / Optimizer / Оптимизатор BY: @_EUFROST
