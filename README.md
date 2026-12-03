# debmap
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DND Agro — Gestão Comercial & Escoamento para Propriedades Rurais</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-obsidian: #0d0c0a;
      --bg-charcoal: #151310;
      --bg-card: #1b1814;
      --paper-cream: #f3ead8;
      --paper-soft: #d8ccb4;
      --gold: #c9a24b;
      --gold-bright: #e4c16e;
      --gold-muted: rgba(201, 162, 75, 0.32);
      --rust-earth: #2a2218;
      --text-muted: #b5a78e;
      --border-gold: 1px solid rgba(201, 162, 75, 0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--bg-obsidian);
      color: var(--paper-cream);
      font-family: 'Plus Jakarta Sans', sans-serif;
      line-height: 1.65;
      background-image:
        radial-gradient(circle at 50% 0%, rgba(201, 162, 75, 0.11), transparent 55%),
        repeating-linear-gradient(
          0deg,
          rgba(255, 255, 255, 0.012) 0px,
          rgba(255, 255, 255, 0.012) 1px,
          transparent 1px,
          transparent 4px
        );
    }

    h1, h2, h3, .font-display {
      font-family: 'Cinzel', serif;
      letter-spacing: 0.06em;
    }

    .font-serif-vintage {
      font-family: 'Cormorant Garamond', serif;
    }

    .container {
      width: min(1140px, 92%);
      margin: 0 auto;
    }

    /* Moldura dupla rústica */
    .vintage-frame {
      border: var(--border-gold);
      outline: 1px solid rgba(201, 162, 75, 0.14);
      outline-offset: -7px;
    }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(13, 12, 10, 0.92);
      backdrop-filter: blur(8px);
      border-bottom: var(--border-gold);
    }

    .nav-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 0;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
      color: var(--paper-cream);
    }

    .brand-logo-slot {
      width: 48px;
      height: 48px;
      border-radius: 50%;
      border: 1.5px solid var(--gold);
      background: var(--bg-card);
      display: grid;
      place-items: center;
      overflow: hidden;
      flex-shrink: 0;
    }

    .brand-logo-slot img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .brand-name {
      font-family: 'Cinzel', serif;
      font-weight: 700;
      font-size: 1.15rem;
      color: var(--gold-bright);
      letter-spacing: 0.1em;
    }

    .brand-sub {
      display: block;
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: var(--text-muted);
    }

    nav {
      display: flex;
      align-items: center;
      gap: 24px;
    }

    nav a {
      color: var(--paper-soft);
      text-decoration: none;
      font-size: 0.88rem;
      letter-spacing: 0.05em;
      transition: color 0.2s ease;
    }

    nav a:hover {
      color: var(--gold-bright);
    }

    .btn-gold {
      display: inline-block;
      background: linear-gradient(135deg, var(--gold-bright), var(--gold));
      color: #120f0a;
      font-weight: 700;
      text-decoration: none;
      padding: 12px 24px;
      border-radius: 2px;
      font-size: 0.85rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      border: 1px solid var(--gold-bright);
      cursor: pointer;
      transition: transform 0.2s ease, filter 0.2s ease;
    }

    .btn-gold:hover {
      transform: translateY(-1px);
      filter: brightness(1.06);
    }

    .btn-outline {
      display: inline-block;
      background: transparent;
      color: var(--gold-bright);
      text-decoration: none;
      padding: 12px 24px;
      border-radius: 2px;
      font-size: 0.85rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      border: var(--border-gold);
      transition: background 0.2s ease, color 0.2s ease;
    }

    .btn-outline:hover {
      background: rgba(201, 162, 75, 0.12);
    }

    /* Hero */
    .hero {
      padding: 76px 0 68px;
      border-bottom: var(--border-gold);
    }

    .hero-box {
      background: linear-gradient(160deg, rgba(27, 24, 20, 0.96), rgba(16, 14, 11, 0.98));
      padding: clamp(32px, 6vw, 72px);
      text-align: center;
      position: relative;
    }

    .est-badge {
      display: inline-block;
      padding: 6px 16px;
      border: var(--border-gold);
      color: var(--gold-bright);
      font-size: 0.75rem;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      margin-bottom: 22px;
      background: rgba(201, 162, 75, 0.07);
    }

    .hero h1 {
      font-size: clamp(2rem, 4.5vw, 3.4rem);
      color: var(--paper-cream);
      line-height: 1.2;
      margin-bottom: 18px;
    }

    .hero h1 span {
      color: var(--gold-bright);
    }

    .hero-lead {
      max-width: 720px;
      margin: 0 auto 32px;
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.25rem, 2.2vw, 1.55rem);
      color: var(--paper-soft);
      font-style: italic;
    }

    .hero-actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 14px;
      margin-bottom: 42px;
    }

    .hero-metrics {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
      border-top: var(--border-gold);
      padding-top: 28px;
      text-align: center;
    }

    .metric strong {
      display: block;
      font-family: 'Cinzel', serif;
      font-size: 1.35rem;
      color: var(--gold-bright);
    }

    .metric span {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    /* Seções */
    section {
      padding: 72px 0;
      border-bottom: 1px solid rgba(201, 162, 75, 0.16);
    }

    .section-header {
      text-align: center;
      max-width: 680px;
      margin: 0 auto 46px;
    }

    .section-kicker {
      color: var(--gold);
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.2em;
      margin-bottom: 8px;
      display: block;
    }

    .section-header h2 {
      font-size: clamp(1.5rem, 3vw, 2.25rem);
      color: var(--paper-cream);
      margin-bottom: 12px;
    }

    .divider-gold {
      width: 90px;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold-bright), transparent);
      margin: 0 auto 14px;
    }

    .section-header p {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    /* Grids */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .card {
      background: var(--bg-card);
      border: var(--border-gold);
      padding: 28px;
      border-radius: 2px;
      transition: transform 0.25s ease, border-color 0.25s ease;
    }

    .card:hover {
      transform: translateY(-3px);
      border-color: var(--gold-bright);
    }

    .card-num {
      font-family: 'Cinzel', serif;
      color: var(--gold);
      font-size: 0.85rem;
      letter-spacing: 0.14em;
      margin-bottom: 10px;
      display: block;
    }

    .card h3 {
      font-size: 1.12rem;
      color: var(--gold-bright);
      margin-bottom: 12px;
    }

    .card p {
      color: var(--paper-soft);
      font-size: 0.94rem;
    }

    /* Metodologia em 4 etapas */
    .steps-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 18px;
    }

    .step-box {
      background: var(--bg-charcoal);
      border: var(--border-gold);
      padding: 24px 20px;
      position: relative;
    }

    .step-tag {
      font-family: 'Cinzel', serif;
      font-size: 1.5rem;
      color: var(--gold);
      margin-bottom: 8px;
      display: block;
    }

    .step-box h3 {
      font-size: 1rem;
      color: var(--paper-cream);
      margin-bottom: 8px;
    }

    .step-box p {
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    /* Contato */
    .contact-box {
      background: var(--bg-card);
      border: var(--border-gold);
      padding: clamp(28px, 5vw, 48px);
      display: grid;
      grid-template-columns: 1fr 1.1fr;
      gap: 36px;
      align-items: start;
    }

    .contact-info h3 {
      color: var(--gold-bright);
      font-size: 1.35rem;
      margin-bottom: 12px;
    }

    .contact-info p {
      color: var(--paper-soft);
      margin-bottom: 18px;
      font-size: 0.95rem;
    }

    .contact-list {
      list-style: none;
      color: var(--text-muted);
      font-size: 0.9rem;
    }

    .contact-list li {
      padding: 8px 0;
      border-bottom: 1px solid rgba(201, 162, 75, 0.14);
    }

    .contact-list strong {
      color: var(--gold-bright);
    }

    form {
      display: grid;
      gap: 14px;
    }

    label {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--gold-bright);
      display: block;
      margin-bottom: 5px;
    }

    input, select, textarea {
      width: 100%;
      background: var(--bg-obsidian);
      border: 1px solid rgba(201, 162, 75, 0.35);
      color: var(--paper-cream);
      padding: 11px 13px;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.92rem;
      border-radius: 2px;
    }

    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--gold-bright);
    }

    .form-status {
      font-size: 0.88rem;
      color: var(--gold-bright);
      min-height: 20px;
    }

    /* Footer */
    footer {
      padding: 36px 0;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.85rem;
      background: #090807;
    }

    footer strong {
      color: var(--gold-bright);
      font-family: 'Cinzel', serif;
      letter-spacing: 0.08em;
    }

    /* Responsivo */
    @media (max-width: 900px) {
      .grid-3, .steps-grid, .contact-box {
        grid-template-columns: 1fr;
      }
      nav {
        display: none;
      }
    }

    @media (max-width: 600px) {
      .hero-metrics {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container nav-wrap">
      <a href="#" class="brand">
        <div class="brand-logo-slot" title="Substitua por logo.png no repositório">
          <!-- Quando subir sua logo como logo.png, descomente a linha abaixo e remova o SVG -->
          <!-- <img src="logo.png" alt="Logo DND Agro"> -->
          <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#e4c16e" stroke-width="1.6">
            <path d="M12 3v18M5 8c2.5 0 4.5 1.5 7 3.5C14.5 9.5 16.5 8 19 8M6 15c2.5 0 4.5 1.2 6 2.8 1.5-1.6 3.5-2.8 6-2.8"/>
          </svg>
        </div>
        <div>
          <span class="brand-name">DND AGRO</span>
          <span class="brand-sub">Gestão &amp; Escoamento Rural</span>
        </div>
      </a>

      <nav>
        <a href="#gargalos">Gargalos</a>
        <a href="#atuacao">Atuação</a>
        <a href="#metodo">Como Trabalhamos</a>
        <a href="#contato">Contato</a>
      </nav>

      <a href="#contato" class="btn-gold">Diagnóstico</a>
    </div>
  </header>

  <section class="hero">
    <div class="container">
      <div class="hero-box vintage-frame">
        <span class="est-badge">Tradição do Campo • Estratégia de Mercado</span>
        <h1>Produzir bem é metade do caminho. <span>Vender com margem</span> sustenta a fazenda.</h1>
        <p class="hero-lead">
          A DND Agro estrutura a gestão comercial de propriedades rurais que enfrentam dificuldades em vendas, dependência de poucos compradores ou perda de margem na porteira.
        </p>
        <div class="hero-actions">
          <a href="#contato" class="btn-gold">Solicitar Avaliação da Propriedade</a>
          <a href="#atuacao" class="btn-outline">Conhecer a Gestão</a>
        </div>
        <div class="hero-metrics">
          <div class="metric">
            <strong>+Canais</strong>
            <span>Ampliação de compradores e rotas comerciais</span>
          </div>
          <div class="metric">
            <strong>Margem Real</strong>
            <span>Controle de custos, frete e precificação</span>
          </div>
          <div class="metric">
            <strong>Previsibilidade</strong>
            <span>Planejamento de safra e giro de caixa</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="gargalos">
    <div class="container">
      <div class="section-header">
        <span class="section-kicker">Onde o Negócio Trava</span>
        <h2>Dores Comuns na Comercialização Rural</h2>
        <div class="divider-gold"></div>
        <p>Muitas propriedades têm boa produção, mas perdem dinheiro na hora de negociar, escoar ou fechar contratos.</p>
      </div>

      <div class="grid-3">
        <div class="card">
          <span class="card-num">01 // VENDAS</span>
          <h3>Falta de Rede Comercial</h3>
          <p>Dependência de atravessadores locais ou poucos compradores, reduzindo o poder de barganha no momento da colheita ou venda.</p>
        </div>
        <div class="card">
          <span class="card-num">02 // MARGEM</span>
          <h3>Venda Sem Precificação Clara</h3>
          <p>Fechamento de negócios sem calcular com precisão custos operacionais, armazenagem, logística e ponto de equilíbrio da fazenda.</p>
        </div>
        <div class="card">
          <span class="card-num">03 // FLUXO</span>
          <h3>Gargalos de Prazo e Entrega</h3>
          <p>Falta de calendário comercial alinhado à produção, gerando pressão de caixa e vendas apressadas abaixo do potencial.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="atuacao">
    <div class="container">
      <div class="section-header">
        <span class="section-kicker">A Solução DND Agro</span>
        <h2>Gestão Prática da Porteira ao Mercado</h2>
        <div class="divider-gold"></div>
        <p>Unimos organização de gestão rural com foco comercial para transformar produção estagnada em vendas recorrentes.</p>
      </div>

      <div class="grid-3">
        <div class="card">
          <span class="card-num">GESTÃO COMERCIAL</span>
          <h3>Prospecção e Carteira de Compradores</h3>
          <p>Mapeamos mercados regionais, indústrias, distribuidores e compradores diretos adequados ao perfil e volume da sua propriedade.</p>
        </div>
        <div class="card">
          <span class="card-num">CONTROLE &amp; PREÇO</span>
          <h3>Estruturação de Margens e Contratos</h3>
          <p>Organizamos metas de venda, condições comerciais, prazos e indicadores para que cada lote vendido gere resultado real.</p>
        </div>
        <div class="card">
          <span class="card-num">GOVERNANÇA DO NEGÓCIO</span>
          <h3>Rotina de Decisão e Acompanhamento</h3>
          <p>Acompanhamento próximo do produtor e da equipe administrativa para eliminar improvisos e dar segurança ao negócio rural.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="metodo">
    <div class="container">
      <div class="section-header">
        <span class="section-kicker">Passo a Passo</span>
        <h2>Como Atuamos na Propriedade</h2>
        <div class="divider-gold"></div>
        <p>Um processo direto, pé no chão e adaptado à realidade de cada operação agrícola ou pecuária.</p>
      </div>

      <div class="steps-grid">
        <div class="step-box">
          <span class="step-tag">I</span>
          <h3>Levantamento</h3>
          <p>Analisamos o que é produzido, gargalos atuais de venda, custos e histórico comercial.</p>
        </div>
        <div class="step-box">
          <span class="step-tag">II</span>
          <h3>Plano Comercial</h3>
          <p>Definimos canais de venda, metas de escoamento, tabelas de preço e prioridades.</p>
        </div>
        <div class="step-box">
          <span class="step-tag">III</span>
          <h3>Execução</h3>
          <p>Apoiamos negociações, organização de propostas, relacionamento e rotina de vendas.</p>
        </div>
        <div class="step-box">
          <span class="step-tag">IV</span>
          <h3>Revisão Contínua</h3>
          <p>Ajustamos rotas e estratégias conforme safra, demanda de mercado e caixa.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="contato">
    <div class="container">
      <div class="contact-box vintage-frame">
        <div class="contact-info">
          <span class="section-kicker">Fale com a DND Agro</span>
          <h3>Vamos Organizar as Vendas da Sua Propriedade</h3>
          <p>
            Preencha os dados ao lado para iniciar uma conversa inicial sobre os desafios comerciais da sua fazenda ou negócio rural.
          </p>
          <ul class="contact-list">
            <li><strong>Empresa:</strong> DND Agro</li>
            <li><strong>Foco:</strong> Gestão de negócios rurais com foco em vendas</li>
            <li><strong>Atendimento:</strong> Presencial e remoto conforme a região</li>
          </ul>
        </div>

        <form id="contactForm">
          <div>
            <label for="nome">Seu Nome</label>
            <input type="text" id="nome" name="nome" required placeholder="Ex.: João Pereira" />
          </div>
          <div>
            <label for="propriedade">Propriedade / Cidade-UF</label>
            <input type="text" id="propriedade" name="propriedade" required placeholder="Ex.: Fazenda Boa Vista — Maringá/PR" />
          </div>
          <div>
            <label for="segmento">Principal Atividade / Produto</label>
            <select id="segmento" name="segmento">
              <option value="Grãos e Lavouras">Grãos e Lavouras</option>
              <option value="Pecuária / Corte / Leite">Pecuária / Corte / Leite</option>
              <option value="Hortifrúti / Produção Regional">Hortifrúti / Produção Regional</option>
              <option value="Outros Negócios Rurais">Outros Negócios Rurais</option>
            </select>
          </div>
          <div>
            <label for="mensagem">Qual a principal dificuldade em vendas hoje?</label>
            <textarea id="mensagem" name="mensagem" rows="3" required placeholder="Ex.: dificuldade de fechar bons preços, poucos compradores, giro de estoque..."></textarea>
          </div>
          <button type="submit" class="btn-gold">Preparar Mensagem para WhatsApp</button>
          <div class="form-status" id="formStatus"></div>
        </form>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      <p><strong>DND AGRO</strong> — Gestão Comercial &amp; Apoio a Negócios Rurais</p>
      <p style="margin-top: 6px;">© <span id="year"></span> DND Agro. Todos os direitos reservados.</p>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();

    // Troque o número abaixo (com DDI 55 + DDD + número, só dígitos) para ativar o envio direto no WhatsApp
    const WHATSAPP_NUMBER = "5544999985942";

    document.getElementById('contactForm').addEventListener('submit', function (e) {
      e.preventDefault();
      const nome = document.getElementById('nome').value.trim();
      const prop = document.getElementById('propriedade').value.trim();
      const seg = document.getElementById('segmento').value;
      const msg = document.getElementById('mensagem').value.trim();

      const texto = `Olá, DND Agro! Me chamo ${nome} (${prop}). Atividade: ${seg}. Dificuldade em vendas: ${msg}`;
      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(texto)}`;

      document.getElementById('formStatus').textContent =
        "Mensagem montada! Lembre-se de colocar seu número real em WHATSAPP_NUMBER no código.";
      window.open(url, '_blank', 'noopener,noreferrer');
    });
  </script>
</body>
</html>
