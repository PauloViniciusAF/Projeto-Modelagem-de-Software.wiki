# CASOS DE USO --- SISTEMA DE GESTÃO DE MICROMOBILIDADE URBANA

## Diagrama

![Diagrama de Casos de Uso](https://uml.planttext.com/plantuml/png/pLVDRjj64BxpAHRAeSeXXlYZ7nU14KeYZG9nqrfnW1O4YXKvaHScTvKbAIKf3FGX-W913q4BvDH7u9lqIJfBSaLITEeqA8h0EenslldTRsRb9sb6PPOdCRbWeHI9MBEOHJI2dwxacd9g6EaDurigQKBMDBpPI97pQ25Y8Sa3trL_BKIUGaXJ83yRXCoFqPxds_vSQOICGDQdzdoodFjuwaefzlMXjN3yKnSFVS6p5NiBnBJgRz_I113BQ6pSjYBJC4F3E-Ck9zxCzu_ZMeknxyxk2r6hipSnaBM8eqxCBKQYcuzKwpl-r5yUHvsF5exNZMh_owXSP1yBwVjpRt8SSkdCPwDH9wJPSLWs_lar2syuf2anJ-oMChscaTWplY4lQPo2ONn5_lhrb-f3NEmvfCt1b_0nAYOChjAyU2UP2FZGDHyE24s9Qsgb6oMCipIJM9nK2Aj6M1hXlShP5aW4v3Ad2c7N25iZpca6U_e68G7_ZcxmzdWcoD1rQg137Znbc-li1uXZiTTMFfF9dahqZ9czWE93cCVAQbnRZRjMdNQlC6D8w1VKRqD2c56-GPuET7ROidD8i-8teSIZhKAghJ900YCZzG0Dt12P9mYG1OqeNeiOb0mdXuKok5gCp81V0etPMoh9Kx5XlEoOKlIWLi1hJuZLJD1mgmUV1dmbOXOot8La2Mc8auBNuuOqAlv8M7WmdQBfRIVpAqmx4aJVv5rvsvYCu6aUA-yQc0PyoTAjuCM77R1K1x1xrewgEWMvQnbhjDD3Zz4jfEjOlCgXPH3m7QFa-qko415ewt7FUX9mZuSWLTTUCAml8KXkxoLaEPuSIAuTJ7eEPYhP4DOWoK8MlqSC9sAh9cm9En7dnNl52lJguQjJVWauSiB5pc3R4yeZgdtFUfrkaSgN8gDtjVgqVUzDyPngayhvwR6XEGhuXU2OhZ8iiG77F9z3iXL4iQusDKSzKwJbEKZW8KFJ7mL7d5e9giIGuTTgBu2QzbY4vHHePptYcaxf31rTGaopua-aBJBbsHRFIcS7ffXEhq4NbESPyBh9P0MRN5ByUbUdJ4i7UePFHL9cl4AIiUAz86wUYQHubx5GTypipOo9hFPUGvXdsaTvbTg7jklnsKI6kbkSDJN4B64PbB6RtYY-b6tKBiPLeRVTNQZwqxHNxNOor8F-y3_Ra0QwVVJeh5eoZMorPBibEorvt98dBNdQacVtr6JXmz1-gJwtC0CzDMKSvDD6HbutSWk3D6lmK_8rUVnuHzKgFpkx9tUR33jlwEVdRhTorp8Iwv_3EsJOFD3Dwlg4B0nrOMKOrxado9WCM-_vOU5yMgagphYACsx5LB9vEE_4_uQ7SHxX3ouWtckSzEX__EcbCdJ8oKd5-P88h4e7cL1MKkkSKWTbVfLgebMpdafROS57AdEaLLPFPMdLSHx64yJW_pB6tm00)

## 👤 Atores

- **A1 --- Usuário:** Usuário final que consulta veículos, realiza reservas, desbloqueia e efetua pagamentos.
- **A2 --- Administrador:** Responsável por gerenciar a frota, zonas, relatórios operacionais e validar solicitações acadêmicas.
- **A3 --- Equipe de Rua:** Técnicos de campo que recebem e executam ordens de serviço de manutenção, recarga e recolhimento de veículos.
- **A4 --- Gateway de Pagamento** (ator externo): Serviço externo responsável pelo processamento de transações financeiras (cartão de crédito e carteiras digitais).
- **A5 --- Firmware do Veículo** (ator externo): Sistema embarcado no veículo que executa comandos de bloqueio, desbloqueio e limitação de velocidade.

---

# UC01 --- Realizar Login

**Ator(es):** A1 --- Usuário, A2 --- Administrador, A3 --- Equipe de Rua

**Pré-condição:** O usuário possui cadastro ativo no sistema.

**Pós-condição:** O usuário é autenticado e direcionado à área correspondente ao seu perfil.

## Fluxo Principal

1. O usuário acessa a tela de login do sistema.
2. O sistema solicita as credenciais de acesso (e-mail e senha).
3. O usuário informa o e-mail e a senha.
4. O sistema valida as credenciais informadas.
5. O sistema identifica o perfil do usuário (usuário, administrador ou equipe de rua).
6. O sistema autentica o usuário e redireciona para a tela inicial correspondente ao perfil.

## Fluxos Alternativos

**FA1 --- Credenciais inválidas:**

1. No passo 4, o sistema identifica que o e-mail ou a senha estão incorretos.
2. O sistema exibe a mensagem "E-mail ou senha inválidos" e incrementa o contador de tentativas.
3. O fluxo retorna ao passo 2 do fluxo principal.

**FA2 --- Conta bloqueada por excesso de tentativas:**

1. No passo 4, o número máximo de tentativas falhas (5) é atingido.
2. O sistema bloqueia temporariamente a conta e exibe "Conta bloqueada --- tente em 30 minutos".
3. O caso de uso é encerrado.

**FA3 --- Recuperação de senha:**

1. O usuário seleciona "Esqueci minha senha".
2. O sistema solicita e valida o e-mail cadastrado.
3. O sistema envia link de redefinição e exibe confirmação.
4. O caso de uso é encerrado.

---

# UC02 --- Cadastrar Usuário

**Ator(es):** A1 --- Usuário

**Pré-condição:** O usuário não possui cadastro no sistema.

**Pós-condição:** O cadastro é criado e o usuário pode realizar login na plataforma.

## Fluxo Principal

1. O usuário acessa a opção "Cadastrar-se" na tela inicial. 
2. O sistema exibe o formulário de cadastro (nome, e-mail, senha, CPF, método de pagamento). 
3. O usuário preenche e submete os dados. 
4. O sistema valida os dados e verifica unicidade do e-mail e CPF. 
5. O sistema cria a conta e envia e-mail de confirmação. 
6. O usuário confirma o e-mail e a conta é ativada.

## Fluxos Alternativos

**FA1 --- E-mail ou CPF já cadastrado:**

1. No passo 4, o sistema identifica duplicidade.
2. O sistema exibe "E-mail ou CPF já cadastrado" e sugere login ou recuperação de senha.
3. O fluxo retorna ao passo 2.

**FA2 --- Dados inválidos ou incompletos:**

1. No passo 4, o sistema identifica campos inválidos ou obrigatórios não preenchidos.
2. O sistema destaca os campos com erro e exibe mensagens de validação.
3. O fluxo retorna ao passo 3.

---

# UC03 --- Consultar Veículos Disponíveis

**Ator(es):** A1 --- Usuário

**Pré-condição:** O usuário está autenticado no aplicativo.

**Pós-condição:** O mapa exibe os veículos disponíveis com localização e nível de bateria atualizados.

## Fluxo Principal

1. O usuário acessa a tela principal do aplicativo.
2. O sistema obtém a localização atual do usuário via GPS.
3. O sistema consulta a base de dados por veículos com estado "Disponível" na área.
4. O sistema exibe os veículos no mapa com ícones diferenciados por tipo (bicicleta/patinete) e indicador de nível de bateria.
5. O usuário pode selecionar um veículo para visualizar detalhes (modelo, bateria, distância).

## Fluxos Alternativos

**FA1 --- Nenhum veículo disponível na área:**

1. No passo 3, o sistema não encontra veículos disponíveis no raio de busca.
2. O sistema exibe "Nenhum veículo disponível próximo a você" e sugere ampliar a área de busca.

**FA2 --- Permissão de localização negada:**

1. No passo 2, o usuário nega acesso à localização.
2. O sistema solicita inserção manual da cidade/endereço.
3. O fluxo retorna ao passo 3 com a localização informada.

---

# UC04 --- Reservar Veículo

**Ator(es):** A1 --- Usuário

**Pré-condição:** O usuário está autenticado e o veículo selecionado está com estado "Disponível".

**Pós-condição:** O veículo é reservado e seu estado muda para "Reservado" por até 5 minutos.

> **Relacionamento:** `<<include>>` UC03 --- Reservar pressupõe que o usuário consultou os veículos disponíveis.

## Fluxo Principal

1. O usuário seleciona um veículo no mapa e aciona "Reservar".
2. O sistema verifica se o veículo ainda está disponível.
3. O sistema altera o estado do veículo para "Reservado" e inicia o contador de 5 minutos.
4. O sistema exibe o temporizador de reserva ao usuário.
5. O usuário se dirige ao veículo e realiza o desbloqueio (UC05) antes do prazo expirar.

## Fluxos Alternativos

**FA1 --- Veículo indisponível no momento da reserva:**

1. No passo 2, o veículo foi reservado ou bloqueado por outro usuário.
2. O sistema exibe "Veículo não disponível" e retorna o usuário ao mapa.

**FA2 --- Tempo de reserva expirado:**

1. Os 5 minutos expiram sem que o usuário realize o desbloqueio.
2. O sistema altera o estado do veículo de volta para "Disponível".
3. O sistema notifica o usuário "Reserva expirada".

**FA3 --- Cancelamento de reserva pelo usuário:**

1. O usuário aciona "Cancelar reserva" antes do prazo.
2. O sistema altera o estado do veículo para "Disponível" e encerra o caso de uso.

---

# UC05 --- Desbloquear Veículo via QR Code

**Ator(es):** A1 --- Usuário, A5 --- Firmware do Veículo

**Pré-condição:** O usuário está autenticado e o veículo está com estado "Disponível" ou "Reservado" pelo usuário.

**Pós-condição:** O veículo é desbloqueado, o estado muda para "Em Uso" e a viagem é iniciada com registro de tempo e GPS.

> **Relacionamento:** `<<extend>>` UC04 --- O desbloqueio imediato é uma extensão do fluxo de reserva, podendo ocorrer sem reserva prévia.
> **Relacionamento:** UC15 `<<extend>>` UC05 --- A limitação de velocidade ocorre opcionalmente durante o uso do veículo, somente quando ele adentra uma zona restrita.

## Fluxo Principal

1. O usuário aciona "Desbloquear" no aplicativo e aponta a câmera para o QR Code do veículo.
2. O sistema lê e valida o QR Code, verificando o ID do veículo.
3. O sistema envia comando de desbloqueio ao firmware do veículo (A5).
4. O firmware confirma o desbloqueio e libera o mecanismo de trava.
5. O sistema altera o estado do veículo para "Em Uso" e inicia o registro da viagem (tempo e GPS a cada minuto).
6. O sistema exibe ao usuário o tempo decorrido e o custo estimado em tempo real.

## Fluxos Alternativos

**FA1 --- QR Code inválido ou ilegível:**

1. No passo 2, o sistema não reconhece o QR Code.
2. O sistema exibe "QR Code inválido --- tente novamente ou insira o código manualmente".
3. O fluxo retorna ao passo 1.

**FA2 --- Falha na comunicação com o firmware:**

1. No passo 4, o firmware não responde dentro do tempo limite.
2. O sistema realiza até 3 tentativas de envio do comando.
3. Se persistir, o sistema exibe "Não foi possível desbloquear --- veículo reportado para manutenção" e gera ordem de serviço (UC12).

**FA3 --- QR Code de veículo diferente do reservado:**

1. No passo 2, o ID do veículo lido diverge do veículo reservado.
2. O sistema pergunta se o usuário deseja cancelar a reserva e desbloquear este veículo.
3. Se confirmado, a reserva anterior é cancelada e o fluxo continua no passo 3.

---

# UC06 --- Encerrar Viagem e Efetuar Pagamento

**ID:** UC06
**Ator(es):** A1 --- Usuário, A4 --- Gateway de Pagamento, A5 --- Firmware do Veículo
**Pré-condição:** Existe uma viagem em andamento com estado "Em Uso" associada ao usuário.
**Pós-condição:** A viagem é encerrada, o pagamento é processado, o veículo muda para "Disponível" (ou "Bateria Crítica") e o histórico é registrado.

> **Relacionamento:** `<<extend>>` UC08 --- O crédito de incentivo é concedido opcionalmente quando a devolução ocorre em estação de alta demanda.
> **Relacionamento:** UC12 `<<extend>>` UC06 --- Uma ordem de serviço é gerada opcionalmente quando o usuário reporta defeito ao encerrar a viagem.

## Fluxo Principal

1. O usuário aciona "Encerrar viagem" no aplicativo.
2. O sistema obtém a posição GPS atual do usuário.
3. O sistema valida se a posição está dentro de uma zona de estacionamento permitida.
4. O sistema calcula o valor total da corrida (taxa de desbloqueio + minutos utilizados), aplicando pacote (Bronze/Prata/Ouro) e desconto acadêmico se houver.
5. O sistema verifica se o usuário possui créditos acumulados e os aplica, se aplicável.
6. O sistema envia a cobrança ao gateway de pagamento (A4).
7. O gateway confirma o pagamento.
8. O sistema envia comando de bloqueio ao firmware (A5) e altera o estado do veículo.
9. O sistema verifica o nível de bateria e altera o estado para "Bateria Crítica" se abaixo de 10%.
10. O sistema exibe o resumo da viagem e o comprovante de pagamento ao usuário.

## Fluxos Alternativos

**FA1 --- Veículo fora de zona de estacionamento permitida:**

1. No passo 3, o GPS indica posição em área não permitida.
2. O sistema exibe "Estacione em uma área permitida" e indica no mapa a zona mais próxima.
3. A viagem continua sendo cobrada até que o veículo seja devidamente estacionado.
4. O fluxo retorna ao passo 2 após o reposicionamento.

**FA2 --- Falha no pagamento:**

1. No passo 7, o gateway retorna falha na transação.
2. O sistema exibe "Pagamento recusado --- verifique seu método de pagamento".
3. O sistema oferece opção de atualizar o método de pagamento ou usar carteira digital.
4. O fluxo retorna ao passo 6.

**FA3 --- Usuário reporta defeito ao encerrar:**

1. Em qualquer passo, o usuário aciona "Reportar problema".
2. O sistema registra o defeito e instrui o usuário a encerrar no local mais seguro.
3. Após o encerramento, o sistema gera automaticamente uma ordem de serviço (UC12).

---

# UC07 --- Solicitar Desconto Acadêmico

**Ator(es):** A1 --- Usuário, A2 --- Administrador (validação)

**Pré-condição:** O usuário está autenticado e ainda não possui desconto acadêmico ativo na conta.

**Pós-condição:** O desconto de 20% no valor por minuto é habilitado na conta do usuário.

## Fluxo Principal

1. O usuário acessa "Minha conta" e seleciona "Solicitar desconto acadêmico".
2. O sistema exibe o formulário de comprovação de vínculo acadêmico.
3. O usuário informa o tipo de vínculo (estudante ou professor) e envia o documento comprobatório.
4. O sistema registra a solicitação e encaminha para análise manual do administrador (A2).
5. O administrador valida o documento e aprova o desconto.
6. O sistema ativa o desconto de 20% e notifica o usuário por e-mail.

## Fluxos Alternativos

**FA1 --- Documento inválido ou ilegível:**

1. No passo 5, o administrador reprova a solicitação por documento inadequado.
2. O sistema notifica o usuário "Comprovação não aceita" com orientações para reenvio.
3. O usuário pode reabrir a solicitação.

**FA2 --- Desconto acadêmico já ativo:**

1. No passo 1, o sistema identifica que o usuário já possui o benefício ativo.
2. O sistema exibe "Desconto acadêmico já habilitado na sua conta" e o caso de uso é encerrado.

---

# UC08 --- Receber Crédito por Devolução em Estação de Alta Demanda

**Ator(es):** A1 --- Usuário

**Pré-condição:** Uma viagem foi encerrada com o veículo estacionado dentro de uma estação de alta demanda.

**Pós-condição:** O saldo de créditos do usuário é atualizado e o crédito pode ser utilizado na próxima viagem.

> **Relacionamento:** UC06 `<<extend>>` UC08 --- O crédito é concedido opcionalmente ao encerrar a viagem, apenas quando a devolução ocorre em estação de alta demanda.

## Fluxo Principal

1. Ao encerrar a viagem (UC06), o sistema identifica que o veículo foi devolvido em uma estação de alta demanda.
2. O sistema calcula o valor do crédito a ser concedido conforme a política de incentivo vigente.
3. O sistema adiciona o crédito ao saldo do usuário.
4. O sistema notifica o usuário com o valor creditado e o saldo total disponível.

## Fluxos Alternativos

**FA1 --- Estação de alta demanda desativada no momento:**

1. No passo 1, o sistema verifica que a estação identificada está temporariamente fora do programa de incentivo.
2. Nenhum crédito é concedido e o fluxo retorna normalmente ao UC06 sem notificação de crédito.

---

# UC09 --- Cadastrar Veículo na Frota

**Ator(es):** A2 --- Administrador

**Pré-condição:** O administrador está autenticado e o veículo ainda não está cadastrado no sistema.

**Pós-condição:** O veículo é registrado no sistema com estado inicial "Disponível" e passa a ser monitorado.

## Fluxo Principal

1. O administrador acessa o painel de gestão de frota e seleciona "Cadastrar veículo".
2. O sistema exibe o formulário de cadastro (ID, modelo, tipo --- bicicleta ou patinete ---, município de operação, firmware associado).
3. O administrador preenche e confirma os dados.
4. O sistema valida os dados e verifica unicidade do ID do veículo.
5. O sistema registra o veículo com estado "Disponível" e exibe confirmação.

## Fluxos Alternativos

**FA1 --- ID de veículo duplicado:**

1. No passo 4, o sistema identifica que o ID já existe na base.
2. O sistema exibe "ID já cadastrado" e retorna ao formulário.

**FA2 --- Dados obrigatórios ausentes:**

1. No passo 4, campos obrigatórios não foram preenchidos.
2. O sistema destaca os campos faltantes e o fluxo retorna ao passo 3.

---

# UC10 --- Monitorar Frota em Tempo Real

**Ator(es):** A2 --- Administrador

**Pré-condição:** O administrador está autenticado no painel de gestão.

**Pós-condição:** O administrador visualiza o estado atualizado de toda a frota com alertas de bateria e manutenção.

> **Relacionamento:** UC12 `<<extend>>` UC10 --- O monitoramento pode disparar automaticamente uma ordem de serviço ao detectar bateria crítica ou veículo parado há mais de 24h.

## Fluxo Principal

1. O administrador acessa o painel de monitoramento de frota.
2. O sistema exibe o mapa com a posição de todos os veículos, com ícones por estado (Disponível, Reservado, Em Uso, Manutenção, Bateria Crítica, Recolhido).
3. O sistema destaca automaticamente veículos com bateria abaixo de 10% ou parados há mais de 24h.
4. O administrador pode filtrar a visão por tipo de veículo, município ou estado.
5. O administrador seleciona um veículo para visualizar o histórico de viagens e dados de telemetria.

## Fluxos Alternativos

**FA1 --- Veículo sem sinal GPS há mais de 10 minutos:**

1. No passo 2, o sistema identifica veículo com última posição registrada há mais de 10 minutos.
2. O sistema exibe alerta "Veículo sem sinal" e marca com ícone de atenção no mapa.

---

# UC11 --- Gerenciar Zonas de Estacionamento e Velocidade

**Ator(es):** A2 --- Administrador

**Pré-condição:** O administrador está autenticado no painel de gestão com permissão de edição de zonas.

**Pós-condição:** As zonas são atualizadas no sistema e passam a valer imediatamente para validações de estacionamento e limites de velocidade.

## Fluxo Principal

1. O administrador acessa "Gestão de Zonas" no painel.
2. O sistema exibe o mapa com as zonas existentes categorizadas (estacionamento permitido, proibido, alta demanda, zona silenciosa/parque).
3. O administrador cria, edita ou remove uma zona desenhando o polígono no mapa e definindo o tipo e o limite de velocidade aplicável.
4. O sistema valida o polígono e verifica conformidade com regulamentações municipais cadastradas.
5. O sistema salva a zona e propaga a atualização para o módulo de validação de estacionamento e para o firmware dos veículos.

## Fluxos Alternativos

**FA1 --- Zona conflita com área municipal proibida:**

1. No passo 4, o sistema detecta sobreposição com área de restrição municipal.
2. O sistema exibe aviso e bloqueia a criação até que o conflito seja resolvido.

---

# UC12 --- Gerar Ordem de Serviço Automática

**Ator(es):** A2 --- Administrador (gatilho via sistema), A1 --- Usuário (quando reporta defeito)

**Pré-condição:** Um veículo atingiu bateria abaixo de 10%, foi parado há mais de 24h ou foi reportado com defeito por um usuário.

**Pós-condição:** Uma ordem de serviço é criada, o veículo tem seu estado alterado e a equipe de rua é notificada.

> **Relacionamento:** `<<extend>>` UC10 --- A OS pode ser disparada pelo monitoramento ao detectar condição crítica no veículo.
> **Relacionamento:** `<<extend>>` UC06 --- A OS pode ser gerada opcionalmente ao encerrar a viagem quando o usuário reporta defeito.
> **Relacionamento:** UC13 `<<include>>` UC12 --- Executar uma OS pressupõe que ela foi previamente gerada pelo sistema.

## Fluxo Principal

1. O sistema detecta automaticamente o gatilho (bateria crítica, tempo parado ou defeito reportado).
2. O sistema altera o estado do veículo conforme o gatilho (Bateria Crítica ou Manutenção).
3. O sistema cria uma ordem de serviço com tipo (recarga/manutenção/recolhimento), posição GPS do veículo e prioridade.
4. O sistema notifica a equipe de rua (A3) disponível mais próxima com os dados da ordem.
5. A ordem fica visível no painel do administrador com status "Aguardando atendimento".

## Fluxos Alternativos

**FA1 --- Nenhum técnico disponível na região:**

1. No passo 4, o sistema não encontra técnico disponível próximo.
2. O sistema escala o alerta para o administrador e agenda a ordem para o próximo técnico disponível.

**FA2 --- Defeito reportado por usuário durante a viagem:**

1. O usuário aciona "Reportar problema" durante a viagem.
2. O sistema registra o defeito e instrui o usuário a encerrar no local mais seguro, iniciando UC06.
3. O sistema gera a ordem de serviço com tipo "Manutenção" ao confirmar o encerramento.

---

# UC13 --- Executar Ordem de Serviço

**Ator(es):** A3 --- Equipe de Rua

**Pré-condição:** Existe uma ordem de serviço com status "Aguardando atendimento" disponível para a equipe de rua.

**Pós-condição:** A ordem é concluída, o veículo tem seu estado atualizado (Disponível ou Recolhido) e o histórico da manutenção é salvo.

> **Relacionamento:** `<<include>>` UC12 --- Executar uma OS pressupõe que ela foi previamente gerada pelo sistema.

## Fluxo Principal

1. O técnico acessa o aplicativo de equipe de rua e visualiza as ordens de serviço disponíveis.
2. O técnico aceita uma ordem e o sistema atualiza o status para "Em atendimento".
3. O sistema exibe a rota até a localização GPS do veículo.
4. O técnico realiza o serviço (recarga, reparo ou recolhimento) e registra no aplicativo.
5. O técnico confirma a conclusão, podendo anexar fotos e observações.
6. O sistema altera o estado do veículo para "Disponível" (em caso de reparo/recarga) ou "Recolhido".
7. O sistema fecha a ordem de serviço e registra o histórico.

## Fluxos Alternativos

**FA1 --- Veículo não encontrado no local:**

1. No passo 4, o técnico não localiza o veículo na posição indicada.
2. O técnico reporta "Veículo não localizado" no aplicativo.
3. O sistema marca o veículo como "Paradeiro desconhecido" e notifica o administrador para investigação.

**FA2 --- Reparo não possível em campo:**

1. No passo 4, o técnico identifica que o reparo requer oficina.
2. O técnico altera o tipo da ordem para "Recolhimento" e procede ao passo 5.
3. O veículo é recolhido e seu estado muda para "Recolhido".

---

# UC14 --- Gerar Relatórios Operacionais

**Ator(es):** A2 --- Administrador

**Pré-condição:** O administrador está autenticado e existem dados de operação registrados no período solicitado.

**Pós-condição:** O relatório é gerado e disponibilizado para visualização ou exportação.

## Fluxo Principal

1. O administrador acessa "Relatórios" no painel de gestão.
2. O sistema exibe os tipos disponíveis: utilização por região, faturamento diário e alertas de veículos parados há mais de 24h.
3. O administrador seleciona o tipo de relatório, o período e os filtros desejados (município, tipo de veículo).
4. O sistema processa os dados e gera o relatório com gráficos e tabelas resumidas.
5. O administrador visualiza o relatório e pode exportá-lo em PDF ou CSV.

## Fluxos Alternativos

**FA1 --- Nenhum dado para o período selecionado:**

1. No passo 4, o sistema não encontra registros para os filtros aplicados.
2. O sistema exibe "Sem dados para o período e filtros selecionados" e sugere ampliar o intervalo.

---

# UC15 --- Aplicar Limite de Velocidade por Zona

**Ator(es):** A5 --- Firmware do Veículo, A2 --- Administrador (configuração)

**Pré-condição:** Um veículo está com estado "Em Uso" e zonas de velocidade reduzida estão cadastradas no sistema.

**Pós-condição:** O firmware aplica ou remove o limite de velocidade conforme a zona em que o veículo se encontra.

> **Relacionamento:** `<<extend>>` UC05 --- A limitação de velocidade é um comportamento opcional que ocorre durante o uso do veículo, somente quando ele adentra uma zona restrita. Não é obrigatória em toda viagem, portanto não é `<<include>>` de UC06.

## Fluxo Principal

1. Durante a viagem, o sistema recebe a posição GPS do veículo a cada minuto.
2. O sistema verifica se a posição está dentro de uma zona de velocidade reduzida (zona silenciosa ou parque).
3. O sistema envia ao firmware (A5) o comando de limitação de velocidade com o valor configurado para a zona.
4. O firmware confirma a aplicação do limite.
5. O sistema registra o evento de limitação no histórico da viagem.
6. Quando o veículo sair da zona, o sistema envia o comando de restauração do limite padrão.

## Fluxos Alternativos

**FA1 --- Falha no envio do comando ao firmware:**

1. No passo 3, o firmware não responde ao comando de limitação.
2. O sistema realiza até 3 retentativas de envio.
3. Se persistir, o sistema gera um alerta no painel do administrador e registra a falha no histórico do veículo.

**FA2 --- Veículo entra e sai rapidamente da zona:**

1. O sistema detecta que o veículo cruzou a fronteira da zona em menos de 1 ciclo de GPS.
2. O sistema aplica o limite ao detectar a entrada e o remove ao detectar a saída, registrando ambos os eventos.