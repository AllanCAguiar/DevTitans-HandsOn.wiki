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
```
## Por que não usar CONTENT_TYPE_UNKNOWN?

Alguns apps usam:

- USAGE_MEDIA

- CONTENT_TYPE_UNKNOWN

Tratar UNKNOWN como vídeo causa:

- Rotação permanente na galeria após fechar vídeo

- Navegadores rotacionando sem vídeo ativo

Por isso UNKNOWN isoladamente é ignorado.

---

## Grace Time

Para evitar flicker durante pausas rápidas:

- mLastMovieSeenUptime[uid] é atualizado

- isMoviePlaybackActiveOrRecent(uid) valida dentro de VIDEO_GRACE_MS

O grace time é aplicado apenas quando:

- O mesmo UID continua ativo

- Ainda existem sinais fortes recentes

Não é aplicado quando:

- O vídeo é fechado

- Não há mais sinal de MOVIE ou AV_SYNC