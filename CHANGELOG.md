# CHANGELOG

### 2026-12-09T11:11:21+03:00 — Единая навигация ZeTer в README

- Документация: добавлены фирменный SVG и одинаковые навигационные ссылки в русской и английской версиях README. Существующий текст, требования, предупреждения и история сохранены. Код и версия приложения не изменены.
- Проверка: исходные README восстанавливаются удалением только добавленного блока; запуск приложения и оборудования не выполнялся.

### 2026-11-16T20:53:17+03:00 - Контакты для связи в README

- Документация: контактный раздел внизу README оформлен единым списком из 12 адресов; добавлены недостающие ссылки, включая https://dkoles.com/, и уточнена подпись Telegram-группы.

### 2026-10-11T14:07:45+03:00 — Все контакты разработчика в README

- Добавлено: Facebook, VK, Instagram, TenChat, X, Threads, OK и Telegram-группа «обо мне, проекты и чат».
- Документация: контактные разделы доступны на русском и английском; адреса видны целиком; сохранены Email, личный Telegram и LinkedIn.

### 2026-10-11T12:17:36+03:00 — Понятный старт для пользователей Windows

- Changed: русская и английская README теперь показывают готовые Windows-файлы, статус Prerelease, шаги скачивания и запуска, дополнительные требования и отдельную установку из исходников.
- Verification: проверены имена файлов по опубликованным release-данным, требования по упаковочным инструкциям, относительные ссылки по Git tree и whitespace через git diff --check. Программы и EXE не запускались.

### 2026-10-11T10:41:42+03:00 — Контакты разработчика в README

- Добавлено: в самом низу README размещены ссылки на почту, Telegram и LinkedIn разработчика без подписей сервисов и значков.

## 2026-09-25 — модульная архитектура и AI-навигация

- Монолитный voiceflow.py разделён на пакет voiceflow_app: runtime, services, ui и app boundaries.
- VoiceFlowOfflineApp разделён на UI/controls/hotkeys/recording/streaming/actions mixins без намеренного изменения пользовательского поведения.
- voiceflow.py оставлен тонким совместимым entrypoint для команды запуска и PyInstaller.
- Сохранён source/frozen contract расположения voiceflow_logs и voiceflow_settings.
- CI теперь компилирует весь package и проверяет structural repository contracts.
- Добавлены AGENTS.md, AI_CONTEXT, DEVELOPMENT и обновлённая архитектурная карта.
- Для проходки запускается обновление Windows portable binary и packaged self-test.

## 2026-09-25 — Architecture 2.0: Testable Realtime Core

- Realtime dedupe/punctuation/final-tail/voice-command decisions вынесены в независимый voiceflow_app/core/realtime.py.
- Recording state classification вынесена в core/recording_state.py.
- Windows hotkey edge/debounce state machine вынесена в core/hotkey_state.py и подключена к polling/handler runtime.
- Добавлены независимые regression tests без Tkinter, микрофона и Whisper.
- app/main_window.py, app/recording.py и app/hotkeys.py больше не используют wildcard context import.
- Добавлены architecture guards, запрещающие core импортировать runtime/context/Tkinter и возвращать wildcard в новые state owners.
- Пользовательская образовательная документация перенесена из корня docs/ в docs/user-guide/.
- Техническая документация и AI-навигация обновлены под новые boundaries.
- Windows portable binary пересобирается и проходит packaged self-test.

### Corrective validation fix

- Удалён оставшийся фрагмент старой inline hotkey edge-логики, который попал в mechanical extraction и вызвал IndentationError в первом CI run Architecture 2.0.
- Runtime polling теперь имеет один source of truth: core/hotkey_state.py.

## 2026-09-25 — Architecture 2.1: Context Elimination & Runtime Decomposition

