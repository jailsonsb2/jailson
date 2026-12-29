# Experiência Profissional — Claro Brasil (Método STAR)

Inventário integral dos 19 projetos e iniciativas da seção 4 do `Documento_Mestre_Experiencia_Claro_atualizado.docx`, estruturados no formato **STAR (Situação, Tarefa, Ação, Resultado)**, preservando ressalvas de escopo, autoria e métricas.

> **Diretrizes de precisão:**
> - Alta autonomia técnica e entregas majoritariamente individuais (com atuação como ponto focal de Power BI e disseminação técnica).
> - **Não** apresentar como gestor formal de equipe nem com certificação Black Belt (o gerente direto possuía Black Belt).
> - Distinguir claramente projetos concluídos, em produção, MVPs iniciados e metas de roadmap.

---

### 4.1. BI de produtividade e gestão à vista — Aprovisionamento/cadastro de redes
* **Situação:** A área de Aprovisionamento não tinha base consolidada para acompanhar o desempenho do cadastro de redes.
* **Tarefa:** Estruturar a cadeia de dados e implantar gestão à vista.
* **Ação:** Levantei requisitos, automatizei extrações em Python, tratei os dados e criei dashboards com KPIs em Power BI, Tableau e Qlik Sense.
* **Resultado:** Aumento observado de cerca de 30% na produtividade em 12 meses, sem atribuir causalidade exclusiva ao dashboard.

### 4.2. Saneamento e automação de cadastro em lote de roteadores para monitoramento
* **Situação:** O monitoramento exigia cadastros atualizados de roteadores espalhados por três ou quatro sistemas.
* **Tarefa:** Consolidar os dados e automatizar o cadastro em lote.
* **Ação:** Cruzei e saneie as bases, criei painéis de acompanhamento e automatizei os cadastros em lote.
* **Resultado:** Execução reduzida de meses para minutos, conforme relato (distinto da atualização posterior de dezenas de milhares de pontos).

### 4.3. Comparação entre cadastros anteriores e novos cadastros
* **Situação:** Após novos cadastros, era necessário auditar o que foi mantido, incluído ou alterado em relação à base anterior.
* **Tarefa:** Comparar bases e evidenciar interseções e diferenças.
* **Ação:** Preparei os conjuntos, desenvolvi análises de interseção/diferenças e montei dashboards com gráficos de Venn e indicadores no Power BI.
* **Resultado:** Maior visibilidade da consistência cadastral (sem volumes ou ganhos numéricos informados no documento).

### 4.4. Modernização de scripts Python e orquestração com Apache Airflow
* **Situação:** Automação baseada em scripts Python isolados e tarefas agendadas no Windows dificultava manutenção e padronização.
* **Tarefa:** Migrar para orquestração, documentar e centralizar os dados.
* **Ação:** Reescrevi e converti rotinas em DAGs no Apache Airflow, documentei os fluxos e consolidei em banco centralizado.
* **Resultado:** Padronização e rastreabilidade dos pipelines da área (nome/tecnologia do banco não informados no documento).

### 4.5. Portal operacional para consulta e cadastro de redes
* **Situação:** Analistas alternavam entre sistemas legados e a ferramenta de ordens internas para consultar status e cadastrar redes.
* **Tarefa:** Unificar informações e automatizar consultas, seleções em lote e sincronização.
* **Ação:** Desenvolvi um portal operacional em Python com integrações legadas, consultas/seleções em lote e sincronização com o portal oficial.
* **Resultado:** Menor alternância entre telas e apoio direto ao fluxo dos analistas (conectado à classificação e priorização).

### 4.6. Automação do primeiro atendimento via WhatsApp
* **Situação:** A migração do contato inicial telefônico para WhatsApp (circuitos únicos) estava bloqueada na integração.
* **Tarefa:** Concluir o fluxo automatizado e acompanhar a adoção.
* **Ação:** Atuei em conjunto na integração legado–WhatsApp (consulta, início da conversa, coleta e registro no chamado) e criei individualmente o dashboard em Power BI.
* **Resultado:** Evolução acompanhada de ~100 para cerca de 4.000 clientes até a última etapa monitorada.

