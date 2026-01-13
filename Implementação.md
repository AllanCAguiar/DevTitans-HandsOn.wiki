## Equipe 1
### Mapear Fluxo de Decisão de Rotação: 

Objetivo: Localizar no código do AOSP o ponto exato onde a decisão lógica de rotacionar a tela é tomada, para entendermos as regras que governam esse comportamento.

Roteiro de Investigação:

1. Captura de Evento: Utilize o logcat enquanto força a rotação do dispositivo para capturar os logs gerados em tempo real.
2. Rastreamento (Traceability): Isole a TAG do log gerado no momento da rotação. Busque essa string exata no código fonte do AOSP para encontrar o arquivo e a linha de origem.
3. Análise de Fluxo (Reverse Engineering): A partir da linha encontrada, analise a pilha de chamadas (call stack) para trás (upstream). O objetivo é responder: Qual componente solicitou essa mudança e qual condição (sensor, configuração, app) disparou o gatilho?

### Investigação de Sinais de Mídia: 

Contexto: O AOSP não fornece nativamente um serviço centralizado que exponha o estado de playback (play/pause) de todos os aplicativos de terceiros. Para criar nosso próprio serviço de monitoramento, precisamos interceptar esse estado em nível de sistema.

Objetivo: Identificar os pontos exatos de execução no código-fonte do AOSP (function calls/hooks) que são acionados invariavelmente quando:
1. Um vídeo é iniciado (Start).
2. O playback é interrompido ou pausado (Stop/Pause).

Metodologia Sugerida:

- Logcat (Exploração Inicial): Utilize para identificar logs de sistema que coincidam com as ações de play/pause. Isso servirá como ponto de partida.
    
- Perfetto (Análise Robusta): Utilize tracing com o Perfetto para capturar a _stack trace_ completa. O objetivo é rastrear a chamada desde o app até o framework do Android para isolar a função ou método do AOSP ideal para a interceptação.

### Definir Arquitetura da Solução:

1. Serviço de Estado de Playback (Novo Componente) Devemos criar um serviço independente para gerenciar o estado global de mídia.
- Mecanismo: O serviço deve expor um BroadcastReceiver para escutar Intents.
- Integração: Os _hooks_ identificados na tarefa anterior enviarão Intents para este serviço com o novo estado (PLAYING ou NOT_PLAYING).
- Responsabilidade: Manter uma variável de estado simples que represente se há vídeo em execução.

2. Estratégia de Rotação (Onde Injetar) Em vez de reescrever a lógica de rotação no WMS, sugiro investigar e reaproveitar a implementação do Botão de Sugestão de Rotação (aquele ícone que aparece na _Navigation Bar_ quando a rotação automática está desligada e viramos o celular).

- A Lógica: Esse botão já possui o código necessário para forçar uma rotação sem alterar a configuração global do usuário.
    
3. Fluxo de Decisão (Regra de Negócio) A interceptação deve seguir esta lógica condicional:

- Se `NOT_PLAYING`: Segue o fluxo original do sistema (respeita a configuração do usuário).
- Se `PLAYING`: O sistema deve se comportar como se a "Rotação Automática" estivesse habilitada ou como se o botão de rotação tivesse sido pressionado.
    
Decisão Técnica Necessária: A equipe deve avaliar qual das duas abordagens abaixo é mais viável e segura para implementar o estado PLAYING:

- A) Ativar temporariamente a _setting_ global de rotação automática e desativar ao parar o vídeo.
- B) (Recomendado) Ler o estado do nosso serviço diretamente dentro da lógica do "Botão de Rotação" e acionar o evento de rotação programaticamente, mantendo a configuração do usuário intacta.
## Equipe 2
### Mapear Assets e Carregamento de Fontes

**Investigação de Renderização de Texto (Libminui)**

**Experimento Prático (PoC):** Para compreender a arquitetura, a equipe deve implementar uma chamada simples de desenho de texto (um "Hello World") dentro do código do modo _charger_ (animação de bateria com o celular desligado).

**O que vocês vão descobrir:** A `libminui` não utiliza fontes vetoriais (TTF/OTF) complexas. O sistema funciona via **Bitmap Fonts** (ou _Texture Atlas_).
- **O Asset:** A "fonte" é, na verdade, um único arquivo de imagem (PNG) contendo todos os caracteres dispostos em uma grade (tiles).
- **A Lógica:** A função de escrita calcula as coordenadas (X, Y) dentro dessa imagem grande para "recortar" a letra desejada e colá-la na tela.

**Tarefa:** Identificar onde esse PNG de fonte é carregado na memória e desenhar uma string customizada usando as funções nativas `gr_text`.

### Habilitar ADB no modo Charger e Equipe2- Habilitar Serviços de Relógio (RTC)

**Habilitação do ADB no Modo Charger (Moto G100 / sm8250-common)**

**Onde alterar:** A alteração deve ser feita nos scripts específicos da plataforma comuns ao dispositivo. Localizamos as definições no diretório: `device/motorola/sm8250-common/rootdir/etc`

**Arquivo Alvo Principal:** Embora existam entradas em `init.qcom.rc` e `init.target.rc`, o local semanticamente correto e mais seguro para modificar (evitando conflitos com a base da Qualcomm) é o **`init.mmi.charge_only.rc`**.

**Ação Necessária:** Dentro do bloco `on charger` deste arquivo, adicionem as instruções para levantar o serviço de debug: