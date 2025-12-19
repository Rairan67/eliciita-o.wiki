# PLANO DE ELICITAÇÃO DE REQUISITOS
## 1. INFORMAÇÕES GERAIS
*Projeto: * [Sistema centralizado de gestão de ativos de rede]

*Cliente/Organização: * [Ideal Web]

*Domínio/Setor: * [Internet Banda Larga]

*Equipe de Elicitação: * [Juan Michel, Rairan Gomes, João Gustavo]

*Contato Principal do Cliente: * [José Carlos/ Analista de rede sênior]
-
## 2. CONTEXTO DO PROJETO
### 2.1 Objetivo do Projeto
O projeto visa desenvolver um sistema centralizado de gestão de ativos de rede para substituir o uso atual de folhas de cálculo manuais, eliminando a desorganização no controlo de hardware espalhado por diversos pontos de presença. O objetivo é permitir a identificação imediata e a monitorização técnica de equipamentos (como switches e OLTs) em tempo real, otimizando o tempo de manutenção e garantindo a integridade dos dados operacionais da empresa.
### 2.2 Escopo Preliminar
Dentro do escopo:
• Base de dados centralizada para registo de ativos de rede (switches, OLTs, routers, fontes e baterias) com suporte a classes de equipamentos.

• Sistema de identificação única através de QR Codes ou números de série, permitindo consulta rápida via dispositivos móveis no terreno.

• Integração com o protocolo SNMP para a recolha automática de dados técnicos, como uptime, temperatura, número de série e carga de processador.

• Interface Gráfica (GUI) baseada em Web, oferecendo dashboards visuais para a gestão de falhas e estados dos ativos.

• Módulo de Segurança Robusto, incluindo criptografia de dados, autenticação em duas etapas (2FA) e integração com Tacacs+ para controlo de permissões.

• Integração com o ERP SGP para sincronização de dados de clientes e inventário já existente.

Fora do escopo (até onde sabemos):
• Gestão de património genérico, como mobiliário (mesas, cadeiras) ou outros itens não relacionados diretamente com a infraestrutura de rede.

• Documentação de rede de fibra ótica (FTTH), uma vez que esta função já é desempenhada de forma satisfatória pelo sistema Geogrid.

• Desenvolvimento de Portal do Cliente ou Aplicação Móvel para utilizadores finais, dado que a empresa já possui uma solução funcional na Play Store/App Store.
• Funcionalidades de faturação, financeiro ou fiscal, que permanecem sob responsabilidade exclusiva do SGP (ERP).

• Interface de Linha de Comando (CLI) como método principal de gestão para este software, priorizando-se a interface visual.

### 2.3 Restrições Conhecidas
- Budget (Orçamento):

    ◦ Embora a definição final do orçamento fuja à competência direta da equipa técnica entrevistada, foi enfatizado que o valor deve ser "viável" e "acessível".

    ◦ Como referência de sucesso e baixo custo, a equipa mencionou que o sistema de aplicação móvel atual custa cerca de R$ 300, o que consideram um valor muito competitivo para o volume de funcionalidades oferecidas.

- Timeline (Cronograma):

    ◦ Datas Críticas: O sistema deve estar operacional preferencialmente antes do período de verão, que é quando a empresa enfrenta o seu maior pico de procura e dificuldades operacionais (gargalos).

    ◦ SLA de Implementação: O projeto deve prever que a implementação não cause downtime prolongado, uma vez que a empresa opera com metas de disponibilidade de 99.9%.

- Tecnologias mandatórias:

    ◦ Protocolos de Rede: Suporte obrigatório ao SNMP para a recolha automática de dados (nome, uptime, temperatura, número de série e processador).

    ◦ Interface: Deve ser uma GUI (Interface Gráfica) baseada em Web/HTML, rejeitando-se o uso de linha de comando (CLI) para este módulo de gestão.

    ◦  Segurança: Integração com TACACS+ para controlo de permissões e suporte a acesso via SSH utilizando chaves.

    ◦  Integração: Conexão obrigatória com o ERP SGP para sincronização de dados.

    ◦  Linguagem de Automação: Compatibilidade ou suporte a scripts em Python (biblioteca Paramiko), que já é o padrão utilizado pela equipa para automação.


- Regulamentações:

    ◦ LGPD (Lei Geral de Proteção de Dados): Obrigatória para a proteção de dados sensíveis de clientes e logs de auditoria.

    ◦ Marco Civil da Internet (Lei 12.965/2014): Fundamental para sistemas que operam em Provedores de Internet (ISP), tratando da guarda de registos e privacidade.

    ◦ Segurança da Informação: Conformidade com políticas de criptografia AES-256 para dados em repouso e TLS 1.3 para dados em trânsito, conforme as boas práticas de segurança mencionadas na entrevista.

