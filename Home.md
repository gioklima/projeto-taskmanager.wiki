# 📝 Gerenciador de Tarefas CLI

Bem-vindo à wiki oficial do projeto **Gerenciador de Tarefas CLI**, desenvolvido na disciplina de *Processos de Desenvolvimento de Software e Lógica de Programação*.

Este projeto foi feito individualmente por **Giovanna Lima**, utilizando **Python** e aplicando a metodologia ágil **Kanban** para organizar e acompanhar o progresso das atividades.

---

## 📘 Visão Geral do Projeto

### 🎯 Objetivo
O projeto **Gerenciador de Tarefas CLI** tem como objetivo ajudar o usuário a **organizar tarefas** diretamente no console, permitindo:
- Adicionar novas tarefas  
- Listar todas as tarefas  
- Marcar como concluídas  
- Remover tarefas  
- Salvar as informações em um arquivo `.txt` para manter persistência

### 🧠 Justificativa
O gerenciamento de tarefas é essencial tanto no ambiente pessoal quanto profissional.  
Este projeto mostra, de forma prática, como aplicar **lógica de programação, controle de fluxo, manipulação de arquivos** e **metodologias ágeis** em um contexto real.

### 💻 Tecnologias Utilizadas
- **Python 3**
- **Metodologia Kanban**
- **Editor:** VS Code
- **Controle de versão:** Git e GitHub

---

## ⚙️ Metodologia Ágil — Kanban

O projeto foi desenvolvido com base na metodologia **Kanban**, que permite visualizar o fluxo de trabalho e acompanhar o progresso das tarefas em tempo real.

### 🧩 Estrutura do Quadro Kanban

| A Fazer | Em Andamento | Concluído |
|----------|---------------|-----------|
| Criar menu principal | Função adicionar tarefa | Testar listagem |
| Criar função de remoção | Salvar tarefas em arquivo | Exibir tarefas concluídas |

### 📅 Princípios Aplicados
- Divisão do trabalho em pequenas tarefas  
- Atualização constante do quadro  
- Foco na entrega contínua  
- Priorização baseada em valor  

### 📋 Definition of Done (DoD)
- Código executa sem erros  
- Todas as histórias do backlog implementadas  
- Testes manuais realizados  
- Documentação atualizada  

---

## 🗂️ Product Backlog e Histórias de Usuário

| ID | História de Usuário | Prioridade | Status |
|----|----------------------|-------------|---------|
| 1 | Como usuário, quero cadastrar tarefas para me organizar | Alta | Feito |
| 2 | Como usuário, quero listar tarefas salvas | Alta | Feito |
| 3 | Como usuário, quero marcar tarefas como concluídas | Média | Feito |
| 4 | Como usuário, quero excluir tarefas | Média | Feito |
| 5 | Como usuário, quero salvar as tarefas em arquivo | Média | Feito |

### 🧩 Sprint Backlog

| Tarefa | Responsável | Status |
|---------|--------------|---------|
| Criar menu principal | Giovanna | Feito |
| Implementar função de adicionar | Giovanna | Feito |
| Implementar listagem | Giovanna | Feito |
| Testar marcação e remoção | Giovanna | Feito |

---

## 💡 Guia de Uso

### ▶️ Como Executar o Projeto

1. Certifique-se de ter o **Python 3** instalado.
2. Baixe os arquivos do repositório.
3. No terminal, execute:
   ```bash
   python main.py
Siga as instruções exibidas no menu.

📋 Funcionalidades
Função	Descrição
1️⃣ Adicionar tarefa	Permite inserir uma nova tarefa na lista
2️⃣ Listar tarefas	Mostra todas as tarefas registradas
3️⃣ Marcar como concluída	Atualiza o status da tarefa
4️⃣ Remover tarefa	Exclui uma tarefa do arquivo
5️⃣ Salvar e sair	Salva todas as alterações antes de encerrar o programa

💾 Exemplo de uso
markdown
Copiar código
=== GERENCIADOR DE TAREFAS ===
1. Adicionar Tarefa
2. Listar Tarefas
3. Marcar Concluída
4. Excluir Tarefa
5. Sair

Escolha uma opção: 1
Digite o nome da tarefa: Estudar Python
✅ Tarefa adicionada com sucesso!
🧱 Código e Estrutura do Projeto
📁 Estrutura de Pastas
css
Copiar código
TaskManager/
├── main.py
├── tarefas.txt
└── README.md
---

## 🔄 Retrospectiva
### ✅ O que deu certo
Organização pessoal usando Kanban

Entregas dentro do prazo

Código funcional e sem erros

Clareza nas histórias de usuário

### ⚠️ O que pode melhorar
Adicionar interface gráfica no futuro

Criar testes automatizados

Expandir o sistema para múltiplos usuários

### 🚀 Próximos Passos
Converter para aplicação web simples (Flask ou Streamlit)

Incluir categorias e prazos nas tarefas

---

## 👩‍💻 Sobre o Projeto
Aluna: Giovanna Lima

Curso: Desenvolvimento de Sistemas

Disciplina: Processos de Desenvolvimento de Software e Lógica de Programação

Metodologia: Kanban

Professor: Vinicius Guido