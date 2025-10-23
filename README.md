---
# 🚀 Fluxo de Contribuição e Colaboração Git
Este guia detalha o processo de como um colaborador interage com um repositório Git, desde a cópia inicial até o envio de alterações para revisão.
---
## 🎯 Objetivo
Demonstrar a prática de versionamento de código, criando um ambiente de desenvolvimento isolado (branch) para adicionar conteúdo e, posteriormente, propondo a integração dessas mudanças ao projeto principal (via Pull Request).
---
## 1. 🐑 Clonando o Repositório e Criando sua Branch
O primeiro passo é obter uma cópia local do projeto e isolar seu trabalho.

<div align="center">
  <img width="918" height="372" alt="1" src="https://github.com/user-attachments/assets/2c4adc32-9efc-4926-b1eb-ecb169915872" />
</div>

Na Imagem 1, observamos:
-git clone https://github.com/leonardo27032009/git-local.git: O repositório remoto foi copiado para a máquina local.

-cd git-local: O usuário navegou para a pasta do projeto.

-git checkout -b documentacao-colaboracao: Uma nova branch chamada documentacao-colaboracao foi criada e o usuário alternou para ela, isolando o trabalho futuro.

---

## 2. 💾 Adicionando, Commitando e Enviando as Alterações
Após realizar as modificações, é hora de salvar e enviar o trabalho.
<div align="center">
  <img width="571" height="258" alt="3" src="https://github.com/user-attachments/assets/b227e0d0-071c-4e55-a65c-87ba0e514569" />
</div>

Na Imagem 3, o salvamento local é concluído:

-git add .: Todos os arquivos modificados (como nova documentação) foram adicionados à Área de Staging.

-git commit -m "feat: Adiciona documentacao sobre integracao e colaboracao": As alterações foram salvas permanentemente no histórico local do repositório.

<div align="center">
  <img width="878" height="473" alt="2" src="https://github.com/user-attachments/assets/eb7c6ef2-3ee7-4bdf-a625-bb02769955f2" />
</div>

Em seguida, na Imagem 2, as alterações são enviadas:

-git push -u origin documentacao-colaboracao: O histórico de commits local da nova branch foi enviado para o repositório remoto.

-O terminal do Git confirma o envio e, crucialmente, sugere: "Create a pull request for 'documentacao-colaboracao' on Github by visiting: [link]"

---
## 3. 📝 Propondo a Integração (Pull Request)
O git push criou a branch remota. Agora, o colaborador solicita que as mudanças sejam mescladas na branch principal (main).
<div align="center">
  <img width="1587" height="831" alt="creat pull request" src="https://github.com/user-attachments/assets/8542feca-e82a-4135-9d4a-4da65dadfadd" />
</div> 
Na Imagem 4 (Abertura do PR), vemos:

-A solicitação de integração está aberta: leonardo27032009 wants to merge 1 commit into main from leonardo27032009:main. (Atenção: o nome da branch de origem parece ter sido renomeado para main no remoto para este PR, mas o princípio é o mesmo: mesclar branch de trabalho para branch principal).

-A verificação de conflitos foi bem-sucedida: "No conflicts with base branch. Changes can be cleanly merged."

-O colaborador pode adicionar um comentário e finalizar a abertura do Pull Request, que agora está pronto para a revisão.

---

## 4. 👥 Gerenciando Colaboradores (Configuração do Repositório)
A capacidade de contribuir e enviar código depende de ter as permissões de acesso corretas.
<div align="center">
  <img width="1270" height="894" alt="colaboradores" src="https://github.com/user-attachments/assets/ad0b61b7-df07-480f-8c4b-1c2766e11770" />
</div>  

Na Imagem 5 (Configurações do GitHub), observamos:

-A navegação dentro das configurações do repositório, na seção Collaborators (Colaboradores).

-A seção "Manage access" mostra usuários que já têm acesso ou convites pendentes.

-Os usuários Pedro Ferracioli, Gabriel Almeida e TiagoPadovanCardoso estão com o status "Pending Invite", ou seja, precisam aceitar o convite para começar a contribuir.

-O botão "Add people" é o ponto de entrada para convidar novos colaboradores e definir suas permissões (Read, Write ou Admin).

---

## Feito por: Leonardo Augusto de Souza Silva

---
