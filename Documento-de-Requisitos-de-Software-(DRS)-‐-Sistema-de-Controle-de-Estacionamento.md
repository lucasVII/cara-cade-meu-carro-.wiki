1. Introdução
1.1 Objetivo: 
O objetivo deste projeto é desenvolver um sistema de controle de estacionamento para um grande shopping center urbano. 
O sistema deve automatizar a gestão de vagas e o controle de acesso, facilitar o pagamento, garantir a segurança (security e safety) e propiciar a melhor experiência possível ao usuário.
A aplicação buscará ao atendimento das distintas necessidades dos diferentes usuários-consumidores, com base no veículo que estiverem utilizando e também com base no propósito ordinário de visita ao shopping center e sua recorrência.
Com o objetivo de diferenciar as necessidades dos lojistas conforme o setor de atuação, o sistema inicialmente diferenciará os lojistas do setor de alimentação dos demais lojistas.


1.2 Escopo:
O sistema incluirá controle de entrada e saída de veículos, monitoramento de vagas,  sistema de localização de veículos no estacionamento do shopping, processamento de pagamentos,   integração com aplicativos móveis para usuários, gerenciamento de relatórios operacionais para os administradores do estacionamento, além de otimizar a experiência de diferentes tipos de clientes e de lojistas, considerando suas interações com entregas, clientes de curta permanência e movimentação de mercadorias.

1.3 Subsistema Localização de Veículos
Objetivo: Desenvolver funcionalidade de localização de veículos no estacionamento do shopping, que permita aos usuários encontrarem seus carros ou motos de maneira rápida e eficiente, utilizando um aplicativo móvel e totens interativos espalhados pelo estacionamento.
Escopo: O sistema será implementado no estacionamento do shopping e deverá suportar tanto o uso via aplicativo móvel quanto totens físicos no local. A solução buscará reduzir o tempo de busca de veículos (carros e motos) estacionados e minimizar o estresse dos clientes, proporcionando uma experiência mais conveniente. Como externalidade positiva tem-se que um maior número de usuários/clientes frequentarão o shopping center sem qualquer ampliação no número de vagas, otimizando o uso do espaço.

1.4 Mapa de Stakeholders
Internos:
Administradores do Shopping (nesse caso são os Gestores do Estacionamento)
Usuários do Estacionamento 
2.1 Motoristas de Carro
2.2 Motociclistas
2.3 Pedestres
2.4 Ciclistas
2.5 Entregadores de Aplicativo de Delivery
2.6 Motoristas de Aplicativo e Taxistas
2.7 Empresas de Transportes de Carga (entregas)
2.7.1 Empresas de Transporte de Cargas Perecíveis
2.7.2 Empresas de Transporte de Cargas Não Perecíveis
Consumidores Usuários do Shopping 
3.1 Consumidores de Serviços de Alimentação
3.2 Consumidores de Serviços Não Relacionados à Alimentação
Lojistas do Shopping 
4.1 Lojistas do Setor de Alimentação
4.2 Outros Lojistas
Equipe de Segurança
Equipe de Manutenção
Externos
Empresas Fornecedoras de Tecnologia;
Macroambiente:
Estado, especialmente as autoridades responsáveis pela regulação do trânsito, defesa do consumidor, defesa dos direitos das pessoas com deficiência, dos idosos e dos autistas;

2. Descrição Geral do Sistema
Visão Geral: O sistema de controle de estacionamento automatizado permitirá que os motoristas entrem, estacionem, paguem e saiam do estacionamento de maneira eficiente. Ele monitorará o uso de vagas, processará pagamentos eletrônicos, integrará com aplicativos móveis e fornecerá relatórios detalhados para os administradores do estacionamento e permitirá que os usuários registrem a localização de seus carros quando estacionarem e, posteriormente, recuperem essa informação através de um aplicativo ou de totens interativos no local.


2.1 Principais Funcionalidades:
Controle de Acesso Automatizado: Monitoramento de entrada e saída de veículos através de câmeras de reconhecimento de placas e cancelas automáticas.
Monitoramento de Vagas: Sensores e câmeras que detectam vagas livres e ocupadas, exibindo em tempo real as informações para os usuários via painéis e aplicativo móvel.
Pagamento Eletrônico: Integração com múltiplas formas de pagamento, incluindo cartões de crédito, débito, pagamentos via aplicativo e validação de estacionamento por lojistas.
Aplicação com Interface para Usuários-Consumidores: Oferece funcionalidades como localização de vagas, reserva antecipada, pagamento eletrônico, auxílio na localização de veículos e acesso a relatórios de uso.
Relatórios Operacionais: Para os administradores do estacionamento, o sistema fornecerá relatórios detalhados sobre ocupação de vagas, fluxo de veículos, receita gerada e padrões de uso.
2.2 O Sistema será composto por:
Aplicativo móvel – Interface Administradores: Relatórios Operacionais e Coletas de Dados
Aplicativo Móvel – Interface Usuário-Consumidor: Onde o usuário poderá registrar a localização do veículo (carro ou moto), consultar a vaga e receber instruções para encontrar o veículo, orientando-se a partir dos mapas interativos.
Dispositivos IoT – Para automação do registro de localização do veículo;
Totens interativos - Disponíveis em pontos estratégicos do estacionamento, permitindo que o usuário localize o veículo informando sua placa ou outro identificador.

