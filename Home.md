DOCUMENTO DE REQUISITOS DE SOFTWARE - DRS

Introdução 
1.1 Objetivo: O objetivo deste projeto é desenvolver um sistema de controle de estacionamento para um grande shopping center urbano. O sistema deve automatizar a gestão de vagas e o controle de acesso, facilitar o pagamento, garantir a segurança (security e safety) e propiciar a melhor experiência possível ao usuário. A aplicação buscará ao atendimento das distintas necessidades dos diferentes usuários-consumidores, com base no veículo que estiverem utilizando e também com base no propósito ordinário de visita ao shopping center e sua recorrência. Com o objetivo de diferenciar as necessidades dos lojistas conforme o setor de atuação, o sistema inicialmente diferenciará os lojistas do setor de alimentação dos demais lojistas.

1.2 Escopo: O sistema incluirá controle de entrada e saída de veículos, monitoramento de vagas, sistema de localização de veículos no estacionamento do shopping, processamento de pagamentos, integração com aplicativos móveis para usuários, gerenciamento de relatórios operacionais para os administradores do estacionamento, além de otimizar a experiência de diferentes tipos de clientes e de lojistas, considerando suas interações com entregas, clientes de curta permanência e movimentação de mercadorias.

1.3 Subsistema Localização de Veículos Objetivo: Desenvolver funcionalidade de localização de veículos no estacionamento do shopping, que permita aos usuários encontrarem seus carros ou motos de maneira rápida e eficiente, utilizando um aplicativo móvel e totens interativos espalhados pelo estacionamento. Escopo: O sistema será implementado no estacionamento do shopping e deverá suportar tanto o uso via aplicativo móvel quanto totens físicos no local. A solução buscará reduzir o tempo de busca de veículos (carros e motos) estacionados e minimizar o estresse dos clientes, proporcionando uma experiência mais conveniente. Como externalidade positiva tem-se que um maior número de usuários/clientes frequentarão o shopping center sem qualquer ampliação no número de vagas, otimizando o uso do espaço.

2. Mapa de Stakeholders 
Internos: Administradores do Shopping (nesse caso são os Gestores do Estacionamento) 
2.1 Usuários do Estacionamento 
2.1.1 Motoristas de Carro 
2.1.2 Motociclistas 
2.1.3 Ciclistas
2.1.4 Entregadores de Aplicativo de Delivery 
2.1.5 Motoristas de Aplicativo e Taxistas 
2.1.6 Empresas de Transportes de Carga (entregas) 
2.1.6.1 Empresas de Transporte de Cargas Perecíveis 
2.1.6.2 Empresas de Transporte de Cargas Não Perecíveis Consumidores Usuários do Shopping 
2.2. Consumidores
2.2.1 Consumidores de Serviços de Alimentação
2.2.2 Consumidores de Serviços Não Relacionados à Alimentação Lojistas do Shopping
2.3 Lojistas 
2.3.1 Lojistas do Setor de Alimentação 
2.3.2 Outros Lojistas 
2.4 Equipe de Segurança 
2.5 Equipe de Manutenção 
Externos:
2.6 Empresas Fornecedoras de Tecnologia;
Macroambiente: 
2.7 Estado, especialmente as autoridades responsáveis pela regulação do trânsito, defesa do consumidor, defesa dos direitos das pessoas com deficiência, dos idosos e dos autistas;

2.8 O porquê da distinção dos Stakeholders nos subitens e consequentemente dos questionários a eles dirigidos

Perguntas pensadas para os Stakeholders por mim adicionados por distinção entre espécies dentro de um gênero.

A origem e motivação da inclusão desses stakeholders em particular decorre do fato de meu pai ter tido restaurante no centro de Passo Fundo por bastante tempo e do fato de eu costumar esquecer onde havia estacionado o carro nos estacionamentos dos shoppings em Porto Alegre.

Distinção entre Stakeholders Lojistas do Setor de Alimentação e Outros Lojistas:

LOJISTAS DO SETOR DE ALIMENTAÇÃO: Picos de Movimento em certos horários do dia, em certos dias da semana e especialmente em certas datas festivas. Necessidade de não perder clientes nesses momentos tendo em vista que o lucro no setor de alimentação costuma estar muito próximo do faturamento em buffets por quilo, livre e fast-foods.

