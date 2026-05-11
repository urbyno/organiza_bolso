# Organiza Bolso
Um aplicativo de organizacao de financas pessoais focado em simplicidade. 
O usuario registra gastos, cria metas e recebe dicas exclusivamente por meio de uma interface de chat, simulando uma conversa com um consultor financeiro. 
O objetivo e eliminar formularios manuais e planilhas.

Link do app https://organizabolso.lovable.app
------
### Prints
<img width="561" height="682" alt="image" src="https://github.com/user-attachments/assets/615a0015-3be0-44ff-8d47-c9c2f4b3a2f7" />
<img width="519" height="596" alt="image" src="https://github.com/user-attachments/assets/69404764-de4b-44f5-860a-c33e29812e4e" />
<img width="536" height="336" alt="image" src="https://github.com/user-attachments/assets/e6389570-c27d-458e-b87a-dba2bcd8d9ba" />
<img width="554" height="224" alt="image" src="https://github.com/user-attachments/assets/76e9992b-93ac-44f4-939f-7901daa09b38" />
<img width="541" height="375" alt="image" src="https://github.com/user-attachments/assets/3302a8d1-6220-444f-9edc-947bde209192" />

-------
### prompt final (PRD)

# PRD: Assistente Financeiro Conversacional (MVP)

## 1. Visao Geral do Produto
Um aplicativo de organizacao de financas pessoais focado em simplicidade. O usuario registra gastos, cria metas e recebe dicas exclusivamente por meio de uma interface de chat, simulando uma conversa com um consultor financeiro. O objetivo e eliminar formularios manuais e planilhas.

## 2. Problema
Pessoas leigas em tecnologia e financas abandonam aplicativos tradicionais de controle de gastos porque eles exigem preenchimento manual de muitos campos (valor, data, categoria, conta) e possuem interfaces complexas.

## 3. Publico-Alvo
Iniciantes no controle financeiro. Pessoas que desejam saber para onde o dinheiro esta indo, mas tem preguiça ou dificuldade de usar planilhas e aplicativos tradicionais.

## 4. Escopo do MVP (Funcionalidades Principais)

### 4.1. Registro de Transacoes via Chat
- O usuario digita o gasto em linguagem natural (ex: "Gastei 45 reais na padaria hoje").
- O sistema interpreta a mensagem, extrai os dados e registra a transacao.
- O sistema responde confirmando o registro de forma humanizada.

### 4.2. Categorizacao Automatica
- A IA classifica automaticamente o gasto em categorias pre-definidas (Alimentacao, Transporte, Moradia, Lazer, Saude, Educacao, Outros).

### 4.3. Dashboard Simplificado
- Visualizacao clara de tres metricas principais: "O que entrou", "O que saiu" e "O que sobrou".
- Um grafico de rosca simples mostrando a divisao dos gastos por categoria.

### 4.4. Gestao de Metas
- Criacao de metas financeiras (ex: "Juntar 1000 reais para viagem").
- Acompanhamento visual do progresso (barra de progresso).

### 4.5. Dicas Educativas
- O agente financeiro analisa os gastos e envia mensagens curtas com dicas de economia baseadas no comportamento do usuario.

## 5. Requisitos de Interface (Telas para o Lovable)

### Tela 1: Chat (Tela Principal)
- Area de historico de mensagens (baloes de chat do usuario e da IA).
- Campo de entrada de texto na parte inferior.
- Botao de enviar.

### Tela 2: Visao Geral (Relatorio)
- Cards superiores: Recebeu (Verde), Gastou (Vermelho), Sobrou (Azul).
- Grafico de rosca centralizado com as categorias do mes atual.
- Lista das ultimas 5 transacoes abaixo do grafico.

### Tela 3: Minhas Metas
- Botao "Nova Meta".
- Lista de cards. Cada card contem: Nome da meta, Valor guardado / Valor total, e uma barra de progresso preenchida proporcionalmente.

### Tela 4: Configuracoes
- Dados do perfil (Nome, Email).
- Campo para definir a "Renda Mensal Fixa" (para facilitar o calculo do que sobrou).
- Botao de Sair (Logout).

## 6. Requisitos Tecnicos e Banco de Dados

### 6.1. Integracoes Necessarias
- API de LLM (OpenAI, Anthropic ou similar) para processamento da linguagem natural no chat.
- Banco de dados relacional simples (ex: Supabase, muito integrado ao Lovable).

### 6.2. Estrutura de Dados (Tabelas Basicas)
- Usuarios: ID, Nome, Email, Renda_Mensal.
- Transacoes: ID, Usuario_ID, Tipo (Receita/Despesa), Valor, Categoria, Descricao_Original, Data.
- Metas: ID, Usuario_ID, Nome_Meta, Valor_Alvo, Valor_Atual.

## 7. Regras de Negocio da IA (Prompting)
- A IA deve sempre responder de forma curta, amigavel e em portugues acessivel.
- A IA nao deve usar jargoes financeiros (evitar termos como "liquidez", "amortizacao").
- Se a IA nao entender um valor ou categoria, deve perguntar ao usuario para confirmar antes de salvar no banco de dados.

## 8. Metricas de Sucesso do MVP
- Retencao: Quantos usuarios continuam registrando gastos apos a primeira semana.
- Precisao da IA: Porcentagem de transacoes categorizadas corretamente sem necessidade de correcao pelo usuario.
--------
# Reflexão sobre o processo:
O que funcionou bem?
Interação com o agente de IA e os registro cadastrados pela IA no app.
O que não funcionou como o esperado?
Criar subcategorias para um gasto especifico. Fiz um ajusto apresentando a ideia para a IA e consegue resolver.
O que aprendeu sobre conversar com IAs?
Nem sempre o que planejamos no inicio é viavel no final. Depois que aplicamos e construimos a aplicação, na hora do uso notamos que sempre pode ser realizado melhorias e evolução da aplicação. 