## 3. OBJETIVOS DA ELICITAÇÃO
- Compreender processos de negócio atuais

    ◦  Processos prioritários: Mapear o fluxo de ativação de novos clientes (do pedido no SGP à instalação), a gestão de falhas via monitorização SNMP e a documentação de rede FTTH no Geogrid.


- Nível de detalhe necessário: Alto

    ◦ O sistema lida com infraestrutura crítica; qualquer erro na especificação de ativos ou permissões pode paralisar a operação da empresa ou causar fugas de dados sensíveis.

 -  Identificar problemas e dores específicas:

    ◦  Gestão de ativos "cega": Dependência excessiva de planilhas para localizar e identificar equipamentos em 60 POPs e 22 cidades.
    ◦  Escassez de recursos humanos: Necessidade de automação para compensar a falta de profissionais técnicos especializados.
    ◦  Fatores externos: Alto índice de retrabalho devido a queimadas e rompimentos de fibra.

 -  Grupos de stakeholders esperados:

    ◦  Equipa Técnica (Utilizadores Chave): José Carlos (Analista Sénior), Felipe (Analista Pleno) e equipa de infraestrutura/NOC.

 -  Features obrigatórias conhecidas:

    ◦  Identificação por QR Code: Consulta rápida de dados do ativo em campo via telemóvel.
    ◦  Inventário por Classes: Organização de switches, OLTs, fontes e baterias num banco de dados estruturado.
    ◦  Automação SNMP: Captura automática de uptime, temperatura, número de série e carga de CPU.
    ◦  Interface Gráfica (GUI): Acesso via Web/HTML, eliminando a dependência exclusiva de linhas de comando (CLI) para gestão.

 -  Performance:

    ◦  Tempo de Resposta: Instantâneo/em segundos; atualização de dados de monitorização a cada 10 segundos.
    ◦  Disponibilidade: 99.9% (Uptime crítico), garantindo que o sistema esteja sempre acessível para manutenções de emergência.

 -  Segurança:

    ◦  Nível necessário: [Crítico/Altíssimo].
    ◦  Requisitos: Criptografia de dados (AES-256), autenticação de dois fatores (MFA), uso de chaves SSH e integração obrigatória com TACACS+ para gestão de permissões.

 -  Sistemas legados que devem integrar:

    ◦  SGP (ERP): Para sincronização de cadastros e inventário.

    ◦  Zabbix/Grafana: Para correlação de alertas e estados de rede.

    ◦  Servidor TACACS+: Para validação centralizada de credenciais e aceso.

## 4. STAKEHOLDERS MAPEADOS
### 4.1 Stakeholders Confirmados
| ID | Nome | Cargo | Papel no Projeto | Poder | Interesse | Disponibilidade |
|----|------|-------|------------------|-------|-----------|-----------------|
| SH-01 | José Carlos | Analista de rede sênior | Usuário Final | Médio | Alto | Alta para média( dependendo da demanda do dia)|
| SH-02 | Felipe | Analista de rede pleno | Usuário Final | Baixo | Alto | Alta para média( dependendo da demanda do dia) |
### 4.2 Stakeholders a Confirmar
não há

