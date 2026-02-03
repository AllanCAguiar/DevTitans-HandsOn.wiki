Implementação de Terceiro Modo de Rotação no
Android (AOSP)

1 Resumo
Este projeto propõe e implementa um terceiro modo de rotação de tela no Android
(AOSP), além dos modos tradicionais de auto-rotação e rotação travada. O novo modo
permite forçar a orientação em paisagem, mantendo o sensor ativo para alternar entre 90°
e 270°, mas bloqueando qualquer rotação em retrato.

2 Objetivo
Adicionar um modo adicional de rotação que:
• Não permita orientação retrato (0° e 180°);
• Permita alternância livre entre paisagem normal e invertida;
• Seja integrado à interface do sistema via Quick Settings;
• Seja persistente entre reinicializações.

3 Arquitetura da Solução
A implementação foi dividida em duas camadas principais:
3.1 Frontend (SystemUI)
Responsável pela interação com o usuário.
• Modificação do RotationLockTile;
• Implementação de um botão de três estados (Auto, Retrato, Paisagem);
• Armazenamento do estado no sistema via Settings.System;
• Atualização dinâmica de ícones e rótulos.

3.2 Backend (Framework / WindowManager)
Responsável pela lógica real de rotação.
• Leitura do estado customizado (custom_rotation_mode);
• Integração no DisplayRotation;
• Manutenção do sensor ativo no modo paisagem;
• Interceptação da rotação calculada para bloquear retrato.

4 Modos de Operação
Modo 0 – Auto Rotação automática padrão do Android.
Modo 1 – Retrato Rotação travada em retrato.
Modo 2 – Paisagem Rotação forçada em paisagem com sensor ativo.

5 Principais Modificações
• Criação da chave custom_rotation_mode em Settings.System;
• Alteração do método handleClick para ciclo de estados;
• Customização do método handleUpdateState;
• Ajustes em updateSettings para controle do acelerômetro;
• Interceptação da rotação em updateRotationUnchecked.

6 Resultados
O sistema passa a oferecer um terceiro modo de rotação totalmente funcional, integrado ao
AOSP, respeitando boas práticas de concorrência, persistência e arquitetura do Android
Framework.

7 Conclusão
A solução demonstra que é possível estender funcionalidades nativas do Android de forma
segura e modular, combinando alterações no SystemUI e no WindowManager para criar
novos comportamentos de sistema sem quebrar o fluxo padrão do AOSP.