3. Requisitos Funcionais
Controle de Acesso
O sistema deve permitir a entrada e saída de veículos de forma automatizada, utilizando câmeras de reconhecimento de placas e cancelas automáticas.
O sistema deve registrar o horário de entrada e saída de cada veículo para cálculo de tarifas e controle de ocupação.

Monitoramento de Vagas de Usuários-Consumidores
O sistema deve monitorar as vagas disponíveis em tempo real, utilizando sensores de vagas ou câmeras.
As informações sobre vagas livres devem ser exibidas em painéis digitais nas entradas do estacionamento e através do aplicativo.
O sistema deve oferecer a possibilidade de reservar vagas antecipadamente via aplicativo, quando houver demanda por vagas exclusivas.

Notificação de Vagas Livres: 
O sistema deve indicar em tempo real as vagas livres em cada seção do estacionamento, tanto no aplicativo quanto nos totens.

Registro Automático da Vaga:
O sistema deve ser capaz de registrar automaticamente a localização do veículo (via escaneamento de QR code, NFC ou placa) quando o usuário estacionar.
O aplicativo móvel deve permitir que o usuário faça o registro manual da vaga caso a leitura automática não esteja disponível.
O usuário deve ser capaz de visualizar a localização do veículo em um mapa do estacionamento pelo aplicativo.
O sistema deve oferecer instruções visuais e de áudio para guiar o usuário até o veículo.
Consulta de Vagas via Totens:
O sistema deve permitir que o usuário insira o número da placa ou um identificador no totem interativo para localizar o veículo.
O totem deve exibir um mapa com a localização do veículo e fornecer direções para encontrá-lo.
Mapas Interativos com Direção por Áudio:
O sistema deve gerar um mapa com a rota desde a posição atual do usuário até o veículo.
O sistema deve oferecer a opção de guias por áudio, com instruções passo a passo para o usuário.

Monitoramento de  Vagas de Clientes-Consumidores de Curta Permanência (takeaway e/ou horário de almoço), com vista a coleta de dados para permitir tomada de decisão a respeito da manutenção ou não dessa estratégia de negócio – vagas exclusivas para retirada de pedidos de alimentação

Monitoramento de Fluxo de Entregadores (delivery), com vagas dedicadas, próximas às áreas de alimentação e com fácil acesso para retirada de pedidos, com vista a coleta de dados para potencial alteração do fluxo e/ou espaços dedicados, por exemplo;

Monitoramento do Uso das Áreas de Estacionamento para Carga e Descarga de Mercadorias:
Para atender tanto os lojistas do setor de alimentação quanto os outros lojistas, o sistema deve garantir a organização das áreas de carga e descarga, diferenciando entre:
Lojistas do setor de alimentação: Requerem áreas com maior frequência de entregas e rapidez no acesso, devido à natureza perecível das mercadorias.
Outros lojistas: Precisam de áreas de carga e descarga para mercadorias não perecíveis, com menor urgência e geralmente em períodos específicos do dia.

Pagamento Eletrônico
O sistema deve suportar diferentes formas de pagamento, incluindo:
Cartões de crédito e débito
Pix
Pagamento via aplicativos móveis (integração com carteiras digitais)
Validação de estacionamento por lojistas (para clientes que realizam compras ou frequentam restaurantes).
O sistema deve calcular automaticamente as tarifas com base no tempo de permanência e aplicar descontos quando necessário.
O sistema deve enviar recibos digitais para os motoristas via aplicativo ou e-mail após o pagamento.
Aplicativo Móvel para Usuários
O aplicativo deve permitir que os usuários:
Localizem vagas livres em tempo real
Façam pagamento do estacionamento diretamente pelo app
Recebam notificações sobre o status da vaga, tempo restante e histórico de uso.
O aplicativo deve permitir a reserva de vagas antecipadamente, especialmente em horários de pico ou para áreas premium do estacionamento.
O aplicativo deve fornecer suporte a navegação interna, guiando o usuário até a vaga disponível mais próxima.
Segurança
O sistema deve integrar câmeras de segurança com monitoramento 24 horas das entradas, saídas e áreas de estacionamento.
Deve haver suporte para alertas automáticos em caso de comportamentos suspeitos ou emergências no estacionamento, enviando notificações para a equipe de segurança.
Relatórios Operacionais
O sistema deve gerar relatórios de ocupação, indicando os horários de pico, as áreas mais utilizadas e a receita gerada.
O sistema deve permitir o acesso administrativo para monitoramento em tempo real, incluindo notificações sobre problemas técnicos, ocupação excessiva ou falhas no sistema de pagamento.
Deve ser possível gerar relatórios personalizados de acordo com a demanda dos administradores do estacionamento, como relatórios financeiros, padrões de uso e frequência de veículos.