## 5. TÉCNICAS DE ELICITAÇÃO PLANEJADAS
### 5.1 ENTREVISTAS ESTRUTURADAS
*Stakeholders: * [Lista de IDs: SH-01, SH-02 .]
*Quantidade: * [Número de entrevistas]
*Duração prevista: * [Por entrevista]
*Local: * [Presencial/Remoto]
*Ferramenta: * [Zoom/Teams/Presencial]
*Roteiros preparados: *
- [ ] Roteiro para executivos (45-60 min)
- [ ] Roteiro para gestores (60 min)
- [ ] Roteiro para usuários finais (60-90 min)
- [ ] Roteiro para TI/técnicos (60 min)
*Responsável: * [Nome]
-
### 5.2 OBSERVAÇÃO CONTEXTUAL
*Processos a observar: *
1. [Nome do processo] - [Local] - [Duração estimada]
2. [Nome do processo] - [Local] - [Duração estimada]
*Usuários a observar: *
- [Papel 1]: [Número de pessoas]
- [Papel 2]: [Número de pessoas]
*Duração total: * [Tempo]
*Equipamentos necessários: *
- [ ] Notebook
- [ ] Câmera (SE permitido)
- [ ] Template de observação impresso
*Responsável: * [Nome]
-
### 5.3 WORKSHOP COLABORATIVO
*Tipo: * [JAD / Brainstorming / Priorização / Outro]
*Participantes previstos: * [Lista ou quantidade]
*Duração: * [3-4 horas típico]
*Data preferencial: * [Data]
*Local/Sala: * [Onde / Link]
*Objetivos do workshop: *
- [Objetivo 1]
- [Objetivo 2]
*Facilitador: * [Nome]
*Apoio: * [Nome de quem ajuda]
*Materiais: *
- [ ] Whiteboard / Flipchart
- [ ] Post-its coloridos
- [ ] Marcadores
- [ ] Projetor + laptop
- [ ] Templates impressos
- [ ] Snacks / Coffee break (importante!)
-
### 5.4 QUESTIONÁRIO ONLINE
*Plataforma: * [Google Forms / SurveyMonkey / Typeform]
*Público-alvo: * [Descrição + quantidade estimada]
*Duração do questionário: * [5-10 min recomendado]
*Perguntas-chave a incluir: *
- Perfil do respondente
- Problemas atuais
- Prioridades
- Satisfação com sistema atual (se aplicável)
*Período de coleta: * [Data início] a [Data fim]
*Meta de respostas: * [Número ou percentual]
*Responsável: * [Nome]
*Incentivo: * [Se houver - ex: sorteio]
-
### 5.5 ANÁLISE DE DOCUMENTOS
*Documentos a solicitar antecipadamente: *
*Essenciais: *
- [ ] Organograma atualizado
- [ ] Descrição de processos atuais (SOPs)
- [ ] Fluxogramas existentes
- [ ] Relatórios gerenciais típicos
- [ ] Screenshots de sistemas atuais
- [ ] Documentação de sistemas legados
- [ ] Contratos de fornecedores/parceiros (se relevante)
*Desejáveis: *
- [ ] Dados de volume/performance
- [ ] Histórico de problemas/incidentes
- [ ] Pesquisas de satisfação anteriores
- [ ] Projetos anteriores similares
- [ ] Regulamentações aplicáveis
*Deadline para envio: * [Data - pelo menos 1 semana antes da visita]
*Contato para solicitar: * [Nome e email]
-
### 5.6 PROTOTIPAGEM (se aplicável)
*Momento: * [Após primeira rodada de entrevistas]
*Ferramentas: * [Figma / Balsamiq / Papel]
*Fidelidade: * [Baixa / Média / Alta]
*Iterações previstas: * [Número]
*Responsável: * [Designer ou você mesmo]
-
## 6. CRONOGRAMA DE ATIVIDADES
| Semana | Dia | Horário | Atividade | Local | Participantes | Status |
|--------|-----|---------|-----------|-------|---------------|--------|
| Sem 1 | Seg | 14h-15h | Entrevista: SH-01 (CTO) | Remoto | João, Você | Agendado
| Sem 1 | Ter | 09h-12h | Observação: Processo A | Escritório | Equipe Ops | Confir
| Sem 1 | Qua | 14h-17h | Workshop JAD | Sala 301 | 8 pessoas | A confirmar |
| . | . | . | . | . | . | . |
*Ferramentas: *
- Google Calendar com convites enviados
- Lembretes 48h e 24h antes
- Confirmação de participação obrigatória
-
## 7. MATERIAIS E FERRAMENTAS
### 7.1 Logística
*Para entrevistas remotas: *
- [ ] Link de videoconferência testado
- [ ] Gravação habilitada (COM permissão)
- [ ] Backup de internet (hotspot)
- [ ] Fone de ouvido com microfone
- [ ] Ambiente silencioso reservado
*Para visita presencial: *
- [ ] Endereço e instruções de acesso
- [ ] Tempo de deslocamento calculado
- [ ] Estacionamento/transporte planejado
- [ ] Crachá de visitante (se necessário)
### 7.2 Equipamentos
- [ ] Laptop carregado + carregador
- [ ] Bateria externa (power bank)
- [ ] Hotspot móvel (backup internet)
- [ ] Gravador de áudio (SE permitido)
- [ ] Celular carregado
- [ ] Cartões de visita
- [ ] Bloco de notas físico + canetas
### 7.3 Software/Ferramentas
- [ ] Software de diagramação (Lucidchart/Draw.io)
- [ ] Ferramenta de notas (Notion/OneNote/Evernote)
- [ ] Whiteboard digital (Miro/Mural)
- [ ] Software de gravação testado
- [ ] Template de documentos prontos
### 7.4 Documentos e Templates
- [ ] Roteiros de entrevista impressos
- [ ] Templates de observação
- [ ] Formulários de consentimento
- [ ] NDA assinado (se necessário)
- [ ] Apresentação institucional
- [ ] Glossário preliminar do domínio
-
## 8. RISCOS E MITIGAÇÕES
| ID | Risco | Probabilidade | Impacto | Mitigação | Plano B |
|----|-------|---------------|---------|-----------|---------|
| R01 | Stakeholder chave cancela | Média | Alto | Agendar com 2 semanas de anteced
| R02 | Informações confidenciais | Alta | Alto | NDA assinado, acordos claros sobr
| R03 | Conflitos entre stakeholders visíveis | Média | Médio | Entrevistas individ
| R04 | Jargão técnico desconhecido | Alta | Médio | Pesquisa prévia do domínio, gl
| R05 | Documentos não enviados a tempo | Alta | Médio | Solicitar com antecedência
| R06 | Problemas técnicos (internet, gravação) | Média | Médio | Testes prévios, b
| R07 | Stakeholders dispersos geograficamente | Baixa | Alto | Planejar viagens ou
| R08 | Resistência organizacional ao projeto | Baixa | Alto | Enfatizar benefícios
-
## 9. ENTREGÁVEIS ESPERADOS
Ao final da elicitação, devemos produzir:
- [ ] *Notas consolidadas * de todas entrevistas/workshops
- [ ] *Gravações * organizadas e rotuladas (se aplicável)
- [ ] *Transcrições * das entrevistas principais
- [ ] *Diagramas de processos * As-Is (situação atual)
- [ ] *Diagramas de processos * To-Be (situação desejada)
- [ ] *Lista preliminar de requisitos * (categorizada e priorizada)
- [ ] *Mapa completo de stakeholders * (power/interest matrix)
- [ ] *Personas * (se aplicável)
- [ ] *Jornadas do usuário * (user journeys)
- [ ] *Glossário de termos * do domínio
- [ ] *Matriz de rastreabilidade * (requisito → fonte)
- [ ] *Wireframes/protótipos * (se aplicável)
- [ ] *Relatório de análise * com insights
- [ ] *Próximos passos * definidos
*Formato de entrega: *
- Documentos em [Google Docs / SharePoint / Confluence]
- Diagramas em [Lucidchart / Draw.io]
- Código/arquivos em [GitHub / BitBucket]
*Prazo de entrega: *
- Relatório preliminar: [Data]
- Documentação completa: [Data]
-
## 10. PRÓXIMOS PASSOS
### Imediatos (esta semana):
1. [ ] Enviar email solicitando documentos (template anexo)
2. [ ] Confirmar agendamentos já feitos
3. [ ] Finalizar roteiros de entrevista
4. [ ] Preparar apresentação institucional
5. [ ] Testar ferramentas de gravação/videoconferência
### Antes da primeira visita/entrevista:
1. [ ] Revisar toda pesquisa de domínio
2. [ ] Estudar documentos enviados pelo cliente
3. [ ] Preparar perguntas específicas baseadas nos documentos
4. [ ] Confirmar agenda final
5. [ ] Preparar kit de materiais
### Durante a elicitação:
1. [ ] Anotar tudo (mesmo o que parece óbvio)
2. [ ] Tirar fotos de whiteboards (com permissão)
3. [ ] Fazer backup diário de notas
4. [ ] Revisar/transcrever notas no mesmo dia
5. [ ] Identificar gaps para próximas sessões
### Pós-elicitação:
1. [ ] Consolidar todas as informações
2. [ ] Analisar e sintetizar
3. [ ] Criar documento de requisitos
4. [ ] Agendar sessão de validação
5. [ ] Iterar conforme feedback
-
## 11. CONTATOS IMPORTANTES
| Nome | Papel | Email | Telefone | Disponibilidade |
|------|-------|-------|----------|-----------------|
| [Nome] | Sponsor | email@empresa.com | (11) 9999-9999 | 2ª a 5ª, 14h-17h |
| [Nome] | Ponto focal técnico | email@empresa.com | (11) 9999-8888 | Diário, 9h-18
| [Nome] | Assistente para agendamentos | email@empresa.com | (11) 9999-7777 | Diár
-
## 12. NOTAS E OBSERVAÇÕES
[Espaço livre para anotações durante o planejamento]
- Preferências do cliente mencionadas:
- Sensibilidades organizacionais identificadas:
- Oportunidades percebidas:
- Red flags ou preocupações:
-
## 13. APROVAÇÕES DESTE PLANO
| Nome | Papel | Data | Assinatura |
|------|-------|------|------------|
| [Seu nome] | Analista/BA | | |
| [Nome gerente] | Gerente do projeto | | |
| [Nome cliente] | Sponsor do cliente | | |
-
*Versão: * 1.0
*Última atualização: * [Data]
*Próxima revisão: * [Após primeira semana de elicitação]
