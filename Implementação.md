
---

## 4) `Implementação.md`

```md
# Implementação

## Arquivo principal
- `frameworks/base/packages/SystemUI/src/com/android/systemui/rotation/video/VideoRotationController.java`

---

## Onde é iniciado (estado atual)
O controller é iniciado dentro de Views do SystemUI:

- `NavigationBarView.java`
- `PhoneStatusBarView.java`

Pontos:
- `onAttachedToWindow()` → `mVideoRotationController.start()`
- `onDetachedFromWindow()` → `mVideoRotationController.stop()`

> Ainda não migramos para CoreStartable/boot. O ciclo de vida é o da View.

---

## start()
O start faz:
- registra `TaskStackChangeListeners`
- inicia polling (`mPlaybackPoll`)
- registra `AudioPlaybackCallback`
- cria e habilita `OrientationEventListener`
- faz fetch inicial do Top Task

---

## stop()
O stop faz:
- `restoreAndDisarm()`
- unregister de listeners/callbacks
- desabilita OrientationEventListener
- remove callbacks do polling
- (opcional) limpa estado interno (top uid/task, cache de vídeo visto etc.)

---

## Polling (fallback)
Mesmo com callbacks, há cenários em que a rotação “fica atrasada”:
- callbacks não chegam (ou chegam inconsistentes)
- troca de player em apps específicos
- transições de fullscreen / pip

O polling roda a cada `POLL_MS`:
- se tiver top válido, chama `refreshFromActivePlaybackConfigs()`
- sempre roda `evaluateState()`
- reagenda enquanto `mStarted`

---

## Orientação: degrees -> rotation
`degreesToRotationWithHysteresis()`:
- normaliza 0..359
- possui zonas de aceitação (janela W)
- se fora das zonas, mantém rotação anterior para evitar jitter

Logs sugeridos:
- `degrees=... -> rot=...`

---

## Aplicação de rotação
`RotationPolicy.setRotationLockAtAngle(context, true, desiredRotation, caller)`.

Proteções:
- não “briga” com a rotação se já estiver no valor desejado
- não spamma se `mLastAppliedRotation` já for igual ao desired

---

## Como “vídeo” é detectado
Via `AudioPlaybackConfiguration`:
- apenas configs ativas
- apenas `USAGE_MEDIA`
- sinaliza vídeo se:
  - `CONTENT_TYPE_MOVIE` OU `FLAG_HW_AV_SYNC`

Quando detecta:
- `mLastMovieSeenUptime[uid] = now`

`isMoviePlaybackActiveOrRecent(uid)`:
- retorna true se (now - lastSeen) <= VIDEO_GRACE_MS

---

## Bugs conhecidos / mitigação
### 1) “Após abrir um vídeo, o app continua rotacionando”
Isso ocorre quando o UID continua marcado como “vídeo recente” pelo grace time.
Mitigação típica:
- invalidar rapidamente o cache quando não houver mais sinais fortes
- reduzir grace time ou condicioná-lo a sinais complementares

### 2) “Fica preso em paisagem por ~1s ao fechar app”
Pode ser corrida entre:
- restoreAndDisarm()
- último evento do sensor
- último refresh/poll
Mitigação possível:
- garantir que stop() e restore sejam idempotentes e limpem estado
- evitar aplicar rotação se top task já mudou/está inválida