- Удалён transitional voiceflow_app/context.py.
- ui.py, controls.py, streaming.py, actions.py и entrypoint.py переведены с wildcard context imports на явные owner imports.
- 1400+ строк runtime.py разделены на config.py, diagnostics.py, dependencies.py, hotkey_config.py, settings.py, voice_commands.py и windows.py.
- runtime.py оставлен только как небольшой backward-compatible facade для ещё не мигрированных legacy services/UI и внешних import paths.
- Добавлены architecture guards: context.py не может вернуться незаметно, app orchestration не допускает wildcard imports, runtime facade ограничен по размеру.
- AI/architecture документация синхронизирована с новыми владельцами.
- Windows portable binary пересобирается после изменения import/package graph.

### Corrective Architecture 2.1 test update

- Обновлён repository contract для APP_DIR: после декомпозиции canonical owner пути приложения находится в config.py, а не в compatibility runtime.py.
- Первый Architecture 2.1 CI run подтвердил compile и остальные 27 тестов; stale structural oracle исправлен без изменения runtime behavior.

### Packaged self-test hardening

- voiceflow.py дополнительно упрощён: теперь он импортирует только startup entrypoint.
- GUI/app import graph перенесён за --self-test gate; packaged self-test ловит import regressions и пишет structured JSON evidence.
- GitHub Actions smoke-test получил bounded 90-second timeout, принудительное завершение зависшего EXE и вывод self-test payload.
- Это устраняет возможность бесконечно ждать windowed PyInstaller error dialog при import-time regression.

### Compatibility facade regression guard

- Packaged self-test локализовал ImportError: runtime facade не реэкспортировал HOTKEY_START_GUARD_SECONDS.
- Константа возвращена в compatibility surface.
- Добавлен AST contract, который проверяет, что все явные app imports из runtime действительно существуют в facade до запуска packaging.

## 2026-09-25 — Architecture 2.2: Runtime Facade Retirement

- Удалены все внутренние imports из voiceflow_app/runtime.py.
- services/audio.py, services/transcription.py, services/text_cleaner.py, ui/notifications.py и ui/tray.py переведены с wildcard runtime imports на явные canonical owners.
- app/main_window.py, app/recording.py и app/hotkeys.py также переведены с compatibility facade на config/diagnostics/dependencies/hotkey_config/settings/windows.
- Во всём voiceflow_app теперь запрещены wildcard imports.
- runtime.py сокращён до внешнего re-export-only compatibility facade без собственной implementation logic и внутренних consumers.
- Repository contracts механически запрещают возврат internal runtime dependencies и implementation внутрь facade.
- Windows package пересобирается для проверки нового import graph.

## 2026-09-25 — Architecture 2.3: Service Contracts & Dependency Inversion

- Audio-device enumeration вынесена из dependencies.py в отдельный audio_devices.py с injectable backend и offline fake-device tests.
- CUDA/DLL/subprocess probing вынесен из LocalTranscriber в cuda_runtime.py; transcriber получает backend_runtime и model_factory через явные injection seams.
- Windows registry startup и foreground/paste implementation разделены на windows_startup.py и windows_insertion.py; windows.py сохранён как совместимый re-export facade.
- Добавлены services/contracts.py с Protocol-контрактами для AudioRecorder, LocalTranscriber и LocalTextCleaner.
- Добавлены offline regression tests для microphone catalog, CUDA backend policy/preflight cache и соответствия concrete services объявленным contracts.
- Repository guards запрещают возвращать device discovery в dependencies.py и CUDA environment probing внутрь transcription service.
- Пользовательское runtime-поведение намеренно не менялось; Windows binary пересобирается для проверки нового dependency graph.

## 2026-09-25 — Architecture 2.4: Application Ports & Headless Session Controller

