# SwitchOps

**Gerenciador de ambiente Protheus (TOTVS) pelo navegador.**

Reúne num só lugar o que normalmente exige acesso por RDP: operar os serviços do ambiente, acompanhar logs, promover RPO, agendar reinícios e receber alertas. Funciona também pelo celular.

> Este repositório é uma **demonstração do produto**. O código-fonte é privado e o SwitchOps está em fase de validação.
> As telas são de um ambiente de demonstração, com dados fictícios.

![Monitor de serviços](screenshots/01-servicos.png)

## O que ele faz

**Monitor de serviços**
Serviços do Windows agrupados por empresa e subgrupo, com estado, portas, memória, CPU, PID e tempo no ar. Um teste periódico indica se cada porta está respondendo.
Iniciar, parar e reiniciar um serviço, um subgrupo ou um grupo inteiro, na ordem certa. Encerramento forçado para serviços travados.

**Reinício automático e manutenção**
O serviço que cai ou para de responder sobe de novo sozinho, com aviso e dados de memória e CPU dos minutos anteriores. A janela de manutenção pausa os alertas e o reinício automático até um horário de retorno.

**Histórico e erros**
Disponibilidade, quedas e gráficos de memória e CPU por serviço. A central de erros agrupa os erros dos logs por serviço e avisa quando surge um novo.

![Detalhe do serviço](screenshots/02-detalhe-servico.png)

**Promoção de RPO**
Copia o RPO de um ambiente para outro, com backup e reversão, trava contra promoções simultâneas, registro de motivo e fluxo de aprovação.

![Promoção de RPO](screenshots/03-promocao-rpo.png)

**Agendamentos**
Reiniciar, parar ou iniciar serviços em dias e horários marcados.

![Agendamentos](screenshots/04-agendamentos.png)

**Alertas**
Notificações por e-mail e Telegram, com eventos e destinatários configuráveis, e alertas de disco e de memória.

## Segurança

- Login individual, com três perfis de permissão ajustáveis e acesso por grupo.
- Verificação em duas etapas, controle de acesso externo, sessões com expiração, senha forte e bloqueio de tentativas.
- Aviso de novo acesso, com localização.
- Segredos protegidos pelo DPAPI do Windows.
- HTTPS configurável pela própria tela.
- **Auditoria** completa, com filtros, exportação em CSV e prazo de retenção.

![Auditoria](screenshots/05-auditoria.png)

## Configuração e operação

Grupos, ambientes, serviços, comunicações, backup automático da pasta de dados, usuários e permissões, tudo pela interface.

![Configurações](screenshots/06-configuracoes.png)

## Tema claro e celular

Tema claro e noturno, e tela adaptada ao celular.

<p>
  <img src="screenshots/07-tema-claro.png" width="62%" alt="Tema claro" />
  <img src="screenshots/08-celular.png" width="22%" alt="Versão para celular" />
</p>

## Sobre o projeto

Criado por [André Costa](https://github.com/andrecosta02), desenvolvedor de sistemas especializado em Protheus (ADVPL). As funcionalidades e os requisitos foram definidos por mim, a partir da rotina de administração de ambiente Protheus.

## Contato

[LinkedIn](https://www.linkedin.com/in/andrevgcosta) · [andrevgcosta02@gmail.com](mailto:andrevgcosta02@gmail.com)
