# Painel de Gestão de Rede Local — MEO FiberGateway

Um painel HTML leve e local para organizar, validar e aceder rapidamente aos equipamentos da sua rede doméstica MEO FiberGateway.

## Equipamentos Pré-configurados

- **192.168.1.254** — Router Principal MEO FiberGateway (`Conhecido`)
- **192.168.1.253** — Repetidor Wi-Fi / Box MEO (`Conhecido`)
- **192.168.1.88** — `DESKTOP-FSK7C12` / PC Windows (`Verificar`)

## Como Utilizar

1. Descarregue o ficheiro `painel.html` para uma pasta no seu computador (por exemplo, o Ambiente de Trabalho).
2. Faça duplo clique sobre `painel.html` para o abrir no seu navegador (Chrome, Edge, Firefox ou Safari).
3. Utilize os botões no topo para abrir diretamente as páginas de administração do router (`192.168.1.254`) ou do equipamento secundário (`192.168.1.253`).
4. Clique em **Validar** na linha do dispositivo `DESKTOP-FSK7C12` assim que confirmar que pertence à sua rede.
5. Utilize o formulário na parte inferior para adicionar novos endereços IP e nomes de equipamentos à tabela.

## Notas de Segurança e Limitações

- **Execução 100% local:** O ficheiro funciona offline no seu navegador sem enviar dados para servidores externos.
- **Alterações temporárias:** Os dispositivos adicionados ou validados na tabela são mantidos apenas enquanto o separador do navegador estiver aberto (recarregar a página repõe a lista inicial).
- **Acesso ao router:** Por motivos de segurança dos navegadores, o painel não lê automaticamente a lista de clientes DHCP; para bloquear acessos ou alterar a palavra-passe do Wi-Fi, utilize a página oficial do router em `http://192.168.1.254`.
