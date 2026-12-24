 <p align="center">
  <img src="https://github.com/user-attachments/assets/21b65ab1-4c91-410c-8607-b534cdaf914c" alt="Banner Ítalo Vale" width="100%">
</p>

<p align="center">
  Java · Spring Boot · Angular · TypeScript<br/>
  APIs REST · Testes Automatizados · DevOps<br/>
  <a href="https://valeitalo.dev"><strong>Portfólio (valeitalo.dev)</strong></a> ·
  <a href="https://www.linkedin.com/in/italo-vale">LinkedIn</a> ·
  <a href="mailto:italo.vale@hotmail.com">E-mail</a>
</p>

### Ítalo Assunção Batista de Oliveira Vale (Ítalo Vale) 👨🏽‍💻

Desenvolvedor Full Stack, com mais de 3 anos de experiência em desenvolvimento de software e quase 10 anos em suporte técnico e help desk. Trabalho principalmente com Java, Spring Boot e Angular, desenvolvendo APIs, interfaces e automações em sistemas corporativos, da sustentação de sistemas legados em Java 8 ao desenvolvimento com tecnologias mais recentes.

## 🚀 Projetos

### Legacy Automation Auto-Heal - Automação resiliente com IA sob demanda (2026)

<table>
  <tr>
    <td width="40%" valign="middle" align="center">
      <a href="https://github.com/ValeItalo/legacy-automation-auto-heal">
        <img src="assets/legacy-automation-auto-heal.png" alt="Prévia do Legacy Automation Auto-Heal" width="100%">
      </a>
    </td>
    <td width="60%" valign="middle">
      <p>Processo automatizado full stack em Java 21 e Angular para sistemas web legados sem API: quando uma mudança silenciosa no HTML quebra um seletor, a própria automação diagnostica o erro, valida o novo seletor no DOM real e abre o ajuste em uma branch Git isolada para revisão humana.</p>
      <strong>Destaques técnicos</strong>
      <ul>
        <li>Java 21, Spring Boot 3, Spring Security, JWT e Playwright com seletores externalizados em <code>selectors.yml</code>.</li>
        <li>IA apenas como plano B (Gemini ou Ollama local) usando <code>ariaSnapshot</code> enxuto, sem custo de tokens no caminho feliz.</li>
        <li>Validação determinística obrigatória (1 elemento visível + confiança &gt;= 0.7) com auditoria em <code>HealEvent</code>.</li>
        <li>Correção versionada via <code>git worktree</code> em branch <code>autoheal/...</code>, alterando apenas <code>selectors.yml</code> com commit semântico e PR opcional.</li>
        <li>Painel operacional em Angular + TypeScript com acompanhamento ao vivo via Server-Sent Events (SSE).</li>
        <li>Docker Compose, GitHub Actions CI e 49 testes automatizados (JUnit 5, Mockito, JaCoCo e Jasmine).</li>
      </ul>
      <a href="https://github.com/ValeItalo/legacy-automation-auto-heal"><strong>Ver projeto e documentação →</strong></a>
    </td>
  </tr>
</table>

### Consórcio Platform - Gestão de consórcios e apuração auditável (2026)

<table>
  <tr>
    <td width="40%" valign="middle" align="center">
      <a href="https://consorcio-platform-lab.netlify.app">
        <img src="assets/consorcio-platform.png" alt="Prévia do Consórcio Platform" width="100%">
      </a>
    </td>
    <td width="60%" valign="middle">
      <p>Plataforma full stack em Java 21 e Angular 19 para gestão de grupos de consórcio e apuração de assembleias por sorteio transparente, determinística e auditável.</p>
      <strong>Destaques técnicos</strong>
      <ul>
        <li>Construído com Spec-Driven Development (SDD) e TDD, com rastreabilidade completa (PRD → Spec → Testes → Código).</li>
        <li>Domínio puro em Java 21 + Spring Boot 3 validado via ArchUnit, snapshots imutáveis e verificação de reprodutibilidade.</li>
        <li>61 testes automatizados (57 JUnit 5/ArchUnit + 4 Angular), Flyway, RFC 7807 (<code>ProblemDetail</code>) e JaCoCo no CI.</li>
        <li>Front-end em Angular 19 (standalone + signals) publicado no Netlify integrado à API REST no Render.</li>
      </ul>
      <p><a href="https://consorcio-platform-lab.netlify.app"><strong>Ver demo online →</strong></a><br/>
      <a href="https://github.com/ValeItalo/consorcio-platform">Ver projeto e documentação →</a></p>
    </td>
  </tr>
</table>

### Foody Order Tracker - Rastreamento de pedidos (2026)

<table>
  <tr>
    <td width="40%" valign="middle" align="center">
      <a href="https://github.com/ValeItalo/foody-order-tracker">
        <img src="https://github.com/user-attachments/assets/99773772-ed69-4cac-9743-7d8d041eb032" alt="Prévia do Foody Order Tracker" width="100%">
      </a>
    </td>
    <td width="60%" valign="middle">
      <p>Aplicação full stack para cadastro de usuários, autenticação e gerenciamento de pedidos de delivery, com acompanhamento de status e regras de negócio explícitas.</p>
      <strong>Destaques técnicos</strong>
      <ul>
        <li>Java 21, Spring Boot, Spring Security e JWT.</li>
        <li>Arquitetura em camadas, DTOs e validação de dados.</li>
        <li>TDD, testes unitários e de integração.</li>
        <li>JaCoCo para cobertura e SpotBugs para análise estática.</li>
        <li>React, TypeScript, Material UI e SQLite.</li>
        <li>Flyway para versionamento do esquema do banco.</li>
      </ul>
      <a href="https://github.com/ValeItalo/foody-order-tracker"><strong>Ver projeto e documentação →</strong></a>
    </td>
  </tr>