Vagas de Estacionamento para clientes/consumidores -> Necessidade de Vagas de Curta Duração no horário convencional de almoço. A fidelização dos consumidores envolve não apenas a qualidade do serviço do estabelecimento, mas, também, a comodidade relacionada ao serviço de estacionamento do shopping, devendo-se avaliar junto aos demais stakeholders opções mercadológicas como gratuidade do estacionamento de curta duração no horário do almoço e também opções de facilitação do uso do serviço (atratividade para o consumidor).

Peculiaridade do Serviço de Delivery e Takeaway.

Distinção para fluxo de entrega de mercadorias, visto que trabalham com insumos perecíveis, os quais demandam maior fluxo de entregas de tamanho menor. A isso soma-se o reduzidíssimo espaço disponível dentro do estabelecimento situado dentro do shopping para armazenamento de congelados, resfriados e principalmente produtos in natura.

A CONSEQUÊNCIA LÓGICA DA DISTINÇÃO ACIMA É DISTINGUIR TAMBÉM O USUÁRIO/CONSUMIDOR REGULAR DOS SERVIÇOS DE ALIMENTAÇÃO DE UM SHOPPING

Por fim, simulei duas respostas de consumidores, ambas sendo problemas que me incomodam não apenas em shoppings como em qualquer estacionamento grande parecendo lotado e outro que incomodavam quando residia em Porto Alegre e frequentava os shopping centers de lá.

2.9 Questionários
2.9.1 para Lojistas do Setor de Alimentação

Objetivo: Compreender as necessidades específicas em termos de vagas, fluxo de clientes e entregas.

FUNCIONAMENTO GERAL Qual o horário de maior movimento no seu estabelecimento? Existem clientes que comparecem mais de um dia da semana no mesmo horário? Saberia estimar um percentual? Você oferece serviços de retirada rápida (takeaway) ou delivery? Saberia estimar quanto isso representa do total de clientes diários? O período de maior fluxo nos serviços de takeaway e/ou delivery coincidem com o de maior movimento presencial? Sim? Não? Qual seria?

CLIENTES O shopping oferece gratuidade em determinado horário do dia, como no horário comercial de almoço? Sim? Está satisfeito? Atende às necessidades do seu negócio? Não? Os clientes, especialmente os clientes recorrentes externos ao shopping (funcionários de escritórios e profissionais liberais), já relataram algum incômodo com o valor da tarifa?
Parece a você que isso encarece o seu produto pela perspectiva do cliente? Você é favorável a gratuidade durante o horário de almoço? Ou a validação do estacionamento para consumos acima de determinado valor? Sabe que isso pode impactar no valor global dos aluguéis da sede do estabelecimento, certo? O shopping utiliza algum app ou cartão pré-pago como forma de otimizar o tempo do cliente?

CLIENTES DE TAKEAWAY/DELIVERY Existe uma necessidade específica de vagas para retirada rápida (takeaway) em seu restaurante? Se sim, quantas seriam suficientes? Seus clientes de takeaway enfrentam dificuldades para encontrar vagas? Você acha que seria útil ter um sistema de reserva ou sinalização de vagas exclusivas para retirada rápida? Entregadores de aplicativos enfrentam dificuldades ao acessar o estacionamento? Quais?

FORNECEDORES Com que frequência você recebe entrega de fornecedores de produtos perecíveis? Há alguma organização interna nos regulamentos do shopping que defina os horários permitidos e/ou prioritários para as entregas? Não? As operações correm risco de atraso por deficiência na prioritização dos serviços de entregas de perecíveis em certos horário do dia? Em quais? Possui alguma sugestão para melhoria desse fluxo?

2.9.2
Questionário para Consumidores de Serviços do Setor de Alimentação

Objetivo: Compreender a experiência do consumidor no estacionamento ao acessar restaurantes, lanchonetes e serviços de alimentação, incluindo as necessidades de conveniência, tempo de permanência e pagamento.