- Создан composition.py с injectable ApplicationServices; VoiceFlowOfflineApp больше не создаёт AudioRecorder/LocalTranscriber/LocalTextCleaner/NotificationManager/TrayManager напрямую.
- Concrete desktop services загружаются лениво в composition root, поэтому composition/session modules импортируются в offline tests без Tk/PortAudio/Whisper runtime.
- Создан app/session_controller.py: headless owner session_id, capture lifecycle, stable committed text и service pipeline frames -> WAV -> transcription -> optional cleanup.
- Realtime stable commits теперь записываются через session controller; streaming frames -> WAV -> Whisper orchestration также проходит через него.
- Recording start/stop/recovery делегируют recorder lifecycle session controller вместо прямого управления AudioRecorder из Tk mixin.
- Добавлены headless tests start -> frames -> transcription -> commit -> stop, double-start race, stop/restart, failed-start recovery, stop failure и finalizing race.
- Исправлен latent Architecture 2.3 regression: recording warm-up больше не вызывает удалённый private _windows_missing_cuda_dlls; добавлен public backend_candidates contract.
- Packaged self-test теперь строит default ApplicationServices и проверяет composition graph без открытия GUI.

### Architecture 2.4 stop-order preservation

- Session controller теперь умеет раздельно stop capture и discard buffered frames.
- RecordingMixin сохраняет прежний realtime порядок: stop microphone -> signal streaming worker -> discard frames, чтобы не увеличивать риск потери последнего доступного chunk при stop race.
- Добавлен regression test на deferred frame discard.

## 2026-09-25 — Architecture 2.5: Headless Realtime Policy & Queue Contracts

- Realtime timing/profile selection and chunk commit/cancellation decisions extracted from app/streaming.py into pure core/realtime_policy.py.
- Audio signal statistics moved into services/audio_analysis.py; NumPy is imported lazily only for production frame analysis, while thresholds/stat summaries have dependency-free regression tests.
- app/streaming.py now evaluates audio statistics once per candidate chunk instead of recomputing the same metrics for probable-speech detection.
- Main-thread queue decode/stale-session/UI routing moved from streaming.py into app/worker_dispatch.py.
- Added typed worker_messages.py contract with explicit message kinds/payloads, legacy tuple coercion and pure stale-session/after-stop gates.
- Hotkey polling, tray callbacks and streaming workers now enqueue typed worker messages instead of ad-hoc tuple literals.
- Added regression tests for timing profiles, pause/max-duration triggers, quiet/bad chunk advancement, final-chunk cancellation, noisy-room pause statistics and stale session filtering.
- Repository contracts now bound both streaming.py and worker_dispatch.py and prevent direct tuple queue producers from returning in critical producers.

## 2026-09-25 — Architecture 2.6: Headless Realtime Worker Engine

- Frame cursor, realtime transcription context, chunk processing, temporary WAV cleanup and typed result/warning production moved from app/streaming.py into app/realtime_worker.py.
- RealtimeWorkerEngine is GUI-free and accepts recorder/session/message ports plus injected audio-stat, cleanup, dedupe and sleep seams for deterministic offline tests.
- app/streaming.py is reduced to application-side setup plus a small engine adapter while retaining text-shaping/insertion helpers.
- Added headless integration regressions for speech→pause→result, noise→skip→continue, filtered-chunk cursor advancement, cancellation, context reset and transcription-failure recovery.
- Fixed a latent failure-masking path: transcription exceptions that occur before a WAV path is returned can no longer be replaced by an uninitialized wav_path cleanup error.
- Worker queue typing in VoiceFlowOfflineApp now reflects typed/legacy-coercible message objects rather than tuple-only payloads.

## 2026-09-25 — Architecture 2.7: Headless Realtime Text Commit & Insertion Decisions

- Added app/realtime_text_pipeline.py as the headless owner of realtime cleanup, command splitting, inserted-text dedupe, punctuation-at-commit and final-tail decisions.
- app/streaming.py no longer wraps core realtime text decisions; it keeps Tk text rendering, actual paste/notification side effects and voice-control execution.
- worker_dispatch now builds a RealtimeResultPlan before any UI/paste effect and carries typed insertion/command decisions forward.
- Fixed a real metadata propagation bug: StreamResultPayload.commit_meta (sentence pause, forced commit, Whisper sentence end) is now passed into the insertion planner instead of being dropped before punctuation-at-paste.
- Exact paste payload (including trailing separator), raw-vs-cleaned selection and command-vs-text separation are regression-tested without Tk or Windows APIs.
- Worker engine now receives cleanup/dedupe callbacks directly from RealtimeTextPipeline, keeping one text-policy owner across recognition and insertion stages.