</table>

### Sonhador - Jogo 2D de ação e defesa em PWA (2026)

<table>
  <tr>
    <td width="40%" valign="middle" align="center">
      <a href="https://sonhador.valeitalo.dev/">
        <img src="assets/sonhador.jpg" alt="Prévia do jogo Sonhador" width="100%">
      </a>
    </td>
    <td width="60%" valign="middle">
      <p>Jogo 2D de ação e defesa em visão 3/4 desenvolvido em TypeScript e Phaser 3, jogável no navegador e instalável como PWA no celular com suporte offline.</p>
      <strong>Destaques técnicos</strong>
      <ul>
        <li>Arquitetura de jogo em TypeScript + Phaser 3 com ondas progressivas, upgrade de torres e pathfinding em labirinto.</li>
        <li>PWA instalável no Android (manifest, Service Worker, modo offline, tela cheia horizontal e controles multi-touch).</li>
        <li>Renderização 2× HiDPI (2560×1440) com Web Audio procedural, 3 trilhas musicais e mixer individual salvo.</li>
        <li>Minigames integrados (memória e quebra-cabeça com cronômetro e recordes) e build otimizado com Vite.</li>
      </ul>
      <p><a href="https://sonhador.valeitalo.dev/"><strong>Jogar online (navegador / PWA) →</strong></a></p>
    </td>
  </tr>
</table>

### Luna Fashion - Site para salão de beleza (2024)

<table>
  <tr>
    <td width="40%" valign="middle" align="center">
      <a href="https://github.com/ValeItalo/salao-luna-fashion">
        <img src="https://github.com/user-attachments/assets/e03f126a-97c0-4a0e-8b2f-b0d8c3438527" alt="Prévia do projeto Luna Fashion" width="100%">
      </a>
    </td>
    <td width="60%" valign="middle">
      <p>Projeto integrador da UNIVESP para um salão de beleza, com interface em Angular e API desenvolvida com Java 17 e Spring Boot 3.</p>
      <strong>Tecnologias:</strong> Angular · TypeScript · Java 17 · Spring Boot 3
      <p><a href="https://github.com/ValeItalo/salao-luna-fashion"><strong>Ver front-end →</strong></a><br/>
      <a href="https://github.com/ValeItalo/salao-luna-fashion-api">Ver API Java →</a></p>
    </td>
  </tr>
</table>

### Sorveteria App - HTML, CSS e JavaScript puro (2022)

<table>
  <tr>
    <td width="40%" valign="middle" align="center">
      <a href="https://github.com/ValeItalo/Sorveteria-app">
        <img src="https://github.com/user-attachments/assets/9538eed7-8e38-4e10-b818-88cca7d01be8" alt="Prévia do Sorveteria App" width="100%">
      </a>
    </td>
    <td width="60%" valign="middle">
      <p>Meu primeiro projeto solo de desenvolvimento, criado com JavaScript, HTML e CSS puros, sem frameworks. Foi onde comecei a transformar lógica em interfaces e construir minha base como desenvolvedor.</p>
      <strong>Tecnologias:</strong> JavaScript · HTML · CSS
      <p><a href="https://github.com/ValeItalo/Sorveteria-app"><strong>Ver projeto no GitHub →</strong></a></p>
    </td>
  </tr>
</table>

## 💼 Experiência profissional

**Desenvolvedor Full Stack / DevOps Júnior** · Vivo (Telefônica Brasil)  
Diretoria de Transformação Digital · Mar/2023 – Ago/2026 (estágio até Nov/2024)

Desenvolvimento, sustentação e automação de sistemas corporativos: microsserviços e APIs REST em Java, telas e dashboards em Angular, automações com Selenium, Docker e pipelines GitLab CI/CD. Mais detalhes no portfólio [valeitalo.dev](https://valeitalo.dev).

## 🎓 Formação

- **Bacharelado em Inteligência Artificial** — UNIVESP · Jul/2026 – em andamento
- **Bacharelado em Tecnologia da Informação** — UNIVESP · Jul/2022 – Jun/2025
- **Tecnólogo em Comunicação Institucional** — Estácio · Jul/2020 – Jun/2022
- **Yellow Belt Lean Six Sigma**

## 🛠️ Stack

| Área | Tecnologias |
|---|---|
| Back-end | Java 8/17/21, Spring Boot, APIs REST, microsserviços |
| Front-end | Angular, TypeScript, RxJS, HTML, CSS/SCSS, Bootstrap |
| Dados | SQL Server, MySQL, MongoDB, SQLite |
| Testes e qualidade | JUnit, Mockito, ArchUnit, testes de integração, JaCoCo, SpotBugs |
| DevOps | Git, GitLab CI/CD, Docker, Rancher, Harbor, Linux |
| Automação | Playwright, Selenium, RPA, Camunda Modeler (BPMN) |
| Tecnologias complementares | React, Vite, Material UI |

## 🌱 Aprendizado contínuo

Aprofundando meus conhecimentos em Java, Angular, qualidade de software e Inteligência Artificial, com foco na construção de aplicações bem estruturadas, testáveis e alinhadas às necessidades de negócio.