Você costuma usar o estacionamento do shopping quando vai a um restaurante ou lanchonete? Com que frequência? Normalmente você a passeio ou para refeições cotidianas regulares? Normalmente você vai com a finalidade de almoçar, jantar, café/lanche, retirada de pedido? Costuma usar entrega de serviços de aplicativos? Qual o grau de satisfação com o tempo de entrega? Você enfrenta dificuldades para encontrar vagas próximas à área de alimentação? Se sim, quais? Qual é o tempo médio que você costuma permanecer no estacionamento para usar os serviços de alimentação?

Como você costuma pagar pelo estacionamento (cartão de crédito/débito, dinheiro, aplicativo)? Está satisfeito com as soluções disponibilizadas? Sim, não, por quê? Filas em totens, filas no guichê, aplicativo pouco funcional...? Tem alguma sugestão de melhoria?

Quando você vai exclusivamente ou preponderantemente com a finalidade de fazer uma refeição, cocê acha que o valor cobrado pelo estacionamento é justo em relação ao tempo que você passa no shopping? Acha que um desconto no estacionamento ou validação gratuita seria interessante caso você consumisse acima de um valor mínimo? Se sim, qual seria esse valor mínimo? Você já utilizou serviços de retirada rápida (takeaway)? Se sim, foi fácil encontrar uma vaga para fazer a retirada? A vaga era próxima? Havia tempo máximo? A retirada ocorreu em tempo? Sugeriria alguma solução mais adequada para essa questão?

Durante as refeições em restaurantes ou lanchonetes, o tempo de permanência no estacionamento influencia sua escolha de local? Em horários de pico, você enfrenta dificuldades para encontrar uma vaga para estacionar? Se sim, isso já o fez mudar de ideia sobre utilizar o estacionamento do shopping?

Você acha que seria útil ter um sistema de reserva de vagas antecipadas para o estacionamento, especialmente durante horários de pico? Quais melhorias no sistema de estacionamento fariam sua experiência nos restaurantes do shopping mais agradável?

2.10 Simulação de Resposta a uma Pergunta Específica

Você já se viu na situação de estar rodando por um estacionamento aparentemente lotado, porém enquanto rodava sempre via alguém conseguindo estacionar lá na frente ou pior lá na curva que você optou por não fazer? Para mim é frustrante, assim como imagino que para todo mundo seja. Estou convicto que raramente o estacionamento está realmente lotado e que sempre há vagas disponíveis, embora de difícil visualização. É por isso que estou realizando essa pesquisa para inicialmente saber se isso é um problema que lhe diz respeito também e, caso a resposta seja positiva, quais as soluções que você imagina pudessem ser implementadas para mitigar esse problema e melhorar a experiência de nós, usuários-consumidores?

Soluções Possíveis:

    Sistema de Indicação de Vagas Livres: sistema de sinalização eletrônica que mostrasse o número de vagas disponíveis em cada área do estacionamento (placa com atualização em tempo real do número de vagas existentes no andar/setor);

    Luzes Indicativas: sistema baseado em IoT que identifique se a vaga está ou não ocupada e sinalize conforme em local facilmente visível, normalmente acima dos veículos e na borda interna da vaga (vermelho para ocupada, verde para livre);

    Funcionalidade de Reserva de Vagas (ou aplicativo específico). Pode basear-se em créditos de confiabilidade/fidelidade do consumidor, por exemplo.

    Funcionalidade de Validação de Estacionamento de Curta Duração no horário de almoço, podendo a validação ser realizada mediante simples escaneamento da nota fiscal pelo aplicativo, o que estimularia maior rotatividade de consumidores em períodos específicos, especialmente daqueles que utilizam na rotina diária fundamentalmnte a praça de alimentação e os cafés.

2.11 O problema de um guri da colônia dentro de um prédio que possui mais pessoas transitando do que havia de habitantes na cidade em que cresceu. Mais uma simulação de resposta.

PERGUNTA ESPECÍFICA:

É comum em shopping centers muito grandes que alguns usuários se esqueçam completamente onde deixaram seu veículo. Se esse também é o seu caso, talvez você já tenha pensado em propostas para mitigar esse problema.