4. Requisitos Não Funcionais
Desempenho
O sistema deve processar a entrada e saída de veículos em menos de 5 segundos por operação.
O aplicativo deve exibir o status de vagas disponíveis em tempo real, com atualizações de menos de 1 segundo de latência.
O tempo de resposta do sistema, ao consultar a localização do veículo, não deve exceder 2 segundos.
O sistema de mapas deve ser atualizado em tempo real à medida que o usuário se movimenta pelo estacionamento.
Usabilidade
A interface do aplicativo e dos totens de pagamento deve ser intuitiva e fácil de usar, garantindo que usuários de todas as idades possam interagir com o sistema sem dificuldades.
A sinalização das vagas disponíveis deve ser clara, com indicadores visuais como luzes coloridas (verde para vagas livres, vermelho para ocupadas).
O aplicativo e os totens devem ser fáceis de usar, com uma interface intuitiva que permita a localização do veículo em menos de 3 passos.
A interface deve estar disponível nos idiomas português, inglês e espanhol.
A interface deve estar claramente dividida em áreas de carros, áreas de motos e áreas para entregadores de serviço de delivery, áreas clientes de curta permanência e áreas para carga/descarga;
Segurança
O sistema deve garantir a proteção dos dados dos usuários, utilizando criptografia para informações de pagamento e dados pessoais.
O sistema deve cumprir todas as regulamentações locais e internacionais de proteção de dados (LGPD, GDPR).
O sistema deve garantir que as informações sobre a localização do veículo sejam acessadas apenas pelo proprietário do veículo ou pelo responsável autorizado.
O aplicativo deve usar autenticação por senha ou biometria (impressão digital ou reconhecimento facial).
Escalabilidade
O sistema deve ser capaz de gerenciar até 10.000 veículos simultaneamente sem degradação de desempenho.
O sistema deve ser escalável para integração futura com novos métodos de pagamento ou novas funcionalidades (por exemplo, suporte para veículos elétricos e carregamento).
Confiabilidade
O sistema deve ter disponibilidade de 99,9%, com suporte a backups e failover automático em caso de falhas no sistema.
Compatibilidade
O aplicativo deve ser compatível com dispositivos Android e iOS.
O sistema deve funcionar em ambientes com diferentes tipos de rede (Wi-Fi, 4G, 5G).

5. Casos de Uso
Caso de Uso 1: Entrada Automática
Ator: Motorista
Descrição: O motorista chega ao estacionamento e a câmera de reconhecimento de placas identifica o veículo. A cancela abre automaticamente, e o horário de entrada é registrado.
Fluxo principal:
O motorista aproxima o veículo da entrada do estacionamento.
A câmera de reconhecimento de placas identifica o veículo.
A cancela é liberada e o horário de entrada é registrado no sistema.
Caso de Uso 2: Pagamento via Aplicativo
Ator: Motorista
Descrição: O motorista deseja pagar pelo estacionamento via aplicativo móvel antes de sair.
Fluxo principal:
O motorista acessa o aplicativo móvel e consulta o tempo de permanência.
O aplicativo exibe o valor a ser pago.
O motorista realiza o pagamento via cartão de crédito/débito ou carteira digital.
O sistema confirma o pagamento e registra a transação.
Caso de Uso 3: Localização de Vagas Livres
Ator: Motorista
Descrição: O motorista entra no estacionamento e deseja encontrar uma vaga livre.
Fluxo principal:
O motorista acessa o aplicativo ou consulta os painéis de sinalização.
O sistema exibe as vagas livres mais próximas.
O motorista segue as instruções até a vaga disponível.
Caso de Uso 4: Registro de Vaga no Aplicativo
Ator: Usuário/Motorista
Descrição: O usuário entra no estacionamento, e o sistema identifica automaticamente a vaga ocupada (via QR code, NFC ou placa). O usuário pode visualizar o registro da vaga no aplicativo.
Fluxo principal:
O usuário estaciona o carro e utiliza o aplicativo para registrar a vaga.
O aplicativo reconhece automaticamente a localização do veículo.
O sistema armazena a informação da vaga.
Caso de Uso 5: Localização do Veículo pelo Totem
Ator: Usuário/Motorista
Descrição: O usuário esqueceu onde estacionou o carro e utiliza um totem interativo no estacionamento. Ele insere a placa do carro, e o totem mostra um mapa com a localização do veículo.
Fluxo principal:
O usuário acessa o totem e digita a placa do veículo.
O totem exibe a localização exata do veículo em um mapa.
O usuário recebe direções até o carro.

6. Critérios de Aceitação
O sistema deve ser capaz de processar a entrada e saída de veículos em menos de 5 segundos.
O aplicativo deve mostrar as vagas livres em tempo real, com atualizações em menos de 1 segundo.
O pagamento via aplicativo deve ser concluído em menos de 2 minutos.
O sistema deve ser capaz de gerar relatórios operacionais automaticamente ao final de cada dia.
O sistema deve ser capaz de localizar qualquer veículo no estacionamento em menos de 3 segundos
O sistema deve fornecer suporte para áreas de estacionamento dedicadas aos consumidores de serviços relacionados à alimentação, entregadores de delivery, e clientes de curta permanência, além das áreas gerais de carros e motos.