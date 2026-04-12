# Engenharia de IA

## Sua jornada rumo à proficiência técnica começa agora

> **Nota de Visualização:** Se você estiver utilizando o **Cursor**, clique com o botão direito no arquivo no Explorer (à esquerda) e selecione **"Open preview"** para visualizar a renderização completa do Markdown.

É uma satisfação receber você nesta trilha de especialização. Ao longo do curso, desenvolveremos arquiteturas robustas e projetos de alta complexidade. Algumas etapas focarão em fundamentos sólidos, outras apresentarão desafios de nível sênior; todas foram projetadas para elevar seu patamar técnico. Os projetos são incrementais, garantindo que cada nova habilidade se fundamente na anterior. Prepare-se para um aprendizado intenso e recompensador.

### Pré-requisitos e Networking

Quero que você atinja a excelência na execução deste curso. Se encontrar gargalos técnicos ou tiver sugestões de melhoria na didática, entre em contato pelo meu e-mail contato@santsoft.com.

Fortalecer o ecossistema profissional é fundamental. Conecte-se comigo para expandirmos nossa rede de engenharia de IA:

  * **LinkedIn:** [linkedin.com/in/santclear/](https://www.linkedin.com/in/santclear)

-----

## 🚀 Guia de Inferência Imediata

### Implementação Local: Llama 3.2 (Versão Estável)

> **Atenção:** Priorize o uso do **Llama 3.2**. O modelo Llama 3.3 (70B) demanda hardware de classe enterprise e não é recomendado para execuções domésticas padrão devido à sua alta contagem de parâmetros.

Iniciaremos a experiência prática com o **Ollama** para viabilizar a inferência imediata:

1.  **Instalação:** Baixe o binário em [ollama.com](https://ollama.com). *Nota: Usuários Windows podem necessitar de privilégios de administrador.*
2.  **Acesso ao Terminal:** \* **Windows:** Prompt de Comando ou PowerShell (`Win + R`, digite `cmd` e `Enter`).
      * **Mac:** Terminal (`Applications > Utilities > Terminal`).
3.  **Execução do Modelo:**
    Execute o comando abaixo para instanciar o modelo:
    ```bash
    ollama run llama3.2
    ```
    *Para sistemas com restrição de memória (VRAM), utilize a versão otimizada:* `ollama run llama3.2:1b`.
4.  **Troubleshooting:** Caso a conexão falhe, instancie o servidor manualmente em uma nova janela de terminal com `ollama serve` e repita o passo 3.
5.  **Alternativa em Cloud (Serverless):** Se houver limitações de hardware local, utilize nossa infraestrutura no **Google Colab** (exige conta Google).

-----

## Nota sobre IA Agêntica e Ferramentas Auxiliares

Há uma aula onde realizaremos um *deep dive* no **Claude Code**. Esta é uma ferramenta de codificação agêntica de ponta, similar ao **Cursor**.

  * **Documentação Oficial:** [Claude Code Quickstart](https://docs.claude.com/en/docs/claude-code/quickstart).

-----

## Diretrizes de Configuração do Ambiente

Após validarmos a execução via Ollama, prosseguiremos para a estruturação completa do ambiente de desenvolvimento. Estes guias foram elaborados para serem resilientes a erros, mas não hesite em me acionar em caso de exceções inesperadas.

  * **Documentação de Setup:** [Instruções para Múltiplas Plataformas](configuracao/CONFIGURACAO.md)

-----

### Gestão de Custos de API (Opcional e Otimizada)

Durante o curso, exploraremos os **Frontier Models** (modelos de fronteira). O uso dessas APIs pode gerar custos nominais (na escala de centavos). Priorizamos o custo-benefício, e sempre fornecerei alternativas *open source* ou gratuitas.

  * **Provisionamento:** Provedores como OpenAI podem exigir um depósito mínimo (aprox. $5). Consumiremos apenas uma pequena fração desse valor ao longo de 8 semanas.
  * **Investimento Opcional:** Na **Semana 7**, caso deseje resultados de altíssima fidelidade em seus projetos personalizados, há a opção de escalar o uso (investimento sugerido de $10), porém o foco total permanece no aprendizado técnico, independentemente do gasto.

#### Alternativas Gratuitas

Consulte o **[Guia 9](https://www.google.com/search?q=guides/09_ai_apis_and_ollama.ipynb)** no diretório de guias para obter os notebooks de integração com **Gemini, OpenRouter** e instâncias locais via **Ollama**.

-----

### Estrutura do Repositório

O projeto é organizado modularmente por semanas. A complexidade evolui até a construção de uma **Solução de IA Agêntica Autônoma** na **Semana 8**.

1.  Realize o setup completo.
2.  Acesse o diretório `Week 1`.
3.  Inicie os notebooks.

-----

### Metodologia: Implementação Baseada em Ação

O princípio fundamental desta disciplina é: **A proficiência técnica é alcançada através da prática (Learning by Doing).**

  * **Dinâmica das Aulas:** Em vez de digitar cada linha em tempo real, focamos na análise de resultados e na inspeção profunda de objetos.
  * **Sua Tarefa:** Executar cada célula, analisar as saídas e, fundamentalmente, **estressar o código**. Altere parâmetros, modifique funções e personalize as soluções.
  * **Contribuição Social (Open Source):** Encorajo o envio de **Pull Requests** com suas soluções para os desafios propostos. Suas contribuições serão revisadas, compartilhadas com a comunidade e você receberá o devido reconhecimento no GitHub.

-----

### Infraestrutura de Hardware e GPU (Semana 3 em diante)

A partir do terceiro módulo, utilizaremos o **Google Colab** para aproveitar a aceleração via GPU, essencial para tarefas de fine-tuning e inferência pesada. O nível gratuito é suficiente para a conclusão dos projetos.

  * **Configuração:** [Google Colab](https://colab.research.google.com/)
  * **Acesso:** Links diretos para os laboratórios estão disponíveis nos diretórios das Semanas 3 e 7.

### Monitoramento de Consumo

Mantenha o controle financeiro dos seus projetos através dos dashboards de uso:

  * **OpenAI:** [Usage Dashboard](https://platform.openai.com/usage)
  * **Anthropic:** [Cost Settings](https://console.anthropic.com/settings/cost)

**Estratégias de Economia:**

  * **OpenAI:** Utilize preferencialmente o modelo `gpt-4.1-nano` (ou equivalente de entrada).
  * **Anthropic:** Utilize o `claude-3-haiku-20240307` para otimização de custos.

Estou à disposição para auxiliá-lo nesta jornada de engenharia. Mal posso esperar para ver as soluções que você irá construir.