"blá, blá, blá, as tais colunas B1 ou A7 ou X9 não me dizem coisa alguma e jamais as lembro na hora em que preciso, mesmo olhando várias vezes e repetindo comigo mesmo 'não é possível que não gravei'. Como já me aconteceu várias vezes e conheço outras pessoas sem inclinação a gravar informações tão irrelevantes além do uso no curtíssimo prazo, pensei em algumas soluções baseadas em 'identificação de local da barraca em grandes festivais', 'localização do gato fujão', 'mapas audiodigitais em museus' e técnicas de exteriorização da memória na era da hiperinformação"

    Funcionalidade anexa à funcionalidade de Localização de Vagas: Ao acender a luz verde indicando carro estacionado acima (solução apresentada no item anterior), o aplicativo poderia imediatamente gravar as 'coordenadas' do local por um código de identificação do dispositivo IoT relativa à citada luz (supondo que OCR não seria praticável nesses casos). Ao buscar o veículo no estacionamento, o mapa indicaria onde está o meu carro, no caso onde está a luz verde. Tal solução independeria das limitações das técnicas de geolocalização em espaços fechados e mesmo de haver acesso à internet.

    QR Code ou NFC próximo às vagas: Outra ideia seria colocar QR codes ou dispositivos NFC próximos às vagas (em cada pilar, por exemplo). Assim, ao estacionar, o usuário pode escanear o código com o celular ou aproximar o telefone de um ponto NFC, registrando automaticamente a seção em que o carro foi deixado. Depois, quando for sair, o aplicativo mostraria a localização exata. Ambas as soluções indpendem das das limitações das técnicas de geolocalização em espaços fechados e a solução via NFC independe mesmo de haver acesso à internet.

    Totens de Localização: A instalação de totens interativos cuidadosamente espaçados para não se tornar uma solução cara, nem inócua, também pode atingir o efeito desejado. Os totens poderiam usar NFC, QR Code ou simples opção de digitar a placa do veículo para aqueles que, como eu, costumam estar com o celular sem bateria ou esquecido em casa.

    Mapas Digitais com Áudio - Acessibilidade. A qualquer das soluções acima pode ser adicionada uma função de guia com áudio. Assim, ao digitar a placa do carro ou acessar a localização pelo aplicativo, o sistema poderia guiar o usuário até o veículo usando instruções de áudio, como em aplicativos de navegação. Isso ajudaria não apenas as pessoas com algum tipo de deficiência ou capacidade reduzida, mas potencialmente a todos em áreas grandes e confusas dos estacionamentos.

3. Descrição Geral do Sistema Visão Geral: O sistema de controle de estacionamento automatizado permitirá que os motoristas entrem, estacionem, paguem e saiam do estacionamento de maneira eficiente. Ele monitorará o uso de vagas, processará pagamentos eletrônicos, integrará com aplicativos móveis e fornecerá relatórios detalhados para os administradores do estacionamento e permitirá que os usuários registrem a localização de seus carros quando estacionarem e, posteriormente, recuperem essa informação através de um aplicativo ou de totens interativos no local.

3.1 Principais Funcionalidades: 
Controle de Acesso Automatizado: Monitoramento de entrada e saída de veículos através de câmeras de reconhecimento de placas e cancelas automáticas. 
Monitoramento de Vagas: Sensores e câmeras que detectam vagas livres e ocupadas, exibindo em tempo real as informações para os usuários via painéis e aplicativo móvel. 
Pagamento Eletrônico: Integração com múltiplas formas de pagamento, incluindo cartões de crédito, débito, pagamentos via aplicativo e validação de estacionamento por lojistas. 
Aplicação com Interface para Usuários-Consumidores: Oferece funcionalidades como localização de vagas, reserva antecipada, pagamento eletrônico, auxílio na localização de veículos e acesso a relatórios de uso. 
Relatórios Operacionais: Para os administradores do estacionamento, o sistema fornecerá relatórios detalhados sobre ocupação de vagas, fluxo de veículos, receita gerada e padrões de uso. 

3.2 O Sistema será composto por: 
Aplicativo móvel – Interface Administradores: Relatórios Operacionais e Coletas de Dados Aplicativo Móvel – 
Interface Usuário-Consumidor: Onde o usuário poderá registrar a localização do veículo (carro ou moto), consultar a vaga e receber instruções para encontrar o veículo, orientando-se a partir dos mapas interativos. 
Dispositivos IoT – Para automação do registro de localização do veículo; 
Totens interativos - Disponíveis em pontos estratégicos do estacionamento, permitindo que o usuário localize o veículo informando sua placa ou outro identificador.