### 4.7. Análise de qualidade da experiência de internet em roaming internacional
* **Situação:** A gerência precisava comparar a qualidade de dados móveis no exterior com o padrão do Brasil.
* **Tarefa:** Consolidar uso e qualidade de rede (3G, 4G e 5G) em visão analítica.
* **Ação:** Implementei scripts Python para limpeza e cruzamento, dashboard em Power BI e geração automatizada de arquivo Excel.
* **Resultado:** Entrega recorrente de indicadores comparativos e planilhas no formato solicitado pela gestão.

### 4.8. Inteligência operacional e priorização de ativações — projeto para um dos maiores bancos do Brasil
* **Situação:** O faturamento (~4.000 circuitos em ~130 agências) dependia da ativação de todos os pontos da agência, mas o cadastro seguia ordem de chegada.
* **Tarefa:** Priorizar dinamicamente o último circuito pendente de cada agência.
* **Ação:** Criei regras resilientes em DAX para planilha compartilhada tolerante a alterações estruturais e painéis integrados ao cadastro/monitoramento.
* **Resultado:** Avanço de 5 agências iniciais para cerca de 70%–80% em menos de um mês (denominador exato pendente de validação).

### 4.9. Automação de sincronização entre plataformas 3.0 e legada — projeto para um dos maiores bancos do Brasil
* **Situação:** No pico do projeto para um dos maiores bancos do Brasil (fila de 1.000–1.500 ordens ante 100–150/dia habituais), operadores precisavam lançar os mesmos dados em duas versões.
* **Tarefa:** Eliminar a digitação duplicada entre a plataforma 3.0 e a legada.
* **Ação:** Desenvolvi script em Python para ler registros da versão 3.0 e replicar automaticamente os novos cadastros na plataforma legada.
* **Resultado:** Redução de retrabalho manual e suporte à absorção do pico operacional.

### 4.10. Sustentação de relatórios e indicadores da área
* **Situação:** Ausências de colega exigiam manter relatórios recorrentes e indicadores estratégicos da área sem interrupção.
* **Tarefa:** Garantir continuidade operacional de consultas, atualizações e painéis (incluindo Handset).
* **Ação:** Executei consultas em bancos de dados, atualizei dashboards e sustentei as rotinas durante a cobertura.
* **Resultado:** Continuidade das entregas da área sem ruptura (banco/linguagem não especificados no documento).

### 4.11. Atualização automatizada da base de monitoramento e recuperação do Dying Gasp
* **Situação:** A base da plataforma de monitoramento estava defasada havia 2–3 anos, impedindo detectar alarmes *Dying Gasp* (queda de energia).
* **Tarefa:** Atualizar milhares de pontos em lote sem acesso direto ao banco.
* **Ação:** Mapeei endpoints internos da aplicação web e implementei automação em Python via requisições HTTP/JSON com detecção recorrente.
* **Resultado:** Mais de 13 mil pontos na primeira atualização e cerca de 50 mil ao final (cobertura próxima de 100% a validar), recuperando o registro de *Dying Gasp*.

### 4.12. Implantação e sustentação de ambiente n8n on-premises
* **Situação:** A equipe queria testar fluxos visuais de automação em infraestrutura própria.
* **Tarefa:** Disponibilizar e manter o ambiente para experimentação interna e de parceiro.
* **Ação:** Subi o n8n em contêiner em VM on-premises, fiz protótipos pontuais e dei suporte básico de disponibilidade.
* **Resultado:** Ambiente ativo para testes da equipe, mantendo Python como ferramenta principal.

