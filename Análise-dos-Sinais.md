# Análise dos Sinais para detectar vídeo

## Problema
Nem todo áudio `USAGE_MEDIA` significa vídeo.
Exemplos:
- player de música (Eleven)
- sons do app / preview
- áudio sem vídeo (YouTube Music, etc.)

A meta é marcar como “vídeo” apenas quando houver sinais fortes de conteúdo audiovisual.

---

## Fontes de sinal
### 1) AudioPlaybackConfiguration (APC)
O controller observa o callback:

- `AudioManager.registerAudioPlaybackCallback(...)`
- `onPlaybackConfigChanged(List<AudioPlaybackConfiguration> configs)`

Para cada `AudioPlaybackConfiguration` ativa:
- `c.isActive()`
- `c.getClientUid()`
- `aa.getUsage()`
- `aa.getContentType()`
- `aa.getFlags()` (ex.: `FLAG_HW_AV_SYNC`)

---

## Heurística adotada
Requisitos mínimos:
1. `c.isActive() == true`
2. `uid > 0`
3. `AudioAttributes.getUsage() == USAGE_MEDIA`

Sinais fortes de vídeo (qualquer um):
- `contentType == CONTENT_TYPE_MOVIE`
- `flags` contém `FLAG_HW_AV_SYNC`

Regras:
- Não marcar como vídeo se for **usage != MEDIA**
- Não tratar `CONTENT_TYPE_UNKNOWN` como vídeo se **não houver** `FLAG_HW_AV_SYNC`

Quando marcado como vídeo:
- registra timestamp por UID:
  - `mLastMovieSeenUptime.put(uid, now)`

---

## Grace time (vídeo recente)
A detecção de áudio pode “sumir” por instantes (troca de player, pausa breve, buffer, transição de fullscreen).
Para evitar que a rotação desligue instantaneamente:
- mantemos um grace time por UID
- `isMoviePlaybackActiveOrRecent(uid)` retorna verdadeiro se:
  - `now - lastSeen <= VIDEO_GRACE_MS`

---

## Logs úteis
Logs por config ativa ajudam a entender falsos positivos:
- uid
- playerType
- usage/content/flags
- piid (playerInterfaceId)

Isso permite:
- comparar players de música vs vídeo
- detectar quando um app reporta contentType=UNKNOWN mas com AV_SYNC