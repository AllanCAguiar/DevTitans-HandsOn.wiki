# Análise dos Sinais para detectar vídeo

## Fonte principal

A detecção de vídeo é baseada em:

AudioManager.AudioPlaybackCallback
AudioPlaybackConfiguration

---

## Filtro Base

Para considerar um playback relevante:

- isActive() == true
- AudioAttributes.USAGE_MEDIA

---

## Sinais Fortes de Vídeo

Um playback é considerado vídeo quando:

- CONTENT_TYPE_MOVIE
  OU
- FLAG_HW_AV_SYNC está presente

Implementação simplificada:

```java
if (aa.getUsage() != AudioAttributes.USAGE_MEDIA) continue;

boolean isMovie = aa.getContentType() == AudioAttributes.CONTENT_TYPE_MOVIE;
boolean hasAvSync = (aa.getFlags() & AudioAttributes.FLAG_HW_AV_SYNC) != 0;

if (!isMovie && !hasAvSync) continue;