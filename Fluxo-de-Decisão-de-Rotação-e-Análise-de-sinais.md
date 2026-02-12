## 1 Introdução
O sistema operacional Android implementa um mecanismo complexo para gerenciamento
da rotação de tela, integrando informações provenientes de sensores físicos, preferências
do usuário e solicitações explícitas das aplicações. Este documento apresenta uma análise
técnica do componente responsável por essa decisão no Android Open Source Project
(AOSP), com foco na classe DisplayRotation.

## 2 Arquivo e Classe Responsáveis
O cálculo da rotação do display é realizado pela classe DisplayRotation, localizada no
seguinte caminho do código-fonte do AOSP: **Caminho:**`frameworks/base/services/core/java/com/android/server/wm/DisplayRotation.java`


**Classe**: DisplayRotation

Essa classe integra o subsistema do WindowManager e atua como o núcleo responsável
pela decisão da orientação final do display.

## 3 Método Central de Decisão
O método que concentra a lógica de decisão da rotação é:

### Método responsável pela decisão de rotação

```java
@Surface.Rotation
int rotationForOrientation(
    @ScreenOrientation int orientation,
    @Surface.Rotation int lastRotation
)
````
Esse método calcula a rotação adequada considerando a orientação solicitada pela
aplicação, o estado do sensor de orientação, a trava de rotação definida pelo usuário e
diferentes modos especiais do sistema.

## 4 Fluxo Geral de Decisão
A lógica de decisão segue uma hierarquia de precedência bem definida:
- 1. Verificação de rotação fixa definida pelo usuário.
- 2. Leitura da rotação sugerida pelo sensor de orientação.
- 3. Avaliação de estados especiais do dispositivo (dock, HDMI, modo VR, entre outros).
- 4. Análise da orientação solicitada explicitamente pela aplicação.
- 5. Definição da rotação final compatível com o pedido da aplicação.
Esse fluxo garante previsibilidade e consistência no comportamento da rotação do
sistema.

## 5 Desafio Conceitual: Identificação de Reprodução de
Vídeo

O WindowManagerService não possui conhecimento semântico sobre o conteúdo exibido
em uma janela. Dessa forma, a identificação de um estado como “reprodução de vídeo”
deve ser inferida a partir de informações indiretas.

- 5.1 Abordagem Baseada no Aplicativo em Primeiro Plano
Uma estratégia consiste em verificar a Activity atualmente em foco e comparar seu nome
de pacote com aplicações conhecidas por reproduzir vídeo:
```java
private boolean isVideoPlaying () {
ActivityRecord topActivity = mDisplayContent . getTopActivity () ;
if ( topActivity != null && topActivity . packageName != null ) {
return topActivity . packageName . equals (" com . google . android .
youtube ") ;
}
return false ;
}
````

Embora funcional, essa abordagem apresenta baixa escalabilidade e forte acoplamento
a listas fixas de pacotes.


- 5.2 Abordagem Baseada na Orientação Solicitada
Uma alternativa mais alinhada ao design do AOSP é utilizar a orientação solicitada pela
aplicação. Muitos players de vídeo solicitam explicitamente orientação landscape ao
entrar em modo de tela cheia.
```java
if ( orientation == ActivityInfo . SCREEN_ORIENTATION_LANDSCAPE ||
orientation == ActivityInfo . SCREEN_ORIENTATION_SENSOR_LANDSCAPE
) {
return mDisplayRotation . getLandscapeRotation () ;
}
````

Essa abordagem reflete diretamente a intenção da aplicação, sem necessidade de inferências externas.


## 6 Gatilho para Reavaliação da Rotação
Alterações na lógica de decisão exigem que o sistema seja notificado para recalcular a
rotação. O método responsável por iniciar esse processo é:
`updateRotationUnchecked ()`
Caso a condição monitorada varie dinamicamente, é necessário forçar a atualização
por meio da chamada:
`mService . updateRotation (true , false );`

## 7 Metodologia de Investigação
A análise foi conduzida por meio de engenharia reversa guiada por logs do sistema.
- 7.1 Captura de Eventos
A captura de eventos relevantes pode ser realizada utilizando o seguinte comando:
`adb logcat -v time -s " WindowManager " " DisplayRotation "`

- 7.2 Rastreamento no Código-Fonte
A localização da classe foi feita por meio de busca direta no repositório do AOSP:
`grep -r " class ␣ DisplayRotation " frameworks / base / services / core / java /`

## 8 Conclusão e Plano de Ação
A análise confirmou que o método `rotationForOrientation()` é o ponto ideal para a
inserção de lógica personalizada relacionada à rotação de tela.
A interceptação deve ocorrer antes da aplicação da trava de rotação do usuário, permitindo comportamento diferenciado em cenários específicos, como reprodução de vídeo:
```java
if ( isVideoPlaying () ) {
int sensorRotation = mOrientationListener != null
? mOrientationListener . getProposedRotation ()
: -1;
if ( sensorRotation == Surface . ROTATION_90 ||
sensorRotation == Surface . ROTATION_270 ) {
return sensorRotation ;************
}
}
````

Conclui-se que a abordagem baseada na orientação solicitada pela aplicação apresenta maior robustez, menor acoplamento e maior aderência à arquitetura do Android
Framework.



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