# Atualizações

## Versão 0.9 OS
- Atualização de pacote da ST
- Mais configurações no _header_ de "defines"
- Inicialização:
  - Carregamento do _hardware_ das saídas
  - Seleção de frequências e períodos de dados trocada para função ao invés de macro
- CAN:
  - Removido envio de dados para reformulação futura
- Entradas:
  - Leituras feitas por _polling_
  - Adicionado processamento para entradas analógicas
- Leituras:
  - Processamento de canais locais na Thread de leituras
  - Filtragem digital IIR de sinais analógicos
  - Conversão ocorre junto com filtragem e processamento de fusíveis
- Processamento:
  - Canais por CAN movidos para a Thread de recepção
  - Liberação trocada de Queue para Semaphore
  - Detecção de borda de funções trocada para função ao invés de macro
  - Adicionadas funções de adição e subtração
  - Alterações no processamento de funções
  - Correções nas funções "Pulse" e "Blink"

## Versão 0.8 OS
- Arquivo de "defines" para informações do hardware do módulo específico, basta alterá-los para usar o código em outro
- Saídas:
  - Removida ataulização do buffer de envio de dados na Thread das saídas

## Versão 0.7 OS
- Saídas:
  - Ativação separada entre saídas normais e saídas PWM
  - Uso de ponteiros para relação com estruturas dos fusíveis

## Versão 0.6 OS
- _Firmware_ compilado e com correções de erros e _warnings_

## Versão 0.5 OS
- Saídas:
  - Alterações no processamento da divisão entre saídas normais e PWM
- PWM:
  - Readicionado projeto de _soft start_
- Processamento:
  - Mudanças na função de Pulso
  - Adicionada função de Contador
- Leituras:
  - Correção nos pinos seletores dos canais analógicos

## Versão 0.4 OS
- Processamento:
  - Adicionado processamento do Delay de funções e entradas
  - Aprimorado processamento dos fusíveis
  - Adicionados vários tipos de funções de processamento

## Versão 0.3 OS
- Processamento:
  - Alterações nos canais internos
  - Entradas com Delay opcional para ativação

## Versão 0.2 OS
- CAN:
  - Uso de Mutex para acesso ao buffer de dados internos
  - Uma Thread para cada mensagem ou frequência específica
- Processamento:
  - Thread para processamento de dados lidos internamente e recebidos por CAN
  - _Cast_ com suporte a int8_t, uin8_t, int16_t e uint16_t

## Versão 0.1 OS
- Migração do _bare metal_ para FreeRTOS
- Incialização:
  - Uso de uma Thread para gerar os componentes necessários (Threads, Semaphores, Queues...)
  - Removida configuração em _firmware_ anterior
  - Removido carregamento de dados da EEPROM temporariamente
- CAN:
  - Threads separadas de recepção e envio de dados
  - Processamento de dados de posição fixa ou variável nos _frames_ recebidos
  - _Timeout_ para os dados recebidos
- Saídas:
  - Projeto de funções de Pulso e Pisca
  - Thread dedicado que é destravado por Queue
- PWM:
  - Removido projeto de _soft start_
- Fusíveis:
  - Uso de timers virtuais para tempo
  - Opção de tentar fechar novamente

## Versão 1.1
- Última configuração utilizada no E19
- Inicialização:
- CAN:
  - Mensagens desabilitadas devido a problemas com identificações e leituras
  - Configuração de filtros descomentada
- Saídas:
  - Adicionada variável na estrutura indicando se a saída está habilitada
- PWM:
  - Projeto de _soft start_
  - Uso de alocação dinâmica para buffer do _soft start_
- Leituras:
  - Removida conversão de valores analógicos


## Versão 1.0
- Firmware portado para uso somente do STM32F446ZET6
- Iniciaização:
  - Removido arquivos _source_ e _header_ exclusivos da EEPROM
  - Inicialização de nível dos pinos definida
  - Nova configuração em _firmware_ para ser usada no E19
- CAN:
  - Configuração de filtro comentada
  - Processamento de dados recebidos removido
- Saídas:
  - Removido suporte ao expansor PCB8574
  - Adicionada variável na estrutura indicando o tipo de saída
- PWM:
  - Estrutura do mapa e o próprio mapa alocados dinamicamente
- Leituras:
  - Adicionado comparações para acionar os fusíveis de acordo com a corrente (não funcionando corretamente)

## Versão 0.7
- Atualizações dos pacotes da ST
- Variáveis globais declaradas em um arquivo _souce_
- PWM:
  - Processamento de condições recebe função separada

## Versão 0.6
- Inicialização:
  - ADC corrigido
  - Timers dos PWM iniciados somente se a saída estiver habilitada

## Versão 0.5
- Inicialização:
  - Primeira configuração por _firmware_ para testes
- Entradas:
  - Correção de borda da interrupção
- PWM:
  - Correção nos passos do controle do mapa

## Versão 0.4
- Inicialização:
  - Alocação dinâmica do buffer da EEPROM
  - Comentado carregamento e escrita de mapa de PWM
- USB:
  - Aualização na escrita e envio de configuração na EEPROM
- Leituras:
  - Reduzida a frequência do timer

## Versão 0.3
- CAN:
  - Correção no envio de mensagens
- USB:
  - Uso de CRC para envio e recepção de configurações
  - Projeto de envio e recepção de configurações

## Versão 0.2
- Inicialização:
  - Projeto para inicialização dos parâmetros de funcionamento usando EEPROM (não finalizado)
- CAN:
  - Mudanças no envio de dados
- USB:
  - Intenção de uso de CRC
  - Projeto de recepção de configurações novas dos parãmetros de funcionamento
  - Projeto de envio de dados internos

## Versão 0.1
- CAN:
  - Chamada de envio de dados na função main
  - Configuração básica de recepção de dados
- EEPROM:
  - Implementadas funções de leitura e escrita para AT24Cxx
- Saídas:
  - Condições de acionamento passadas para macro
  - Projeto de implemento de fusíveis virtuais
- PWM:
  - Uso de timers individuais, permitindo diferentes frequências para as saídas
  - Funções de interpolação definidas como static
- Leituras:
  - Alterado do Timer 4 para o 7
  - Conversão passada para macro

## Versão 0.0
- Projeto criado
- Parâmetros:
  - Uso do STM32F446RET6
  - C _bare metal_
- CAN:
  - Envio de dados separados por frequência desejada
- Inputs:
  - Leitura por interrupções
  - Armazenamento em variável _uint16_t
- Outputs:
  - Uso de expansor PCF8574 para metade das saídas
  - Operações "AND" com as entradas habilidas e comparação com o estado desejado para definir quais saídas devem ser ativadas
- PWM:
  - Inicialização dos eixos do mapa matricial por interpolação
  - Interpolação por mapa matricial emplementado
  - Somente funciona por valores pré definidos de _duty cycle_ por enquanto (ativação igual das outras saídas)
- Leituras:
  - Leitura e conversão de sianais analógicos