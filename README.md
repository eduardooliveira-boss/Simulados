# 📐 Simulado SAEB • Matemática 5º Ano (Versão 2.2)

Aplicação web interativa e responsiva desenvolvida para auxiliar estudantes do **5º ano do Ensino Fundamental** na preparação para a avaliação do **SAEB** em Matemática, acompanhada de um painel administrativo para o professor.

---

## 📂 Estrutura do Repositório

O projeto é composto por **3 arquivos principais** na raiz do repositório, projetados para funcionar em harmonia no **GitHub Pages**:

| Arquivo | Acesso | Descrição |
| :--- | :--- | :--- |
| **`index.html`** | Público (Estudantes) | Aplicativo principal do simulado. Carrega as questões de `questoes.json`, sorteia de **5 a 15 questões** variadas por tema, embaralha alternativas, exibe figuras geométricas em SVG e apresenta correção comentada e plano de estudos ao final. |
| **`admin.html`** | Restrito (Professor) | Painel de gestão pedagógica com proteção opcional por **PIN numérico**. Permite visualizar indicadores de desempenho, gráficos por descritor, exportar relatórios em CSV, cadastrar novas questões e baixar o arquivo `questoes.json` atualizado. |
| **`questoes.json`** | Fonte Única de Dados | Banco estruturado com as questões de Matemática alinhadas à matriz de referência do SAEB (Espaço e Forma, Grandezas e Medidas, Números e Operações e Tratamento da Informação). |

---

## 🚀 Como Publicar no GitHub Pages

1. Faça o upload dos três arquivos (`index.html`, `admin.html` e `questoes.json`) na **pasta raiz** do seu repositório no GitHub.
2. Acesse **Settings** (Configurações) → **Pages** no menu lateral do repositório.
3. Em **Build and deployment**, selecione:
   * **Source:** `Deploy from a branch`
   * **Branch:** `main` (pasta `/root`) e clique em **Save**.
4. Após alguns instantes, o GitHub disponibilizará os dois endereços:
   * **Link para os alunos:** `https://seu-usuario.github.io/nome-do-repositorio/`
   * **Link do painel do professor:** `https://seu-usuario.github.io/nome-do-repositorio/admin.html`

> **Dica de segurança:** Ao abrir o `admin.html` pela primeira vez, clique no botão **🔐 PIN** no canto superior direito para cadastrar uma senha numérica de bloqueio.

---

## 🔄 Fluxo de Atualização do Banco de Questões

Para adicionar ou remover questões sem precisar editar código HTML:

1. Abra o painel **`admin.html`** no navegador.
2. Utilize a aba **➕ Adicionar / Importar** para cadastrar novas questões ou a aba **📚 Banco de Questões** para gerenciar as existentes.
3. Clique no botão **📥 Baixar questoes.json**.
4. No GitHub, substitua o arquivo `questoes.json` antigo pelo arquivo recém-baixado.
5. Assim que o GitHub Pages atualizar, todos os estudantes passarão a receber as novas questões automaticamente.

---

## ☁️ Arquitetura Preparada para Migração (Firebase / Supabase)

Tanto o `index.html` quanto o `admin.html` isolam toda a leitura e gravação de dados dentro do objeto **`DataService`**:

* `DataService.loadQuestions()`: lê o acervo de questões (`./questoes.json`).
* `DataService.saveAttempt(registro)`: registra o desempenho do aluno ao concluir um simulado.
* `DataService.loadResults()`: carrega os resultados consolidados no painel do professor.

Quando desejar centralizar em tempo real as respostas enviadas de diferentes celulares e computadores em um banco na nuvem gratuito (**Firebase Firestore** ou **Supabase**), basta importar o `questoes.json` para o banco e substituir apenas esses métodos dentro do `DataService`, mantendo toda a interface intacta.