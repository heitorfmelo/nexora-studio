<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Studio" width="100%"></a>

# Nexora Studio · Barbearias e estúdios de tatuagem

![Status](https://img.shields.io/badge/Dispon%C3%ADvel-22ff88?style=for-the-badge&labelColor=0a0720)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge&labelColor=0a0720)
![PWA](https://img.shields.io/badge/PWA-Instal%C3%A1vel-8b5cf6?logo=pwa&logoColor=white&style=for-the-badge&labelColor=0a0720)

> Repositório vitrine. O código-fonte é mantido em ambiente privado. Aqui estão o produto, os módulos e as decisões de arquitetura.

---

## Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/studio_site.jpg" alt="Site de agendamento do negócio com serviços, preços, equipe e fotos" width="100%"><br><sub>Site de agendamento do negócio com serviços, preços, equipe e fotos</sub></td><td width="50%" valign="top"><img src="docs/telas/studio_painel.jpg" alt="Painel do dia: atendimentos, confirmações pendentes e saldo do mês" width="100%"><br><sub>Painel do dia: atendimentos, confirmações pendentes e saldo do mês</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/studio_agenda.jpg" alt="Agenda da equipe por dia, semana ou mês, uma cor por profissional" width="100%"><br><sub>Agenda da equipe por dia, semana ou mês, uma cor por profissional</sub></td><td width="50%" valign="top"><img src="docs/telas/studio_admin.jpg" alt="Painel do dono da plataforma: assinantes, receita e vencimentos" width="100%"><br><sub>Painel do dono da plataforma: assinantes, receita e vencimentos</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/studio_site_m.jpg" alt="Site do negócio no celular" width="100%"><br><sub>Site do negócio no celular</sub></td><td width="50%" valign="top"><img src="docs/telas/studio_mobile.jpg" alt="Agendamento pelo celular, em poucos passos" width="100%"><br><sub>Agendamento pelo celular, em poucos passos</sub></td></tr>
<tr><td colspan="2" valign="top"><img src="docs/telas/studio_celular.jpg" alt="No celular: lista de espera, clientes para chamar de volta e comissões da equipe" width="100%"><br><sub>No celular: lista de espera, clientes para chamar de volta e comissões da equipe</sub></td></tr>
<tr><td colspan="2" valign="top"><img src="docs/telas/studio_diagnostico.jpg" alt="Diagnóstico da plataforma: erros com código e a saúde do servidor" width="100%"><br><sub>Diagnóstico da plataforma: erros com código e a saúde do servidor</sub></td></tr>
</table>

---

## O problema

Barbearias e estúdios de tatuagem ainda organizam horários pelo caderno e no vai e volta do WhatsApp. O resultado: cliente esperando resposta, dois clientes no mesmo horário, falta sem aviso e nenhum controle de quanto entrou no mês.

O Nexora Studio junta agenda, clientes, equipe, estoque e financeiro num só lugar, com um site de agendamento próprio onde o cliente escolhe o horário livre sem criar conta. É vendido como assinatura mensal, hospedado e mantido pela Nexora Team.

---

## Módulos

| Módulo | O que faz |
|---|---|
| Site de agendamento | Endereço próprio com fotos, serviços, preços, equipe, horários livres, QR Code para imprimir e botão de WhatsApp |
| Reserva sem conta | O cliente informa nome e telefone e recebe um link para ver, remarcar ou cancelar dentro do prazo do negócio |
| Agenda da equipe | Dia, semana, mês e lista; bloqueios, folgas e férias; confirmar, concluir, marcar falta ou cancelar com um clique |
| Clientes | Ficha com histórico e anotações, aviso de cadastro repetido, unir cadastros e WhatsApp com mensagem pronta |
| Serviços e disponibilidade | Preço, duração, intervalo entre atendimentos, quem faz cada serviço e horários semanais por profissional |
| Estoque | Produtos, fornecedores, entradas, consumo, inventário e aviso de estoque baixo |
| Financeiro e relatórios | Receitas e despesas por categoria e forma de pagamento, serviços mais vendidos e faturamento por período |
| Área do cliente | Conta opcional com os agendamentos de todos os lugares, favoritos e avaliação depois do atendimento |
| Assinaturas | Painel da Nexora com planos, pagamentos, validade, suspensão e link de primeiro acesso |
| Comissões | Porcentagem por profissional e por serviço, sobre o que o cliente pagou; o acerto entra no financeiro |
| Pacotes | O cliente paga antes por vários atendimentos e o sistema desconta um a cada visita |
| Lista de espera e horário fixo | Abriu vaga, a mensagem do WhatsApp já está pronta; quem vem sempre fica marcado toda semana ou a cada 2, 3 ou 4 semanas |
| Lembretes e retorno | Lembrete do dia seguinte e convite para quem parou de vir, no ritmo de cada cliente |
| Diagnóstico | Cada erro ganha um código e o administrador vê o que falhou, em qual tela e quantas vezes; testa o servidor na hora e copia tudo para o suporte |

---

## Decisões de engenharia

* Nunca dois clientes no mesmo horário: a disponibilidade é validada no servidor, não só na tela.
* Isolamento total de dados entre os negócios assinantes, no código e dentro do banco.
* Fuso horário por negócio, moeda em real e interface em português.
* Instala no celular como aplicativo (PWA), sem passar pela loja.
* 2.677 testes automatizados cobrindo agenda, assinaturas, site público e permissões.

---

## Segurança

* Senhas com Argon2, limite de tentativas e proteção CSRF.
* Fotos tratadas no servidor, sem dados de localização, e QR Code do site do negócio para imprimir.
* Empacotado com Docker.

---

## Stack

`TypeScript` • `Node.js` • `NestJS` • `Prisma` • `PostgreSQL` • `Next.js 16` • `React 19` • `Tailwind CSS` • `shadcn/ui` • `FullCalendar` • `Chart.js` • `PWA` • `Docker Compose` • `Vitest` • `Playwright` • `axe-core` • `GitHub Actions`

---

## O comercial

<table>
<tr>
<td width="34%" valign="top"><a href="https://www.instagram.com/_nexorateam/"><img src="docs/telas/comercial.jpg" alt="Capa do comercial do Nexora Studio" width="100%"></a></td>
<td valign="middle">

Um comercial em dois cenários, a barbearia e o estúdio de tatuagem, para mostrar os dois públicos do sistema: o cliente que marca sozinho e a equipe que cuida de agenda, comissão, estoque e financeiro.

Fiz o vídeo do roteiro ao som: cenário, luz e câmera em 3D no Blender, e a tela é a do sistema funcionando, com dados fictícios.

[Assistir no Instagram @_nexorateam](https://www.instagram.com/_nexorateam/)

</td>
</tr>
</table>

## Qualidade

2.677 testes automatizados, no servidor e no navegador (computador e celular), rodados em 31/12/2026. Cada tela é aberta com cada perfil (cliente, profissional, dono do negócio e administrador da plataforma) para conferir quem entra e quem é barrado, inclusive nos envios.

Antes de cada versão eu ataco o próprio sistema: nas 355 tentativas feitas contra os seis sistemas web da Nexora, todas foram barradas. Nenhuma biblioteca com falha conhecida (`npm audit`) e nenhuma violação de acessibilidade (`axe-core`).

### Novidades (dezembro de 2026)

- Comissões, pacotes, lista de espera, horário fixo e convite para o cliente que parou de vir.
- Dados de cada negócio separados também dentro do banco (Row Level Security) e entrada em duas etapas para quem quiser ligar.
- Reescrito em TypeScript, com Next.js 16, React 19, NestJS, Prisma e PostgreSQL. O visual e todas as funções foram mantidos e conferidos tela a tela.
- Tela de Diagnóstico, só para o administrador: cada erro com um código, testes do servidor na hora, telas lentas e a última cópia de segurança. Não guarda nome, IP nem o que a pessoa digitou, e some em 90 dias.
- Teste de estresse com 92 mil agendamentos e 9.600 clientes, com 600 pessoas usando ao mesmo tempo, sem nenhum erro.
- Lista de clientes de 507 para 13 ms com o banco cheio.
- Cópia de segurança diária com restauração testada, e tudo sobe com `docker compose up`.
- Convite da equipe e e-mail de acesso saem em segundo plano: a tela não espera o servidor de e-mail.

---

<div align="center">

### Tem barbearia ou estúdio de tatuagem?

Te mostro o Nexora Studio funcionando com os seus serviços e a sua equipe.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Studio)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Studio."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

[Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%2C%20Heitor!%20Vim%20pelo%20GitHub%20(vitrine%20do%20Nexora%20Studio)%20e%20quero%20saber%20mais%20sobre%20o%20Nexora%20Studio.) · [Abrir o portfólio 3D](https://heitorfmelo.github.io) · [Ver todos os produtos](https://github.com/heitorfmelo)

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
