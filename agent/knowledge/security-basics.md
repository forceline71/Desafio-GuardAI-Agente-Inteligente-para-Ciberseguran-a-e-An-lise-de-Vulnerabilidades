---
Princípios básicos de segurança da informação
---

Este documento reúne os principais conceitos de segurança da informação e medidas preventivas que contribuem para a diminuição de riscos. A proposta é auxiliar o estudante a identificar possíveis ameaças e adotar práticas para manter sistemas, usuários e informações protegidos.

# Vulnerabilidade

Uma vulnerabilidade corresponde a uma deficiência presente em um sistema, software, equipamento, procedimento ou ajuste de configuração que pode ser utilizada indevidamente ou gerar uma situação de insegurança.

Exemplos:
- um software antigo que apresenta uma falha de segurança já identificada;
- uma credencial fácil de descobrir ou utilizada em diferentes serviços;
- um recurso disponível na internet sem uma justificativa para sua exposição;
- uma configuração que concede acesso a informações restritas para usuários sem permissão.

A presença de uma vulnerabilidade não comprova que ocorreu uma invasão. Ela representa uma situação que deve ser analisada e, sempre que possível, eliminada ou controlada por meio de medidas preventivas.

# Ameaça

Uma ameaça representa qualquer situação, agente ou acontecimento capaz de provocar prejuízos a um sistema ou às informações armazenadas nele. Pode estar relacionada a indivíduos mal-intencionados, falhas humanas, problemas tecnológicos ou acontecimentos físicos, como incêndios e interrupções no fornecimento de energia.

Alguns exemplos são tentativas de obtenção indevida de credenciais, envio equivocado de documentos por um colaborador, defeitos em componentes físicos ou alagamentos que afetem um centro de processamento de dados.

A existência de uma ameaça não significa necessariamente que haverá algum dano. Sua capacidade de provocar consequências depende, entre outros aspectos, das vulnerabilidades presentes e da eficiência dos mecanismos de proteção utilizados.

# Risco

O risco representa a possibilidade de uma ameaça utilizar uma vulnerabilidade e provocar consequências negativas. Para compreender e classificar um risco, é importante analisar dois elementos fundamentais:
- Probabilidade: representa a chance de determinada situação acontecer;
- Impacto: corresponde aos possíveis prejuízos para pessoas, informações e atividades.
Uma maneira básica de estabelecer prioridades é considerar o risco como o resultado da relação entre probabilidade × impacto. Essa abordagem funciona como uma referência para comparar situações, mas não representa um cálculo universal ou totalmente preciso. Situações classificadas como de alto risco devem receber prioridade em relação àquelas que apresentam menor probabilidade ou consequências menos graves.

Exemplo: uma conta com privilégios administrativos e sem autenticação multifator pode representar um risco elevado, principalmente quando está disponível pela internet e permite consultar informações importantes.

# Tríade CID

A tríade CID representa três princípios essenciais para garantir a proteção das informações:
- Confidencialidade: estabelece que somente indivíduos e sistemas devidamente autorizados podem consultar determinadas informações. Recursos como controle de permissões e criptografia auxiliam na preservação desse princípio.
- Integridade: garante que os dados permaneçam corretos, completos e protegidos contra modificações não autorizadas. Mecanismos de validação, gerenciamento de permissões e histórico de alterações contribuem para essa finalidade.
- Disponibilidade: assegura que usuários autorizados consigam utilizar informações e serviços sempre que necessário. Redundância, manutenção preventiva e cópias de segurança testadas são recursos importantes para preservar ou restabelecer o funcionamento.
Uma mesma estratégia de proteção pode contribuir para mais de um princípio. Por exemplo, backups armazenados de maneira segura auxiliam na recuperação dos serviços e também permitem preservar a integridade das informações restauradas.

# Práticas recomendadas de proteção

- Realize atualizações regularmente: instale correções de segurança nos sistemas operacionais, programas, bibliotecas e equipamentos utilizados.
- Adote métodos de autenticação seguros: utilize senhas extensas e exclusivas, recorra a gerenciadores de credenciais e habilite a autenticação multifator, principalmente nos acessos mais importantes.
- Controle as permissões de acesso: disponibilize para cada usuário somente os privilégios indispensáveis à execução de suas atividades e faça revisões periódicas dessas permissões.
- Mantenha as informações protegidas: identifique dados confidenciais, permita o compartilhamento apenas com pessoas autorizadas e utilize criptografia quando necessário, tanto durante a transmissão quanto no armazenamento.
- Crie cópias de segurança e valide sua recuperação: mantenha backups protegidos e separados dos ambientes principais, realizando testes frequentes para verificar se os dados podem ser recuperados corretamente.
- Tenha cuidado com mensagens e solicitações suspeitas: verifique por outros meios pedidos inesperados envolvendo senhas, transferências financeiras ou concessão de acessos. Não abra arquivos ou endereços eletrônicos de origem duvidosa.
- Diminua os pontos de exposição: desabilite serviços e usuários desnecessários e configure redes, equipamentos e aplicações para disponibilizar somente os recursos realmente necessários.
- Acompanhe as atividades do ambiente: mantenha registros importantes, impeça alterações indevidas nesses registros e analise comportamentos que possam indicar alguma irregularidade.
- Estabeleça procedimentos para incidentes: determine como identificar, comunicar, controlar, investigar e recuperar ambientes afetados por problemas de segurança. Defina os responsáveis pela comunicação e os cuidados necessários para conservar evidências.
- Adote segurança durante o desenvolvimento: verifique os dados recebidos pelas aplicações, trate erros sem revelar informações confidenciais, mantenha credenciais fora do código-fonte e avalie regularmente as bibliotecas e permissões utilizadas.

Nenhuma estratégia de proteção consegue eliminar completamente todas as possibilidades de risco. A segurança da informação exige acompanhamento constante, envolvendo a identificação dos recursos importantes, a análise de ameaças e vulnerabilidades, a implementação de mecanismos de proteção e a verificação periódica de sua eficácia.