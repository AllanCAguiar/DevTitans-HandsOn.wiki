# Fluxo de Decisão de Rotação

## Visão geral
O controller só age quando:
- a rotação do usuário está **travada**
- o app do topo tem sinal de **vídeo ativo ou recente**
- o sensor indica uma rotação “estável” (histerese + debounce)

---

## Fluxograma (texto)
1. start():
   - registra TaskStack listener
   - registra AudioPlaybackCallback
   - habilita OrientationEventListener
   - inicia polling (fallback)

2. Atualiza topo (task/uid/pkg):
   - onTopTaskPossiblyChanged()

3. onPlaybackConfigChanged():
   - para cada config ativa:
     - se USAGE_MEDIA e (MOVIE ou AV_SYNC):
       - marca uid como “vídeo visto agora”

4. onOrientationChanged():
   - converte graus → rotação (0/90/180/270)
   - aplica debounce
   - se mudou:
     - atualiza mDesiredRotation
     - evaluateState()

5. evaluateState():
   - se !started: return
   - se rotação NÃO está travada:
     - se armado: restoreAndDisarm()
     - return
   - se top inválido:
     - se armado: restoreAndDisarm()
     - return
   - videoForTop = isMoviePlaybackActiveOrRecent(topUid)
   - se !videoForTop:
     - se armado: restoreAndDisarm()
     - return
   - se ainda não armado:
     - arma:
       - mArmed = true
       - mArmedTaskId = topTaskId
       - mRestoreRotation = rotação atual
       - mLastAppliedRotation = -1
   - applyDesiredRotationIfNeeded()

6. applyDesiredRotationIfNeeded():
   - se !armed: return
   - se current == desired: return
   - se lastApplied == desired: return
   - RotationPolicy.setRotationLockAtAngle(enabled=true, rotation=desired)
   - lastApplied = desired

7. restoreAndDisarm():
   - restaura mRestoreRotation (com validação)
   - limpa flags/estado armado

---

## Fluxograma (Mermaid)

```mermaid
flowchart TD
    A["start()"] --> B["Register listeners"]
    B --> C["TaskStackChangeListener"]
    B --> D["AudioPlaybackCallback"]
    B --> E["OrientationEventListener"]
    B --> F["Playback Poll"]

    C --> G["evaluateState()"]
    D --> G
    E --> G
    F --> G

    G --> H{"Rotation locked?"}
    H -- "No" --> I["restoreAndDisarm()"]
    H -- "Yes" --> J{"Top valid?"}
    J -- "No" --> I
    J -- "Yes" --> K{"Video active/recent?"}
    K -- "No" --> I
    K -- "Yes" --> L{"Armed?"}
    L -- "No" --> M["Arm controller"]
    L -- "Yes" --> N["Apply desired rotation"]
    M --> N
  N --> Z