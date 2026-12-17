<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Nexora Studio" width="100%"></a>

# ✂️ Nexora Studio · Barbearias e Estúdios de Tatuagem

![Status](https://img.shields.io/badge/Dispon%C3%ADvel-22ff88?style=for-the-badge&labelColor=0a0720)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white&style=for-the-badge&labelColor=0a0720)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge&labelColor=0a0720)
![PWA](https://img.shields.io/badge/PWA-Instal%C3%A1vel-8b5cf6?logo=pwa&logoColor=white&style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** O código-fonte é mantido em ambiente privado. Aqui estão o produto, os módulos e as decisões de arquitetura.

---

## 📸 Telas

<table>
<tr><td width="50%" valign="top"><img src="docs/telas/studio_site.jpg" alt="Site de agendamento do negócio com serviços, preços, equipe e fotos" width="100%"><br><sub>Site de agendamento do negócio com serviços, preços, equipe e fotos</sub></td><td width="50%" valign="top"><img src="docs/telas/studio_painel.jpg" alt="Painel do dia: atendimentos, confirmações pendentes e saldo do mês" width="100%"><br><sub>Painel do dia: atendimentos, confirmações pendentes e saldo do mês</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/studio_agenda.jpg" alt="Agenda da equipe por dia, semana ou mês, uma cor por profissional" width="100%"><br><sub>Agenda da equipe por dia, semana ou mês, uma cor por profissional</sub></td><td width="50%" valign="top"><img src="docs/telas/studio_admin.jpg" alt="Painel do dono da plataforma: assinantes, receita e vencimentos" width="100%"><br><sub>Painel do dono da plataforma: assinantes, receita e vencimentos</sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/telas/studio_site_m.jpg" alt="Site do negócio no celular" width="100%"><br><sub>Site do negócio no celular</sub></td><td width="50%" valign="top"><img src="docs/telas/studio_mobile.jpg" alt="Agendamento pelo celular, em poucos passos" width="100%"><br><sub>Agendamento pelo celular, em poucos passos</sub></td></tr>
</table>

---

## 🎯 O problema

Barbearias e estúdios de tatuagem ainda organizam horários pelo caderno e no vai e volta do WhatsApp. O resultado: cliente esperando resposta, dois clientes no mesmo horário, falta sem aviso e nenhum controle de quanto entrou no mês.

O **Nexora Studio** junta **agenda, clientes, equipe, estoque e financeiro** num só lugar, com um **site de agendamento próprio** onde o cliente escolhe o horário livre **sem criar conta**. É vendido como **assinatura mensal**, hospedado e mantido pela Nexora Team.

---

## ⚙️ Módulos

| Módulo | O que faz |
|---|---|
| 🌐 **Site de agendamento** | Endereço próprio com fotos, serviços, preços, equipe, horários livres, QR Code para imprimir e botão de WhatsApp |
| 📅 **Reserva sem conta** | O cliente informa nome e telefone e recebe um link para ver, remarcar ou cancelar dentro do prazo do negócio |
| 🗓️ **Agenda da equipe** | Dia, semana, mês e lista; bloqueios, folgas e férias; confirmar, concluir, marcar falta ou cancelar com um clique |
| 👥 **Clientes** | Ficha com histórico e anotações, aviso de cadastro repetido, unir cadastros e WhatsApp com mensagem pronta |
| ✂️ **Serviços e disponibilidade** | Preço, duração, intervalo entre atendimentos, quem faz cada serviço e horários semanais por profissional |
| 📦 **Estoque** | Produtos, fornecedores, entradas, consumo, inventário e aviso de estoque baixo |
| 💰 **Financeiro e relatórios** | Receitas e despesas por categoria e forma de pagamento, serviços mais vendidos e faturamento por período |
| ⭐ **Área do cliente** | Conta opcional com os agendamentos de todos os lugares, favoritos e avaliação depois do atendimento |
| 🔐 **Assinaturas** | Painel da Nexora com planos, pagamentos, validade, suspensão e link de primeiro acesso |

---

## 🧠 Decisões de engenharia

* **Nunca dois clientes no mesmo horário:** a disponibilidade é validada no servidor, não só na tela.
* **Isolamento total de dados** entre os negócios assinantes.
* **Fuso horário por negócio**, moeda em real e interface em português.
* **Instala no celular como aplicativo** (PWA), sem passar pela loja.
* **1.403 testes automatizados** cobrindo agenda, assinaturas, site público e permissões.

---

## 🔐 Segurança

* Senhas com **Argon2**, limite de tentativas (**Flask-Limiter**) e proteção CSRF.
* Fotos tratadas no servidor (**Pillow**) e **QR Code** do site do negócio para imprimir.
* Empacotado com **Docker**.

---

## 🛠️ Stack

`Python` • `Flask` • `SQLAlchemy` • `Alembic` • `MySQL` • `Bootstrap` • `JavaScript` • `FullCalendar` • `Chart.js` • `PWA` • `Docker` • `Pytest`

---

## ✅ Qualidade

**1.403 testes automatizados**, revisados em dezembro de 2026. Cobrem a agenda sem dupla reserva, o site público, a reserva sem conta, as assinaturas e o acesso de cada perfil (cliente, profissional, dono do negócio e administrador da plataforma).

### 🆕 Novidades (dezembro de 2026)

- Teste de carga com 60 mil agendamentos, 8 mil clientes e 400 estabelecimentos, com 100 e depois 1.000 acessos simultâneos sem nenhum erro.
- Mais rápido: agenda da semana de 218 para 89 ms, painel de 270 para 148 ms, e a página pública e os horários livres abaixo de 0,2 s.
- Convite da equipe e e-mail de acesso saem em segundo plano: a tela não espera o servidor de e-mail.
- Alerta de tela lenta: se alguma tela demorar, o responsável é avisado antes de o cliente reclamar.

---

<div align="center">

### 💬 Tem barbearia ou estúdio de tatuagem?

Te mostro o Nexora Studio funcionando com os seus serviços e a sua equipe.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Studio%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20o%20Nexora%20Studio%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
