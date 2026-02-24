# Mapeamento - Rotação Contextual

## Objetivo
Permitir que a rotação acompanhe o sensor **apenas quando o usuário estiver com a rotação bloqueada** e houver **reprodução de vídeo ativa (ou muito recente)** no app em primeiro plano (ex.: Galeria / Browser com YouTube).

Fora desse cenário:
- o bloqueio de rotação do usuário é respeitado
- a rotação volta ao valor original (geralmente retrato)

---

## Onde o controller é iniciado
O `VideoRotationController` é iniciado dentro do ciclo de vida de Views do SystemUI, **sem CoreStartable**.

Atualmente a inicialização/parada acontece em:
- `frameworks/base/packages/SystemUI/.../NavigationBarView.java`
- `frameworks/base/packages/SystemUI/.../PhoneStatusBarView.java`

Chamadas típicas:
- `onAttachedToWindow()` → `mVideoRotationController.start()`
- `onDetachedFromWindow()` → `mVideoRotationController.stop()`

> Observação histórica: inicialmente testamos em PhoneStatusBarView e NavigationBarView por causa de um escopo anterior (tela cheia), e depois reaproveitamos o mesmo caminho de inicialização.

---

## Componentes principais
- **Task/Top App Tracking**
  - listener de mudança de tarefa para manter:
    - `mTopTaskId`
    - `mTopUid`
    - `mTopPackage`

- **Detecção de “vídeo tocando”**
  - baseada em `AudioManager.AudioPlaybackCallback` e `AudioPlaybackConfiguration`
  - mantém um cache de “vídeo visto recentemente” por UID: `mLastMovieSeenUptime[uid]`

- **Sensor de orientação**
  - `OrientationEventListener` converte `degrees` → `Surface.ROTATION_*`
  - aplica histerese simples pra evitar jitter

- **Aplicação de rotação**
  - usa `RotationPolicy.setRotationLockAtAngle(...)`
  - só força a rotação quando estiver “armado” e em situação de vídeo

---

## Estados do controller
- **Desarmado (mArmed = false)**
  - não força rotação

- **Armado (mArmed = true)**
  - salva `mRestoreRotation` (rotação original travada)
  - força rotação seguindo o sensor enquanto detectar vídeo

- **Restauração**
  - ao perder condição de vídeo ou ao sair do app, restaura `mRestoreRotation`

---

## Parâmetros importantes
- `VIDEO_GRACE_MS`
  - janela de tolerância em ms (“vídeo recente”) após detectar playback
- `ORIENTATION_DEBOUNCE_MS`
  - debounce do sensor para reduzir spam
- `POLL_MS`
  - polling de fallback para revalidar estado periodicamente