# Projeto Andoid Studio de Computação Movel

•	Sistema Usado: Android 
•	Linguagem utilizada: Kotlin 
•	Tema: App de Monitorização de Servidor (Proxmox VE)
•	API Utilizada: API REST oficial do servidor Proxmox VE

Requisitos obrigatórios: 
•	Mais de um ecrã 
•	Armazenamento de dados (local e via API) 
•	Acesso à web 

Utilização e Funcionalidades (Ecrãs e Dados): 
•	Ecrã de Dashboard Geral: Apresenta as informações globais dos Nodes do servidor (estado online/offline, consumo de CPU, utilização de RAM, espaço em disco e uptime).
•	Ecrã de VMs e CTs (Detalhes): Lista as Máquinas Virtuais (VMs) e Contentores (LXC/CTs), permitindo visualizar o estado detalhado e o consumo de recursos individuais de cada instância.
•	Ecrã de Definições do Servidor: Interface para configurar e gerir os parâmetros de ligação ao servidor e preferências da aplicação.
•	Armazenamento Local: Guarda de forma persistente no dispositivo o endereço de acesso do servidor (IP/URL e porta) e as credenciais de autenticação (utilizador, token de acesso ou palavra-passe).
•	Comunicação com a API: Realiza pedidos HTTP/HTTPS à API do Proxmox para autenticar o utilizador e obter as métricas dos Nodes, VMs e CTs em tempo real.

Descrição breve: Aplicação móvel para administração e monitorização remota de servidores Proxmox VE. Permite consultar rapidamente o estado geral dos Nodes e os detalhes de desempenho das Máquinas Virtuais (VMs) e Contentores (CTs), guardando localmente as credenciais e o endereço de ligação para um acesso rápido e seguro. 
