## Português

### O que é este repositório
Um script para Windows (`.bat`) que ajusta e diagnostica o Acontese AMD Legacy, um port que roda um título de Xbox Series no Windows, adaptado à Radeon RX 580 (Polaris). Este repositório não é o port e não inclui o jogo nem o launcher.

⚠️ Testado apenas em uma RX 580 (2048SP) com o Acontese. Não há testes em outras placas, jogos ou ports.
✅ Compatível com a nova versão do **Acontese 0.4.0**.

### Novidades desta atualização (v5.3)
- Compatibilidade atualizada para a nova versão do **Acontese 0.4.0**.
- **Bug do sol corrigido** nesta versão.
- Correção de luz/água nativa no `.exe` (menu `[A]` e instalação externa removidos; restauração de backups antigos segue em `[1]` → `[2]` ou `agua-restaurar`, com validação SHA-256).
- Menu reorganizado em **INICIAR** (`[1]` Verificar/restaurar, `[2]` Jogar com perfil, `[3]` Gravar Equilibrado) e **CONFIGURAR** (`[4]` Luz em interiores, `[5]` Idioma, `[6]` Configurações/testes, `[0]` Sair), além dos atalhos `salvo` e `auditar`.
- Novo **Perfil salvo** (`salvo`), que abre o jogo sem regravar `rx580_env.txt`, `settings.ini` ou plano de energia.
- Suporte a UTF-8 (CP 65001) e 7 idiomas (`pt`, `en`, `es`, `fr`, `it`, `tr` e `ru`).
- Editor em etapas no menu `[6]` (resolução customizada, upscaler, frame generation, qualidade/nitidez/exposição/preset, `[V]`, `[R]` e `[A]`).
- Relatório `:relatorio` internacionalizado e leitura mais estrita de `LUZ_NIVEL=[1-3]`.

### Como funciona
- Aplica perfis de desempenho no `rx580_env.txt` e ajusta o `settings.ini`.
- Abre o launcher, coleta logs da sessão e restaura o `rx580_env.txt` anterior ao fechar o jogo.
- Mantém verificação/restauração de shaders de água com backup e validação SHA-256.
- Oferece 3 níveis de luz no menu `[4]`. O nível 3 melhora o visual, mas perde FPS.
- Restaura configurações e backups pelo menu `[1]` → `[2]`.

### Como usar
1. Feche o jogo.
2. Extraia os arquivos na pasta `AconteseAMDLegacy`.
3. Abra o `.bat` atualizado.
4. Configure o `settings.ini` em `[6]` (e o brilho em `[4]`, se quiser).
5. Jogue por `[2]` (perfis) ou `[1]` → opção de perfil salvo.

Desempenho: cerca de 14 FPS no PC de teste. Os resultados podem variar.

---

## English

### What is this repository
A Windows script (`.bat`) that tunes and diagnoses Acontese AMD Legacy, a port that runs an Xbox Series title on Windows, adapted to the Radeon RX 580 (Polaris). This repository is not the port and does not include the game or the launcher.

⚠️ Tested only on one RX 580 (2048SP) with Acontese. No tests on other cards, games or ports.
✅ Compatible with the new **Acontese 0.4.0** release.

### What's new in this update (v5.3)
- Updated compatibility for the new **Acontese 0.4.0** release.
- **Sun bug fixed** in this version.
- Native water/lighting fix in the `.exe` (menu `[A]` and external installer removed; legacy backup restore remains under `[1]` → `[2]` or `agua-restaurar`, with SHA-256 checks).
- Menu split into **START** (`[1]` Check/restore, `[2]` Play with profile, `[3]` Save Balanced) and **SETUP** (`[4]` Indoor lighting, `[5]` Language, `[6]` Settings/tests, `[0]` Exit), plus `salvo` and `auditar` CLI flags.
- New **Saved profile** (`salvo`) mode to launch without rewriting `rx580_env.txt`, `settings.ini`, or the power plan.
- UTF-8 (CP 65001) handling and 7 languages (`pt`, `en`, `es`, `fr`, `it`, `tr`, and `ru`).
- Step-based `[6]` editor (custom resolution, upscaler, frame generation, quality/sharpness/exposure/preset, `[V]`, `[R]`, and `[A]`).
- Localized `:relatorio` output and stricter `LUZ_NIVEL=[1-3]` parsing.

### How it works
- Applies performance profiles to `rx580_env.txt` and tunes `settings.ini`.
- Opens the launcher, collects session logs, and restores the previous `rx580_env.txt` when the game closes.
- Keeps water shader verification/restore with backup and SHA-256 validation.
- Offers 3 light levels in menu `[4]`. Level 3 looks better but costs FPS.
- Restores settings and backups via `[1]` → `[2]`.

### How to use
1. Close the game.
2. Extract the files into the `AconteseAMDLegacy` folder.
3. Open the updated `.bat`.
4. Configure `settings.ini` in `[6]` (and lighting in `[4]` if desired).
5. Play via `[2]` (profiles) or `[1]` → saved profile option.

Performance: about 14 FPS on the test PC. Results may vary.

---

## Créditos / Credits
- Acontese AMD Legacy: `baianoleek2/acontese-amd-legacy`
- Otimizador / Optimizer BY: `@_EUFROST`
- Créditos / Credits: `@coquinho93`, `@seregadrain`