## 2026-09-25 — Architecture 2.8: Realtime Delivery Ports & Side-Effect Isolation

- Added stdlib-only TextInsertionPort / VoiceActionPort plus structured DeliveryResult.
- Added desktop_delivery.py as the concrete clipboard/current-target/pyautogui adapter boundary with injectable seams for offline tests.
- Added headless app/realtime_delivery.py controller; realtime insertion and voice-command execution now flow through injected ports instead of importing desktop APIs in streaming.py.
- ApplicationServices now composes delivery ports alongside recorder/transcriber/cleaner/notification/tray services.
- Successful paste remains the only point after which HeadlessSessionController records committed text; failed delivery returns no committed text.
- Removed dead pre-realtime final-result pipeline: unused _process_audio_worker, RESULT/ERROR queue kinds/dispatch branches and unused asynchronous stream-finish queue finalizer.
- app/streaming.py no longer imports pyautogui, Windows target helpers or worker-message producers for legacy finalization.
- Added fake-backed tests for exact paste forwarding, failed-paste commit safety, voice-command reset metadata, whitespace voice payloads, clipboard fallback retention and key/hotkey/sequence delivery.

### Architecture 2.8 corrective compile fix

- Removed a duplicated stream_warning branch header left by mechanical dead-branch extraction; the first 2.8 CI run stopped at compile with IndentationError before tests or packaging.
- No runtime behavior change beyond restoring valid worker-dispatch syntax.

### Architecture 2.8 corrective dependency-boundary fix

- desktop_delivery.py no longer imports the shared dependencies.py facade, because that facade eagerly requires NumPy/sounddevice.
- pyperclip and pyautogui are imported as local optional desktop dependencies, so delivery adapter tests remain runnable before packaging dependencies are installed.
- Added a repository guard preventing desktop delivery from regaining the audio-runtime dependency.

### Architecture 2.8 corrective lazy Windows-adapter fix

- desktop_delivery.py no longer imports windows_insertion.py at module import time; default target capture and native Ctrl+V sender are resolved lazily only when actual delivery occurs.
- This prevents offline delivery tests and composition imports from transitively initializing the legacy audio dependency facade through windows_insertion.
- Desktop delivery tests now use structural fake targets and remain completely independent from Windows/audio modules.

### Architecture 2.8 corrective repository-oracle fix

- Replaced the overly broad string guard for windows_insertion with an AST top-level import check.
- Function-local lazy Windows imports are now explicitly allowed while eager desktop/audio coupling remains forbidden.
- The previous run had all runtime delivery tests passing; only this structural oracle was incorrect.

## 2026-09-25 — Log audit: startup bootstrap + «Логи проблем»

- Проанализирован пользовательский архив runtime-логов: crash/error/warning/traceback не обнаружены; CUDA runtime, large-v3 warm-up, hotkey polling, tray и shutdown завершились штатно.
- Выявлена startup-аномалия: первый log write происходил примерно за 8.5 секунды до single-instance lock из-за eager runtime imports.
- Single-instance mutex вынесен в lightweight single_instance.py и теперь берётся до diagnostics, third-party dependencies, Tk и application graph.
- diagnostics.py больше не создаёт/очищает логи и не пишет snapshot на import-time; logging запускается явно только после успешного single-instance gate.
- Это не позволяет случайному второму запуску очистить _last_run работающего экземпляра.
- Canonical папка runtime-диагностики переименована с voiceflow_logs в «Логи проблем».
- Старый voiceflow_logs не удаляется автоматически и остаётся в .gitignore для защиты старых приватных логов.
- Packaged self-test теперь дополнительно проверяет имя папки «Логи проблем» и полный ApplicationServices graph.
- Добавлены startup bootstrap regression tests без third-party/audio imports.
