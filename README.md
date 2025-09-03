# dio-banco-de-dados
# Desafio DIO: Configurando Instância de Banco de Dados no Azure

## 🚀 Visão Geral do Projeto

Este repositório documenta a minha jornada para completar o desafio da DIO focado na **configuração de uma instância de Banco de Dados na plataforma Microsoft Azure**. O objetivo principal é consolidar os conhecimentos adquiridos e criar um material de apoio com resumos, anotações e dicas sobre o uso do Azure, servindo como guia para futuros estudos e projetos.

## 🎯 Objetivos de Aprendizagem

Ao longo deste desafio, os seguintes objetivos foram alcançados:

* **Aplicar os conceitos aprendidos** sobre bancos de dados no Azure em um ambiente prático.
* **Documentar processos técnicos** de forma clara e estruturada, facilitando a consulta.
* **Utilizar o GitHub** como ferramenta para versionar e compartilhar a documentação técnica.

---

## 🛠️ Processo de Configuração do Banco de Dados

### 1. Preparação e Acesso ao Azure

Para iniciar, foi necessário ter uma conta ativa no Azure. A primeira etapa consistiu em acessar o portal e navegar até o serviço de Banco de Dados SQL do Azure.

### 2. Criação do Servidor e Banco de Dados


* Naveguei até "Bancos de dados SQL" e selecionei a opção para criar um novo banco de dados.
* Criei um novo **servidor lógico** para hospedar o banco de dados.
* (Opcional) Mencione a escolha da camada de serviço (ex: `Básico`, `Uso Geral`) e a alocação de recursos (ex: `vCores`, `DTUs`).

### 3. Configuração de Firewall



* Para poder me conectar, precisei configurar as regras de **firewall do servidor**.
* Adicionei a regra para permitir que o meu endereço IP de cliente pudesse acessar o servidor e, consequentemente, o banco de dados.



---

## 💡 Aprendizados e Dicas



* **Importância dos Grupos de Recursos:** Reitere a importância de usar grupos de recursos para organizar e gerenciar todos os ativos de um projeto em um único local.
* **Diferença entre Servidor Lógico e Banco de Dados:** Explique essa diferença fundamental que pode confundir iniciantes. O servidor é um contêiner lógico para os bancos de dados.
* **Acesso e Segurança:** A configuração do firewall é essencial para a segurança. Discuta a importância de permitir apenas IPs confiáveis para acessar o banco de dados.
* **Dica:** Mencione qualquer atalho, truque ou erro comum que você encontrou e como o resolveu.

---

## 📂 Estrutura do Repositório

* `README.md`: Este arquivo, que detalha todo o projeto e serve como um guia de estudo.
* `images/`: Pasta que contém as capturas de tela para ilustrar o processo.

## 🔗 Recursos Úteis

* [Início Rápido: criar Instância Gerenciada de SQL do Azure](https://docs.microsoft.com/pt-br/azure/azure-sql/managed-instance/quickstart-create-instance)
* [Documentação Oficial do GitHub Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
