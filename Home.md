
# Introdução
- [Descrição Geral do Projeto](./Descrição-Geral-do-Projeto)

Este projeto tem como objetivo desenvolver uma distribuição Linux personalizada para ser executada em uma placa Raspberry Pi, configurada para iniciar automaticamente uma aplicação específica durante o boot. Além disso, a aplicação será projetada para comunicar-se com outro projeto que utiliza a placa ESP32. O foco do projeto está na personalização do sistema operacional, na automação da aplicação e na integração eficiente entre a Raspberry Pi e o ESP32.

- [Escopo do Projeto](./Escopo-do-Projeto)

1. Desenvolvimento e configuração de uma distribuição Linux personalizada.

2. Automação do processo de boot para iniciar uma aplicação específica.

3. Desenvolvimento da comunicação entre a aplicação na Raspberry Pi e o ESP32.

4. Documentação dos passos e recursos utilizados para a criação e configuração da distribuição.

5. Testes de desempenho e funcionalidade da aplicação no ambiente Raspberry Pi.

# Descritivo Funcional
- [Requisitos Funcionais](./Requisitos-Funcionais)

1.  O sistema deve permitir a criação de uma distribuição Linux personalizada para a Raspberry Pi.

2.  A distribuição deve ser capaz de iniciar automaticamente uma aplicação específica durante o boot.

3.  A aplicação deve ser capaz de se comunicar com um dispositivo ESP32.

4.  A comunicação entre a Raspberry Pi e o ESP32 deve ser eficiente e confiável.

- [Requisitos Não Funcionais](./Requisitos-Não-Funcionais)

1.  O sistema deve responder a todas as solicitações em menos de 2 segundos.

2.  O sistema deve ser acessível através de navegadores modernos.

3.  O sistema deve ser seguro e proteger os dados do usuário contra acesso não autorizado.

4. A comunicação entre a Raspberry Pi e o ESP32 deve ser criptografada para garantir a segurança dos dados transmitidos.

# Arquitetura do Sistema
- [Descrição dos Módulos](./Descrição-dos-Módulos)

Módulo de Comunicação: Gerencia a comunicação entre o Raspberry PI e o ESP32

Módulo de GPIO: Gerencia as entradas e saídas dos pinos do Raspberry

Módulo de Armazenamento: Gerencia o acesso a uso da memória, salvando informações pertinentes a aplicação

Módulo de Boot: Gerencia a inicialização do Raspberry juntamente com a inicialização da aplicação

# Módulos
- [Módulo de Comunicação](./Módulo-de-Autenticação)

Este módulo gerencia a comunicação entre o Raspberry e o ESP32

Funcionalidades:
  
     * Estabelece a comunicação
  
     * Envia dados ao ESP32

     * Gerencia erros de comunicação

Tecnologia

     * Protocolo comunicação UART

     * Biblioteca Serial em Python

- [Módulo de GPIO](./Módulo-de-Gerenciamento-de-Tarefas)

Este módulo gerencia as entradas e saídas dos pinos GPIO da Raspberry Pi, permitindo a interação com saída de pinos e pinos de comunicação RX e TX.

Funcionalidades:

     * Escrita em pinos de saída
  
     * Configuração de pino GPIO

     * Manipular pinos TX e RX

Tecnologia

     * RPi.GPIO em python

- [Módulo de BOOT](./Módulo-de-Relatórios)

Este módulo gerencia a inicialização do sistema operacional do Raspberry Pi e garante que a aplicação específica seja iniciada automaticamente durante o boot.

Funcionalidades:

     * Configuração do bootloader
  
     * Inicialização automática da aplicação

     * Gerencia de scripts de inicialização

Tecnologia

     * Bash scripts

- [Módulo de Armazenamento](./Módulo-de-Armazenamento)

Este módulo gerencia o acesso e uso da memória, salvando informações pertinentes à aplicação.
Funcionalidades:

     * Escrita e leitura na memória
  
     * Armazenamento do sistema operacional 

     * Armazenamento de informação pertinentes a aplicação

Tecnologia

     * Sistema de arquivos Linux

     * Biblioteca os em Python

# Aplicação
- [Descrição Aplicação](./Descrição-Aplicação)

A aplicação desenvolvida para este projeto tem como objetivo controlar três LEDs conectados a uma placa Raspberry Pi. Os LEDs piscam alternadamente em um intervalo de 4 segundos, e a aplicação deve comunicar ao ESP32 qual LED está aceso em um dado momento. Além disso, a aplicação possui um sistema de persistência de estado, garantindo que, em caso de reinicialização do sistema, o estado atual dos LEDs seja restaurado, permitindo que o ciclo de piscar continue de onde parou.