3.2.1 Requisitos Funcionais Controle de Acesso O sistema deve permitir a entrada e saída de veículos de forma automatizada, utilizando câmeras de reconhecimento de placas e cancelas automáticas. O sistema deve registrar o horário de entrada e saída de cada veículo para cálculo de tarifas e controle de ocupação.

3.2.2 Monitoramento de Vagas de Usuários-Consumidores O sistema deve monitorar as vagas disponíveis em tempo real, utilizando sensores de vagas ou câmeras. As informações sobre vagas livres devem ser exibidas em painéis digitais nas entradas do estacionamento e através do aplicativo. O sistema deve oferecer a possibilidade de reservar vagas antecipadamente via aplicativo, quando houver demanda por vagas exclusivas.

3.2.3 Notificação de Vagas Livres: O sistema deve indicar em tempo real as vagas livres em cada seção do estacionamento, tanto no aplicativo quanto nos totens.

3.2.4 Registro Automático da Vaga: O sistema deve ser capaz de registrar automaticamente a localização do veículo (via escaneamento de QR code, NFC ou placa) quando o usuário estacionar. 
O aplicativo móvel deve permitir que o usuário faça o registro manual da vaga caso a leitura automática não esteja disponível.
O usuário deve ser capaz de visualizar a localização do veículo em um mapa do estacionamento pelo aplicativo. 
O sistema deve oferecer instruções visuais e de áudio para guiar o usuário até o veículo. 
Consulta de Vagas via Totens: O sistema deve permitir que o usuário insira o número da placa ou um identificador no totem interativo para localizar o veículo. 
O totem deve exibir um mapa com a localização do veículo e fornecer direções para encontrá-lo. 
Mapas Interativos com Direção por Áudio: O sistema deve gerar um mapa com a rota desde a posição atual do usuário até o veículo. 
O sistema deve oferecer a opção de guias por áudio, com instruções passo a passo para o usuário.

3.2.5 Monitoramento de Vagas de Clientes-Consumidores de Curta Permanência (takeaway e/ou horário de almoço), com vista a coleta de dados para permitir tomada de decisão a respeito da manutenção ou não dessa estratégia de negócio – vagas exclusivas para retirada de pedidos de alimentação

3.2.6 Monitoramento de Fluxo de Entregadores (delivery), com vagas dedicadas, próximas às áreas de alimentação e com fácil acesso para retirada de pedidos, com vista a coleta de dados para potencial alteração do fluxo e/ou espaços dedicados, por exemplo;

3.2.7 Monitoramento do Uso das Áreas de Estacionamento para Carga e Descarga de Mercadorias: Para atender tanto os lojistas do setor de alimentação quanto os outros lojistas, o sistema deve garantir a organização das áreas de carga e descarga, diferenciando entre: Lojistas do setor de alimentação: Requerem áreas com maior frequência de entregas e rapidez no acesso, devido à natureza perecível das mercadorias. Outros lojistas: Precisam de áreas de carga e descarga para mercadorias não perecíveis, com menor urgência e geralmente em períodos específicos do dia.

3.2.8 Pagamento Eletrônico O sistema deve suportar diferentes formas de pagamento, incluindo: Cartões de crédito e débito Pix Pagamento via aplicativos móveis (integração com carteiras digitais) Validação de estacionamento por lojistas (para clientes que realizam compras ou frequentam restaurantes). O sistema deve calcular automaticamente as tarifas com base no tempo de permanência e aplicar descontos quando necessário. O sistema deve enviar recibos digitais para os motoristas via aplicativo ou e-mail após o pagamento. Aplicativo Móvel para Usuários O aplicativo deve permitir que os usuários: Localizem vagas livres em tempo real Façam pagamento do estacionamento diretamente pelo app Recebam notificações sobre o status da vaga, tempo restante e histórico de uso. O aplicativo deve permitir a reserva de vagas antecipadamente, especialmente em horários de pico ou para áreas premium do estacionamento. O aplicativo deve fornecer suporte a navegação interna, guiando o usuário até a vaga disponível mais próxima. Segurança O sistema deve integrar câmeras de segurança com monitoramento 24 horas das entradas, saídas e áreas de estacionamento. Deve haver suporte para alertas automáticos em caso de comportamentos suspeitos ou emergências no estacionamento, enviando notificações para a equipe de segurança. Relatórios Operacionais O sistema deve gerar relatórios de ocupação, indicando os horários de pico, as áreas mais utilizadas e a receita gerada. O sistema deve permitir o acesso administrativo para monitoramento em tempo real, incluindo notificações sobre problemas técnicos, ocupação excessiva ou falhas no sistema de pagamento. Deve ser possível gerar relatórios personalizados de acordo com a demanda dos administradores do estacionamento, como relatórios financeiros, padrões de uso e frequência de veículos.

