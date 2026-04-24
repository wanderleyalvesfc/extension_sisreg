# Política de Privacidade - Toolkit SISREG

Última atualização: 24/04/2026

## 1. Visão geral

O Toolkit SISREG é uma extensão de navegador criada para melhorar fluxos operacionais do SISREG, incluindo automações de interface, preenchimento assistido, consulta de procedimentos e ativação de licença por dispositivo.

## 2. Dados tratados pela extensão

A extensão pode acessar e processar, no próprio navegador do usuário:

- dados exibidos nas telas do SISREG necessários para automações locais
- dados de procedimentos consultados no SISREG e no SIGTAP+
- dados informados pelo usuário para compra e ativação da licença, como:
  - nome
  - e-mail
  - WhatsApp
  - chave de licença
  - identificador local do dispositivo (`deviceId`)

## 3. Finalidade do uso dos dados

Os dados são utilizados exclusivamente para:

- executar automações solicitadas pelo usuário dentro do SISREG
- montar a mensagem do WhatsApp com base no conteúdo da tela
- validar e ativar a licença da extensão por dispositivo
- gerar checkout de pagamento da licença
- emitir e enviar a chave de licença por e-mail após confirmação de pagamento

## 4. Compartilhamento de dados

Os dados podem ser transmitidos apenas quando necessário para a execução das funcionalidades abaixo:

- Firebase Functions e Firestore, para licenciamento e registro de pagamentos
- InfinitePay, para geração e confirmação do checkout de pagamento
- serviço SMTP configurado pelo administrador, para envio da chave de licença por e-mail
- WhatsApp Web, quando o usuário aciona explicitamente o envio da mensagem

Não há venda de dados pessoais.

## 5. Armazenamento local

A extensão pode armazenar localmente no navegador:

- mensagem personalizada do WhatsApp
- estado da licença
- `deviceId`
- informações operacionais mínimas necessárias para funcionamento da extensão

## 6. Controle do usuário

O usuário pode:

- limpar o vínculo local da licença pelo popup da extensão
- alterar ou restaurar a mensagem personalizada do WhatsApp
- decidir quando abrir o checkout de compra
- decidir quando acionar o envio de mensagem no WhatsApp

## 7. Segurança

O Toolkit SISREG busca minimizar permissões e usar apenas os acessos necessários para funcionamento da extensão. Os dados são tratados de forma compatível com a finalidade operacional da ferramenta.

## 8. Contato

Responsável: Wanderley Alves  
E-mail: wanderleyalvesfc@gmail.com

## 9. Observação importante

Como a extensão opera sobre sistemas de saúde e telas autenticadas, o administrador responsável pela implantação deve avaliar o uso interno conforme as regras da instituição e a legislação aplicável, incluindo LGPD.
