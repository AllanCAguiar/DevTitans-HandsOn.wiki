## Fase 1 - Análise dos Sinais
Nesta fase, realiza-se a análise dos sinais disponíveis no sistema Android capazes de indicar
a reprodução de conteúdo multimídia. Embora dois sinais principais já tenham sido
identificados previamente, propõe-se a inclusão de um terceiro mecanismo complementar,
essencial para reduzir a ocorrência de falsos positivos. como, por exemplo, a rotação da
tela durante a reprodução de áudio em segundo plano (e.g., Spotify)

- **MediaSessionManager:** Abordagem Semântica
O MediaSessionManager fornece uma abordagem de alto nível para identificação do estado
de reprodução de mídia. Aplicações multimídia modernas publicam uma MediaSession,
permitindo ao sistema consultar o estado de reprodução por meio do objeto PlaybackState,
cujos estados incluem Playing, Paused e Buffering.

    **Localização no AOSP:**  `frameworks/base/media/java/android/media/session/MediaSessionManager.java`

    **Vantagens:**

        - Disponibiliza metadados ricos sobre a mídia.
        - Alguns aplicativos informam explicitamente se o conteúdo reproduzido é áudio ou vídeo.

    Limitações:

        - Aplicações mal implementadas ou players de vídeo baseados em navegadores antigos podem não registrar corretamente a MediaSession.


- **AudioManager:** Abordagem de Baixo Nível
O AudioManager fornece uma abordagem mais direta, baseada na verificação do estado
global do áudio no sistema, por meio de métodos como isMusicActive() ou pelo monitoramento do foco de áudio.

    **Vantagens:** 
 
        - Alta confiabilidade na detecção de que algum conteúdo de áudio está sendo reproduzido.

    **Limitação Crítica (Problema do Podcast)**: 

        - O sistema Android não diferencia nativamente o áudio proveniente de aplicações de música (e.g., Spotify) daquele oriundo de vídeos (e.g., YouTube). 

  Dessa forma, basear a decisão de rotação exclusivamente nesse
sinal pode resultar em comportamentos indesejados, como a rotação da tela quando o
usuário está apenas ouvindo música em posição deitada


- **Sinal de Desempate:** FLAG_KEEP_SCREEN_ON e Categoria da Aplicação
Para mitigar ambiguidades entre reprodução de áudio e vídeo, propõe-se a utilização de
heurísticas adicionais:
    - Manutenção da Tela Ativa: Aplicações de vídeo geralmente utilizam a flag
WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON, enquanto players de música permitem que a tela desligue.
    - Categoria ou Lista de Permissão (Allowlist): Avaliação da categoria da aplicação que detém o foco de áudio pode fornecer indícios adicionais sobre o tipo de
mídia reproduzida.