3.2.9 Requisitos Não Funcionais 

Desempenho 
O sistema deve processar a entrada e saída de veículos em menos de 5 segundos por operação. 
O aplicativo deve exibir o status de vagas disponíveis em tempo real, com atualizações de menos de 1 segundo de latência. 
O tempo de resposta do sistema, ao consultar a localização do veículo, não deve exceder 2 segundos. 
O sistema de mapas deve ser atualizado em tempo real à medida que o usuário se movimenta pelo estacionamento. 

Usabilidade A interface do aplicativo e dos totens de pagamento deve ser intuitiva e fácil de usar, garantindo que usuários de todas as idades possam interagir com o sistema sem dificuldades. 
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

4. Casos de Uso 
Caso de Uso 1: 
Entrada Automática Ator: Motorista 
Descrição: O motorista chega ao estacionamento e a câmera de reconhecimento de placas identifica o veículo. A cancela abre automaticamente, e o horário de entrada é registrado. 
Fluxo principal: O motorista aproxima o veículo da entrada do estacionamento. A câmera de reconhecimento de placas identifica o veículo. A cancela é liberada e o horário de entrada é registrado no sistema. 

Caso de Uso 2: Pagamento via Aplicativo Ator: Motorista 
Descrição: O motorista deseja pagar pelo estacionamento via aplicativo móvel antes de sair. Fluxo principal: O motorista acessa o aplicativo móvel e consulta o tempo de permanência. O aplicativo exibe o valor a ser pago. O motorista realiza o pagamento via cartão de crédito/débito ou carteira digital. O sistema confirma o pagamento e registra a transação. 

Caso de Uso 3: Localização de Vagas Livres Ator: Motorista 
Descrição: O motorista entra no estacionamento e deseja encontrar uma vaga livre. 
Fluxo principal: O motorista acessa o aplicativo ou consulta os painéis de sinalização. O sistema exibe as vagas livres mais próximas. O motorista segue as instruções até a vaga disponível. 

Caso de Uso 4: Registro de Vaga no Aplicativo Ator: Usuário/Motorista 
Descrição: O usuário entra no estacionamento, e o sistema identifica automaticamente a vaga ocupada (via QR code, NFC ou placa). O usuário pode visualizar o registro da vaga no aplicativo. 
Fluxo principal: O usuário estaciona o carro e utiliza o aplicativo para registrar a vaga. O aplicativo reconhece automaticamente a localização do veículo. O sistema armazena a informação da vaga. 

Caso de Uso 5: Localização do Veículo pelo Totem Ator: Usuário/Motorista Descrição: O usuário esqueceu onde estacionou o carro e utiliza um totem interativo no estacionamento. Ele insere a placa do carro, e o totem mostra um mapa com a localização do veículo. Fluxo principal: O usuário acessa o totem e digita a placa do veículo. O totem exibe a localização exata do veículo em um mapa. O usuário recebe direções até o carro.

5. Critérios de Aceitação 
O sistema deve ser capaz de processar a entrada e saída de veículos em menos de 5 segundos. 
O aplicativo deve mostrar as vagas livres em tempo real, com atualizações em menos de 1 segundo. 
O pagamento via aplicativo deve ser concluído em menos de 2 minutos. 
O sistema deve ser capaz de gerar relatórios operacionais automaticamente ao final de cada dia. 
O sistema deve ser capaz de localizar qualquer veículo no estacionamento em menos de 3 segundos 
O sistema deve fornecer suporte para áreas de estacionamento dedicadas aos consumidores de serviços relacionados à alimentação, entregadores de delivery, e clientes de curta permanência, além das áreas gerais de carros e motos.

