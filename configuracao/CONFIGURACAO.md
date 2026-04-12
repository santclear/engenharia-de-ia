# Engenharia de IA

## Configuração de Ambiente: PC, macOS e Linux

Este guia estabelece o processo de configuração.

> **Nota Operacional:** Caso esteja visualizando este documento no Cursor, utilize a opção *"Open preview"* no Explorer para acessar a renderização formatada em Markdown.

---

## Introdução

A configuração de um ambiente de desenvolvimento para aplicações com LLMs envolve múltiplas camadas de dependências e integração de ferramentas. Embora o fluxo descrito seja validado para a maioria dos cenários, variações de sistema podem introduzir inconsistências.

Em caso de falhas, recomenda-se contato direto para suporte:

* E-mail: [contato@santsoft.com](mailto:contato@santsoft.com)
* LinkedIn: [linkedin.com/in/santclear](https://www.linkedin.com/in/santclear)

O objetivo é minimizar o tempo de bloqueio operacional (*setup friction*) e garantir que o ambiente esteja funcional o mais rapidamente possível.

---

## 0. Diagnóstico Preventivo: Principais Pontos de Falha

Esta seção aborda os fatores mais recorrentes que impactam negativamente o processo de configuração.

> **Importante:** A negligência destes pontos é responsável pela maioria dos erros reportados em ambientes de desenvolvimento.

1. **Permissões no Windows (PC):**
   Problemas relacionados a execução de scripts ou instalação de dependências geralmente estão ligados a permissões de sistema. Consulte o guia:
   [manuais/permissoes-windows.md](manuais/permissoes-windows.md)

2. **Interferência de Segurança (Antivírus / Firewall / VPN):**
   Esses mecanismos podem bloquear downloads ou conexões externas. Recomenda-se desativação temporária para diagnóstico. Testes com hotspot móvel podem isolar problemas de rede.

3. **Limitação de Path no Windows (260 caracteres):**
   Restrição estrutural do sistema de arquivos. Solução detalhada:
   [manuais/limitacao-path-windows.md](manuais/limitacao-path-windows.md)

4. **Dependências de Build (Windows):**
   Ambientes sem histórico em Data Science podem exigir instalação do Microsoft Build Tools:
   [manuais/dependencias-build-windows.md](manuais/dependencias-build-windows.md)
   Alternativa: [https://github.com/bycloudai/InstallVSBuildToolsWindows](https://github.com/bycloudai/InstallVSBuildToolsWindows)

5. **Ferramentas de Desenvolvimento (macOS):**
   Instalação do XCode Command Line Tools pode ser necessária:
   [manuais/ferramentas-desenvolvimento-macos.md](manuais/ferramentas-desenvolvimento-macos.md)

---

## 1. Setup Inicial: Git, Estrutura de Projeto e Cursor

Esta etapa estabelece a base do ambiente de desenvolvimento e difere entre plataformas.

---

### 1.1 Ambiente Windows (PC)

#### 1.1.1 Instalação do Git

* Abrir PowerShell
* Executar:

```bash
git
```

* Em caso de erro, instalar via:
  [https://git-scm.com/download/win](https://git-scm.com/download/win)

#### 1.1.2 Estrutura de Diretório

```bash
mkdir projects
cd projects
```

> **Boas práticas:** Evitar diretórios sincronizados (ex: OneDrive) para prevenir conflitos de I/O.

#### 1.1.3 Clonagem do Repositório

```bash
git clone https://github.com/santclear/engenharia-de-ia.git
cd engenharia-de-ia
```

Caso ocorra erro de path longo:

```bash
git config --system core.longpaths true
```

#### 1.1.4 Instalação e Configuração do Cursor

Download: [https://cursor.com](https://cursor.com)

* Abrir o projeto `engenharia-de-ia`
* Confirmar carregamento correto no workspace

---

### 1.2 Ambiente macOS / Linux

#### 1.2.1 Verificação do Git

```bash
git --version
```

#### 1.2.2 Estrutura de Diretório

```bash
mkdir projects
cd projects
```

#### 1.2.3 Clonagem

```bash
git clone https://github.com/santclear/engenharia-de-ia.git
cd engenharia-de-ia
```

#### 1.2.4 Cursor

Download: [https://cursor.com](https://cursor.com)

Abrir o diretório do projeto conforme descrito anteriormente.

---

## 2. Gerenciamento de Dependências com uv

O **uv** é adotado como gerenciador de pacotes principal devido à sua performance e confiabilidade no ecossistema de Data Science.

#### 2.1 Verificação

```bash
uv --version
```

#### 2.2 Instalação

[https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)

> Recomenda-se o método *Standalone Installer*.

Após instalação, reiniciar o terminal.

#### 2.3 Sincronização do Ambiente

```bash
uv self update
uv sync
```

#### 2.4 Operação

* Instalação de pacotes:

```bash
uv add pacote
```

* Execução:

```bash
uv run script.py
```

> **Observação:** Não há necessidade de ativação manual de ambiente virtual.

---

## 3. Configuração Opcional: OpenAI

Alternativa sem custo disponível no Guia 9.

Acesse: [https://platform.openai.com](https://platform.openai.com)

Fluxo:

* Criar conta
* Configurar billing (recomendado: crédito pré-pago)
* Gerar API Key

---

## 4. Configuração de Variáveis de Ambiente (.env)

Esta etapa é crítica para integração com APIs externas.

#### 4.1 Criação

Arquivo obrigatório na raiz do projeto:

```
.env
```

> **Restrição:** O nome deve ser exatamente `.env`.

#### 4.2 Definição

```
OPENAI_API_KEY=your_api_key_here
```

Salvar o arquivo após edição.

> Indicador visual no Cursor (ícone de alerta) é esperado e não representa erro.

---

## 5. Finalização: Extensões e Execução Inicial

#### 5.1 Instalação de Extensões

* Python (ms-python / anysphere)
* Jupyter (ms-toolsai)

#### 5.2 Execução

Abrir:

```
week1/day1.ipynb
```

Selecionar Kernel:

```
.venv (Python 3.12.x)
```

---

## Conclusão

Ambiente configurado com sucesso. A partir deste ponto, o foco transita de setup para desenvolvimento aplicado com LLMs.

---

## Nota Técnica Adicional

No início do curso, será demonstrada a ferramenta **Claude Code**, desenvolvida pela Anthropic, como exemplo de sistemas de IA agêntica.

Guia oficial:
[https://docs.claude.com/en/docs/claude-code/quickstart](https://docs.claude.com/en/docs/claude-code/quickstart)

> Esta ferramenta é apresentada apenas como referência conceitual, não sendo parte central do stack utilizado no curso.
