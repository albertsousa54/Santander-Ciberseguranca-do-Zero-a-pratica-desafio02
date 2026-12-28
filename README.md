# 🛡️ Malware Lab | Simulações Seguras e Conscientização em Segurança Cibernética

> **Entender as ameaças é o primeiro passo para preveni-las.** Este projeto educacional estuda ransomware e keyloggers por meio de documentação, exemplos controlados e orientações práticas de defesa, com ênfase na conscientização dos usuários.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow) ![Python](https://img.shields.io/badge/Python-3.x-blue) ![Uso](https://img.shields.io/badge/uso-educacional-green)

## 📑 Sumário

1. [Visão geral](#-visão-geral)
2. [Justificativa e fator humano](#-justificativa-e-fator-humano)
3. [Objetivos](#-objetivos)
4. [Escopo e limites éticos](#-escopo-e-limites-éticos)
5. [Ameaças estudadas](#-ameaças-estudadas)
6. [Estrutura do repositório](#-estrutura-do-repositório)
7. [Metodologia e laboratório](#-metodologia-e-laboratório)
8. [Execução e evidências](#-execução-e-evidências)
9. [Prevenção e resposta](#-prevenção-e-resposta)
10. [Conscientização dos usuários](#-conscientização-dos-usuários)
11. [Resultados e critérios de avaliação](#-resultados-e-critérios-de-avaliação)
12. [Limitações](#-limitações)
13. [Referências](#-referências)
14. [Autoria e licença](#-autoria-e-licença)

## 🔎 Visão geral

O **Malware Lab** é um projeto de aprendizagem em segurança da informação desenvolvido para um desafio prático com Python. Seu propósito é explicar o funcionamento e os impactos de duas categorias de ameaças, **ransomware** e **keylogger**, sem executar atividades invasivas em sistemas reais.

A proposta combina três dimensões:

- **Compreensão técnica:** reconhecer o comportamento e os riscos de cada ameaça.
- **Experimentação segura:** observar simulações limitadas a dados fictícios e interfaces de teste.
- **Educação preventiva:** traduzir os aprendizados em hábitos concretos de proteção digital.

**Estado atual:** documentação inicial preparada. Os scripts, capturas de tela e resultados de testes serão incorporados conforme forem implementados e validados. Nenhum teste é declarado como concluído nesta versão.

## 🧠 Justificativa e fator humano

Medidas técnicas são essenciais, mas a segurança também depende de decisões cotidianas: avaliar a procedência de arquivos, reconhecer mensagens suspeitas, proteger credenciais e comunicar incidentes rapidamente.

Um treinamento eficaz não deve culpar a vítima. Deve criar condições para que as pessoas **identifiquem riscos, tenham canais seguros de reporte e saibam como agir**. A pesquisa do NIST sobre phishing destaca a importância de considerar o contexto do usuário e a dificuldade real de reconhecer mensagens fraudulentas (ver [referências](#-referências)).

> **Mensagem-chave:** segurança digital é uma responsabilidade compartilhada entre pessoas, processos e tecnologia.

## 🎯 Objetivos

### Objetivo geral

Investigar, documentar e demonstrar de forma segura conceitos associados a ransomware e keyloggers, conectando os experimentos a estratégias de prevenção e conscientização.

### Objetivos específicos

- Descrever características, objetivos e impactos de cada ameaça.
- Diferenciar uma simulação educacional de um malware real.
- Construir e validar demonstrações restritas a um laboratório autorizado.
- Registrar entradas, saídas, observações e limitações de cada experimento.
- Apresentar controles de proteção, detecção, resposta e recuperação.
- Produzir um checklist acessível a usuários não técnicos.
- Publicar documentação reproduzível e transparente no GitHub.

## ⚖️ Escopo e limites éticos

**Uso exclusivamente educacional e autorizado.** As demonstrações devem respeitar os seguintes limites:

1. Utilizar apenas arquivos fictícios criados para o laboratório.
2. Não acessar arquivos pessoais, diretórios externos ou dados de terceiros.
3. Não executar captura global de teclado, monitoramento oculto ou coleta sem consentimento.
4. Não transmitir registros de digitação, senhas ou informações sensíveis por e-mail ou rede.
5. Não implementar persistência, ocultação, evasão de antivírus ou propagação.
6. Interromper o teste se houver comportamento inesperado e preservar evidências sem expor dados privados.
7. Nunca executar amostras reais de malware neste projeto.

**Adaptação didática:** embora o desafio original mencione furtividade e envio automático de registros de teclas, essas funcionalidades serão **explicadas conceitualmente**, não implementadas. A simulação de teclado ficará restrita a uma janela própria, com participação voluntária e dados fictícios.

## 🦠 Ameaças estudadas

### 1. Ransomware

Ransomware é uma categoria de malware que pode tornar dados ou sistemas indisponíveis, frequentemente associada a exigências de pagamento. Alguns incidentes também envolvem ameaças de divulgação de informações roubadas. A [CISA](https://www.cisa.gov/stopransomware) descreve essas características e recomenda medidas de prevenção e recuperação.

**Cenário didático:** um conjunto pequeno de arquivos de texto fictícios é preparado em uma pasta exclusiva. A demonstração, quando implementada, transformará cópias desses arquivos, exibirá uma mensagem de resgate **claramente fictícia** e permitirá restaurar os dados de teste.

**O que observar:**
- Estado dos arquivos antes e depois da simulação.
- Impacto na disponibilidade da informação.
- Diferença entre criptografia legítima e uso malicioso da criptografia.
- Importância de cópias de segurança e de um plano de recuperação.

**Critérios de segurança:** caminhos restritos, ausência de varredura do disco, confirmação explícita antes da operação e restauração verificável dos arquivos fictícios.

### 2. Keylogger

Keylogging é a técnica de registrar entradas de teclado; quando usada de maneira maliciosa, pode expor credenciais e outras informações. A técnica é catalogada pela [CISA/MITRE ATT&CK como T1056.001](https://www.cisa.gov/eviction-strategies-tool/info-attack/T1056.001).

**Cenário didático:** uma interface local informa claramente que está em modo de demonstração. O participante digita apenas uma frase fictícia em um campo específico e escolhe registrar ou apagar esse conteúdo.

**O que observar:**
- Como dados digitados podem se tornar sensíveis.
- Por que senhas e informações pessoais não devem ser usadas no laboratório.
- Diferença entre uma entrada voluntária em formulário e captura clandestina de teclado.
- Como autenticação multifator, proteção do dispositivo e atenção a downloads reduzem riscos.

**Critérios de segurança:** sem captura fora da janela, sem execução oculta, sem transmissão de dados e sem armazenamento de credenciais reais.

## 📁 Estrutura do repositório

Estrutura **planejada** (arquivos além deste README podem ainda não existir):

```text
malware-lab-cybersecurity/
├── README.md
├── LICENSE                       # a definir
├── requirements.txt              # dependências após implementação
├── docs/
│   ├── 01-introducao.md
│   ├── 02-ransomware.md
│   ├── 03-keylogger.md
│   ├── 04-ambiente-controlado.md
│   ├── 05-prevencao-e-defesa.md
│   ├── 06-conscientizacao.md
│   ├── 07-boas-praticas.md
│   └── 08-conclusao.md
├── scripts/
│   ├── ransomware_simulado.py    # planejado
│   └── keylogger_simulado.py     # planejado
├── laboratorio/
│   └── arquivos_teste/           # somente dados fictícios
└── images/                       # capturas sem dados pessoais
```

## 🔬 Metodologia e laboratório

A abordagem é **descritiva, experimental e educativa**, organizada em cinco fases:

1. **Pesquisa:** leitura de referências confiáveis e definição dos conceitos.
2. **Preparação:** criação de ambiente isolado e dados artificiais.
3. **Simulação:** execução manual de exemplos seguros e limitados.
4. **Observação:** comparação de entradas e saídas, com capturas de tela.
5. **Reflexão:** associação dos resultados a controles técnicos e comportamentos preventivos.

### Pré-requisitos planejados

- Python 3 instalado localmente.
- Editor de código, como VS Code, ou terminal.
- Ambiente de teste separado de arquivos pessoais, preferencialmente uma máquina virtual.
- Git para versionamento e conta GitHub para publicação.

### Preparação básica

```bash
python --version
python -m venv .venv
```

Ative o ambiente virtual conforme seu sistema operacional. As dependências e os comandos específicos de execução dos scripts serão adicionados **após sua implementação e validação**. Não execute comandos de exemplos desconhecidos fora do laboratório.

### Registro de cada experimento

Para cada simulação, documentar:

| Campo | O que registrar |
|---|---|
| Identificação | Nome e objetivo do teste |
| Ambiente | Sistema, versão do Python e isolamento utilizado |
| Dados | Arquivos ou textos fictícios empregados |
| Procedimento | Etapas autorizadas e executadas |
| Evidências | Capturas de tela sem informações pessoais |
| Resultado | Comportamento observado, não presumido |
| Limitações | O que a simulação não representa |
| Aprendizado | Relação com defesa e conscientização |

## ▶️ Execução e evidências

**Ainda não há instruções executáveis específicas dos dois scripts**, pois eles fazem parte das próximas etapas do projeto. Quando estiverem disponíveis, esta seção incluirá:

- Comando exato para cada demonstração.
- Descrição dos arquivos de entrada e saída.
- Passos para restaurar e limpar os dados fictícios.
- Resultado esperado e resultado efetivamente observado.
- Capturas organizadas em `images/`.

**Checklist antes de qualquer execução:**

- [ ] Estou usando somente dados artificiais.
- [ ] O diretório de teste foi conferido.
- [ ] Não há dados pessoais ou credenciais na entrada.
- [ ] O programa não utiliza captura global ou comunicação externa.
- [ ] Tenho cópia dos dados de teste e forma de desfazer a simulação.
- [ ] Posso interromper a execução com segurança.

## 🛡️ Prevenção e resposta

A proteção deve combinar controles complementares, e não depender de uma única ferramenta.

| Medida | Finalidade prática |
|---|---|
| Atualizações | Corrigir vulnerabilidades conhecidas em sistemas e aplicativos. |
| Antivírus/EDR | Ajudar a detectar e responder a comportamentos suspeitos. |
| Firewall | Restringir conexões conforme regras apropriadas. |
| Privilégio mínimo | Limitar o impacto de contas e processos comprometidos. |
| Autenticação multifator | Adicionar proteção às contas além da senha. |
| Backups isolados e testados | Apoiar a recuperação após perda ou indisponibilidade de dados. |
| Sandboxing | Analisar software suspeito em ambiente separado e autorizado. |
| Educação contínua | Fortalecer reconhecimento, verificação e reporte de ameaças. |

### Se houver suspeita de incidente real

1. Pare de interagir com o arquivo ou aplicativo suspeito.
2. Comunique imediatamente a equipe responsável ou o suporte de confiança.
3. Siga o procedimento de resposta da organização; não tente investigar por conta própria em um equipamento corporativo.
4. Se houver suspeita de credenciais comprometidas, utilize um dispositivo confiável para protegê-las, com orientação da equipe responsável.
5. Preserve informações úteis, como horário e descrição do ocorrido, sem compartilhar dados sensíveis publicamente.

Para ransomware, a CISA recomenda práticas de preparação, prevenção, resposta e recuperação em seu [guia oficial](https://www.cisa.gov/resources-tools/resources/stopransomware-guide).

## 📣 Conscientização dos usuários

### Por que esta seção é central?

Uma pessoa pode receber uma mensagem aparentemente legítima, enfrentar pressão de tempo e tomar uma decisão arriscada. A resposta não deve ser simplesmente pedir “mais atenção”, mas **oferecer treinamento, processos de verificação e canais de ajuda fáceis de usar**.

### Sinais de alerta no cotidiano

- Mensagens que exigem ação imediata e ameaçam consequências.
- Pedidos inesperados de senha, código de autenticação ou pagamento.
- Links cujo destino não corresponde ao serviço esperado.
- Anexos ou instaladores não solicitados.
- Solicitações incomuns atribuídas a colegas, bancos ou suporte técnico.

**Atenção:** um único sinal não prova fraude; na dúvida, confirme a solicitação por um canal independente e conhecido.

### Hábitos que queremos incentivar

**Antes de clicar:** pause, confira o contexto e verifique o remetente por outro canal quando necessário.

**Antes de instalar:** procure a fonte oficial, avalie a necessidade do programa e mantenha as proteções ativas.

**Ao criar contas:** use senhas únicas, preferencialmente gerenciadas por um gerenciador de senhas, e habilite autenticação multifator.

**Ao lidar com dados:** evite compartilhar informações pessoais desnecessárias e faça cópias de segurança adequadas.

**Ao suspeitar de um golpe:** reporte cedo. A comunicação rápida deve ser incentivada, sem constrangimento ou punição automática por erros honestos.

### Três situações para discussão

**Situação A: “Sua encomenda está retida”.** Uma mensagem pede acesso urgente a um link. **Pergunta:** como verificar a entrega sem usar o link recebido?

**Situação B: “Instale esta atualização agora”.** Um aviso inesperado oferece um programa fora do canal oficial. **Pergunta:** onde confirmar a legitimidade da atualização?

**Situação C: “Envie o código recebido por SMS”.** Alguém se apresenta como suporte e solicita um código de autenticação. **Pergunta:** por que não devemos fornecer esse código?

### Miniatividade de conscientização

Após ler os cenários, o participante deve conseguir:

- Identificar pelo menos um indício de risco em cada situação.
- Indicar um canal independente de verificação.
- Descrever como reportaria uma suspeita.
- Explicar por que medidas técnicas e atitudes humanas se complementam.

**Avaliação sugerida:** utilizar respostas antes e depois da orientação, sem coletar nomes ou credenciais. Observar evolução da capacidade de explicar decisões, não apenas a quantidade de acertos.

### Mensagem para compartilhar

> **Desconfie de urgências inesperadas. Verifique antes de agir. Proteja suas contas. E, se algo parecer errado, peça ajuda rapidamente.**

## 📊 Resultados e critérios de avaliação

### Entregas previstas

- [x] README inicial detalhado.
- [ ] Documentação temática em `docs/`.
- [ ] Simulação segura de ransomware em arquivos fictícios.
- [ ] Simulação de digitação voluntária em janela local.
- [ ] Evidências visuais dos testes.
- [ ] Registro dos resultados reais e limitações.
- [ ] Revisão final e publicação do repositório.

### Critérios de sucesso

O projeto será considerado concluído quando:

1. A documentação explicar claramente as duas ameaças.
2. Os exemplos forem executados apenas dentro dos limites definidos.
3. Cada teste tiver evidências e resultados reproduzíveis.
4. As orientações de prevenção forem compreensíveis para pessoas não técnicas.
5. Não houver segredos, dados pessoais ou conteúdo invasivo no repositório público.

## 🚧 Limitações

- As simulações não reproduzem todas as técnicas de malwares reais.
- Resultados de laboratório não demonstram a eficácia de um antivírus ou produto específico.
- A demonstração de keylogging não captura teclas fora da interface voluntária.
- A demonstração de ransomware não afeta documentos reais nem realiza extorsão.
- A documentação não substitui treinamento formal, análise de riscos ou resposta profissional a incidentes.

## 📚 Referências

Fontes institucionais para aprofundamento e validação conceitual:

1. **CISA.** [Stop Ransomware](https://www.cisa.gov/stopransomware). Conceitos, backups e práticas de proteção.
2. **CISA.** [#StopRansomware Guide](https://www.cisa.gov/resources-tools/resources/stopransomware-guide). Preparação, prevenção, resposta e recuperação.
3. **CISA / MITRE ATT&CK.** [Keylogging (T1056.001)](https://www.cisa.gov/eviction-strategies-tool/info-attack/T1056.001). Descrição da técnica de captura de entradas.
4. **NIST.** [NIST Phish Scale User Guide (TN 2276)](https://csrc.nist.gov/pubs/tn/2276/final). Contexto humano e avaliação de dificuldade em treinamentos de phishing.
5. **NIST.** [Human-Centered Cybersecurity: Phishing](https://csrc.nist.gov/Projects/human-centered-cybersecurity/research-areas/phishing). Pesquisa sobre comportamento e conscientização.

## 👤 Autoria

**Autor(a):** https://github.com/albertsousa54  

---

**Conclusão:** o objetivo deste laboratório não é ensinar a prejudicar sistemas, mas **entender ameaças para tomar decisões melhores, reduzir riscos e fortalecer uma cultura de segurança**.