### 4.13. Automação do cadastro de pop-ups informativos para triagem de tickets
* **Situação:** O cadastro de avisos/pop-ups para condições específicas de circuito na triagem era manual.
* **Tarefa:** Automatizar e padronizar o registro desses avisos.
* **Ação:** Traduzi as regras de circuito em automação integrada ao sistema corporativo.
* **Resultado:** Substituição do lançamento manual por rotina automatizada (sem métricas numéricas informadas).

### 4.14. Classificação automática de ordens internas e identificação de pendências
* **Situação:** Analistas precisavam verificar manualmente se ordens internas tinham dados completos ou exigiam devolução.
* **Tarefa:** Automatizar a triagem de completude e prontidão para cadastro.
* **Ação:** Implementei regras de negócio em Python integradas a legados e expus a classificação no portal operacional.
* **Resultado:** Apoio objetivo à decisão entre executar o cadastro ou devolver a ordem para correção.

### 4.15. Integração aprofundada com sistemas legados — competência transversal
* **Situação:** Sistemas corporativos frequentemente não dispunham de APIs oficiais ou documentação para automação.
* **Tarefa:** Viabilizar extração, consulta, cadastro e sincronização entre plataformas.
* **Ação:** Investiguei aplicações, mapeei endpoints internos (HTTP/JSON) e usei Selenium, BeautifulSoup e XPath quando necessário.
* **Resultado:** Base técnica reutilizável disseminada para outras equipes e coordenações.

### 4.16. Concepção e desenvolvimento do NOC Agêntico — AIOps
* **Situação:** Em março de 2026, o MTTR podia chegar a ~240 minutos e exigia abrir 10 a 15 sistemas por ticket.
* **Tarefa:** Centralizar dados e aplicar IA para diagnóstico assistido e evolução agêntica.
* **Ação:** Construí individualmente o MVP (CSV/Excel) e evoluí a arquitetura com FastAPI, RabbitMQ, PostgreSQL/JSONB, Redis, Qdrant, Neo4j, RAG híbrido, LangGraph, MCP, Function Calling, guardrails, HITL, React, Docker, Kubernetes, Prometheus e Grafana.
* **Resultado:** 40+ usuários diários, diagnóstico reduzido a poucos minutos (<10 s usual; ~30 s em picos de ~1.000 tickets), 97%–99% de aprovação e ~20% sem intervenção humana (meta de 60% no roadmap).

### 4.17. MVP de plataforma de dados inspirada no Databricks, com código aberto
* **Situação:** A área buscava consolidar dados do NOC e permitir consultas em linguagem natural sem licenças comerciais.
* **Tarefa:** Estruturar e iniciar um MVP de arquitetura unificada open-source.
* **Ação:** Concebi a proposta arquitetural e iniciei a exploração com foco em componentes abertos.
* **Resultado:** Iniciativa aprovada e iniciada antes do desligamento, porém não concluída nem em produção.

### 4.18. Desenvolvimento e manutenção de sistema de cadastro e consulta de estações — Rede Fixa
* **Situação:** Na atuação anterior como Técnico de Rede Fixa, havia necessidade de consultar cadastros e dados de alarmes das estações.
* **Tarefa:** Construir e atualizar ferramenta de apoio operacional.
* **Ação:** Desenvolvi e mantive o sistema de consulta e alimentação de dados das estações.
* **Resultado:** Continuidade de uso pelas equipes mesmo após minha transferência para outra área (detalhes técnicos pendentes).

### 4.19. Reengenharia de automação e validação de conformidade contratual de ordens de serviço
* **Situação:** Durante férias de colega (com acesso bloqueado e scripts incompletos), era preciso auditar ~3 mil estações e 7 mil+ campos de parceira (meta de 95%; ~70% na 1ª apuração).
* **Tarefa:** Manter relatórios semanais e sustentar a validação contratual.
* **Ação:** Investiguei a lógica e reescrevi integralmente a automação de validação.
* **Resultado:** Entregas semanais preservadas e versão reescrita adotada como padrão após o retorno do colega.