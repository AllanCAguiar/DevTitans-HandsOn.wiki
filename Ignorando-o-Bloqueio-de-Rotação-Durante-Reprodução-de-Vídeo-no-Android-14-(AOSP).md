Ignorando o Bloqueio de Rotação Durante
Reprodução de Vídeo no Android 14 (AOSP)

Ambiente: devtitans_kraken

3 de fevereiro de 2026

1 Objetivo

O objetivo desta modificação é permitir que, mesmo com a rotação de tela bloqueada pelo
usuário, o Android 14 ignore essa restrição quando um vídeo estiver em reprodução ativa,
delegando a decisão de orientação ao sensor de gravidade.
Essa funcionalidade é implementada diretamente no System Server, mais especificamente
no componente responsável pela política de rotação de tela: DisplayRotation.

2 Onde a Lógica de Rotação Vive
O arquivo principal que controla a rotação no Android 14 é:
frameworks/base/services/core/java/com/android/server/wm/DisplayRotation.java
É neste arquivo que a decisão final de orientação da tela é tomada.

3 Detecção de Vídeo em Execução
A forma mais confiável de detectar reprodução de mídia em nível de sistema é utilizando
o MediaSessionManager. Opcionalmente, o AudioManager pode ser usado como mecanismo
de fallback.
3.1 Imports Necessários
import android.media.AudioManager;
import android.media.AudioPlaybackConfiguration;
import android.media.session.MediaSessionManager;
import android.media.session.MediaController;
import android.media.PlaybackState;
import android.app.ActivityTaskManager;
import java.util.List;

4 Motor de Decisão Contextual
O método abaixo combina três sinais:
• Aplicativo em primeiro plano
• Sessões ativas de mídia
• Reprodução ativa de áudio/vídeo

private boolean isUserWatchingVideo() {
try {
var tasks = ActivityTaskManager.getService().getTasks(1);
if (tasks.isEmpty()) return false;
String topPackageName =
tasks.get(0).topActivity.getPackageName();
MediaSessionManager mediaSessionManager =
mContext.getSystemService(MediaSessionManager.class);
if (mediaSessionManager != null) {
List<MediaController> controllers =
mediaSessionManager.getActiveSessions(null);
for (MediaController controller : controllers) {
if (controller.getPackageName().equals(topPackageName)) {
PlaybackState state = controller.getPlaybackState();
if (state != null &&
state.getState() == PlaybackState.STATE_PLAYING) {
return true;
}
}
}
}
AudioManager audioManager =
mContext.getSystemService(AudioManager.class);
if (audioManager != null) {
List<AudioPlaybackConfiguration> configs =
audioManager.getActivePlaybackConfigurations();
for (AudioPlaybackConfiguration config : configs) {
if (config.isActive() &&
config.getAudioAttributes().getUsage() ==
android.media.AudioAttributes.USAGE_MEDIA) {
return true;
}
}
}
} catch (Exception e) {
// Evita crash no SystemServer
}
return false;
}

5 Modificação da Lógica de Rotação
No método:

rotationForOrientation(int orientation, int lastRotation)
localize o bloco que trata o modo USER_ROTATION_LOCKED e aplique a customização:
if (mUserRotationMode ==
WindowManagerPolicy.USER_ROTATION_LOCKED) {
if (isUserWatchingVideo()) {
int sensorRotation =
mOrientationListener.getProposedRotation();
if (sensorRotation >= 0) {
return sensorRotation;
}
}
return mUserRotation;
}

6 Por Que Essa Solução Funciona
• Precisão contextual: evita falsos positivos como áudio em segundo plano
• Transparência: ao parar o vídeo, o bloqueio volta a ser respeitado
• Intuição do usuário: o comportamento parece natural e inteligente

7 Compilação no Ambiente devtitans_kraken
7.1 Preparação
source build/envsetup.sh
lunch devtitans_kraken-eng
7.2 Build do System Server
m services

7.3 Instalação
adb push out/target/product/devtitans_kraken/system/framework/services.jar \
/system/framework/
adb shell stop
adb shell start

8 Validação
• Desative a rotação automática
• Abra um vídeo (YouTube, Netflix, Chrome)
• Gire o dispositivo → a tela deve rotacionar
• Volte para a Home → rotação permanece travada

9 Conclusão
Essa abordagem mantém o comportamento padrão do Android intacto, mas adiciona
inteligência contextual à política de rotação, oferecendo uma experiência premium sem a
necessidade de mudanças em aplicativos ou permissões adicionais.
