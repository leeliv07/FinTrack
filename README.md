📊 FinTrack
FinTrack é uma aplicação Java para gerenciamento financeiro pessoal.
Permite registrar receitas e despesas, calcular saldo atual e organizar transações de forma simples via console.

🚀 Funcionalidades
➕ Adicionar novas transações (receita ou despesa)

📋 Listar todas as transações registradas

💰 Mostrar saldo atual

❌ Remover transações por índice

⚠️ Tratamento de entradas inválidas com exceções personalizadas

🛠️ Tecnologias Utilizadas
Java 17+

Scanner para entrada de dados via console

Programação orientada a objetos (pacotes controller, model, exceptions)

Estrutura modular para fácil manutenção

📂 Estrutura do Projeto

Código

FinTrack/
 ├── src/
 │   ├── app/
 │   │   └── Main.java          # Ponto de entrada da aplicação
 │   ├── controller/
 │   │   └── FinTracker.java    # Lógica principal de controle
 │   ├── model/
 │   │   └── Transacao.java     # Classe que representa uma transação
 │   └── exceptions/
 │       └── EntradaInvalidaException.java # Exceção personalizada
 ├── README.md                  # Documentação do projeto
 ├── pom.xml / build.gradle     # Configuração de build (dependendo do gerenciador)
 
▶️ Como Executar
Clone o repositório:

bash
git clone https://github.com/leeliv07/FinTrack.git
Compile os arquivos:

bash
javac src/app/Main.java
Execute a aplicação:

bash
java -cp src app.Main
📈 Exemplo de Uso
Ao rodar o programa, o menu exibirá:

Código
===== FINTRACK =====
1. Adicionar nova transação
2. Listar transações
3. Mostrar saldo atual
4. Remover transação
5. Sair
Fluxo de exemplo:
Escolha 1 → Adicionar transação

Descrição: "Salário"

Valor: 2500

Tipo: receita

Escolha 2 → Listar transações

Código
[0] Salário - R$2500 (receita)
Escolha 3 → Mostrar saldo atual

Código
Saldo atual: R$ 2500.0
🤝 Contribuição
Contribuições são bem-vindas!
Para colaborar:

Faça um fork do projeto

Crie uma branch (git checkout -b feature/nova-funcionalidade)

Commit suas alterações (git commit -m 'Adiciona nova funcionalidade')

Push para a branch (git push origin feature/nova-funcionalidade)

Abra um Pull Request

📜 Licença
Este projeto está sob a licença MIT.
Consulte o arquivo LICENSE para mais detalhes.
