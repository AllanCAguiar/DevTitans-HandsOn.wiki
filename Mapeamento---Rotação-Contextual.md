# Mapeamento - Rotação Contextual

## Objetivo

Permitir que vídeos rotacionem automaticamente mesmo com a rotação do sistema bloqueada, sem afetar outros tipos de mídia (ex: música).

A rotação contextual funciona apenas quando:

- A rotação do usuário está bloqueada
- Existe reprodução ativa de vídeo
- O app atual (top task) corresponde ao UID que está reproduzindo vídeo

---

## Problema Original

No Android padrão:

- Se a rotação está bloqueada → nenhum app rotaciona
- Apps como YouTube forçam rotação internamente
- Outros apps (galeria, navegador, players simples) não

Objetivo do projeto:

> Tornar o comportamento consistente para qualquer app que reproduza vídeo.

---

## Estratégia Geral

O sistema observa três sinais principais:

1. Mudança de app em primeiro plano (Top Task)
2. Reprodução ativa de mídia (AudioPlaybackConfiguration)
3. Orientação física do dispositivo (sensor)

Esses sinais são correlacionados para decidir se a rotação deve ser temporariamente sobreposta.

---

## Escopo

O comportamento:

- Não depende de fullscreen
- Não depende de modo imersivo
- Não modifica apps
- Não interfere quando auto-rotação está habilitada