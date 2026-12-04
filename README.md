# Augusto-AJL.github.io

from pathlib import Path

html = """<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Currículo de Augusto José Longo — Jovem Aprendiz na área de Automação.">
  <title>Currículo | Augusto José Longo</title>
  <style>
    :root {
      --green: #21634f;
      --green-dark: #174638;
      --green-soft: #eaf3ef;
      --ink: #26332f;
      --muted: #65736e;
      --line: #dce6e1;
      --paper: #ffffff;
      --background: #edf2ef;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 36px 18px;
      background: var(--background);
      color: var(--ink);
      font-family: "Segoe UI", Arial, sans-serif;
      font-size: 14px;
      line-height: 1.6;
    }

    .resume {
      width: 100%;
      max-width: 900px;
      margin: 0 auto;
      overflow: hidden;
      background: var(--paper);
      border: 1px solid #e2e9e5;
      border-radius: 14px;
      box-shadow: 0 16px 42px rgba(28, 57, 45, 0.10);
    }

    .top {
      position: relative;
      padding: 42px 54px 34px;
      color: #fff;
      background: linear-gradient(125deg, var(--green-dark), var(--green));
    }

    .top::after {
      content: "";
      position: absolute;
      width: 210px;
      height: 210px;
      top: -112px;
      right: -48px;
      border: 1px solid rgba(255,255,255,.18);
      border-radius: 50%;
      box-shadow: 0 0 0 24px rgba(255,255,255,.04), 0 0 0 48px rgba(255,255,255,.035);
    }

    .eyebrow {
      margin: 0 0 7px;
      color: #cfe4d9;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 2px;
      text-transform: uppercase;
    }

    h1 {
      position: relative;
      z-index: 1;
      margin: 0;
      font-size: 32px;
      line-height: 1.2;
      letter-spacing: .2px;
    }

    .target {
      display: inline-block;
      margin-top: 14px;
      padding: 6px 12px;
      border: 1px solid rgba(255,255,255,.32);
      border-radius: 30px;
      color: #f3faf6;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: .3px;
    }

    .contact {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px 24px;
      margin-top: 25px;
      padding-top: 19px;
      border-top: 1px solid rgba(255,255,255,.22);
      color: #edf6f1;
      font-size: 12px;
    }

    .contact-item {
      min-width: 0;
      overflow-wrap: anywhere;
    }

    .contact-label {
      display: block;
      margin-bottom: 2px;
      color: #c5ded2;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .content {
      padding: 12px 54px 44px;
    }

    section { margin-top: 27px; }

    h2 {
      display: flex;
      align-items: center;
      gap: 11px;
      margin: 0 0 13px;
      color: var(--green-dark);
      font-size: 14px;
      font-weight: 800;
      letter-spacing: 1.1px;
      text-transform: uppercase;
    }

    h2::before {
      content: "";
      display: inline-block;
      width: 5px;
      height: 19px;
      border-radius: 5px;
      background: var(--green);
    }

    .profile {
      margin: 0;
      color: #46534e;
      font-size: 14px;
      line-height: 1.8;
    }

    .education-list {
      display: grid;
      gap: 11px;
    }

    .education-item {
      position: relative;
      padding: 13px 16px 12px 18px;
      border: 1px solid var(--line);
      border-radius: 9px;
      background: #fcfdfc;
    }

    .education-item::before {
      content: "";
      position: absolute;
      top: 17px;
      bottom: 17px;
      left: 0;
      width: 3px;
      border-radius: 0 4px 4px 0;
      background: #8bb7a2;
    }

    .course {
      display: block;
      margin: 0 0 3px;
      color: #2b3933;
      font-size: 13px;
      font-weight: 700;
      line-height: 1.45;
    }

    .institution {
      display: block;
      margin-top: 3px;
      color: var(--muted);
      font-size: 12px;
    }

    .period {
      display: inline-block;
      margin-top: 4px;
      color: var(--green);
      font-size: 12px;
      font-weight: 700;
    }

    .footer {
      margin-top: 30px;
      padding-top: 13px;
      border-top: 1px solid var(--line);
      color: #87938d;
      font-size: 10px;
      text-align: center;
    }

    @media (max-width: 640px) {
      body { padding: 0; background: #fff; }
      .resume { border: 0; border-radius: 0; box-shadow: none; }
      .top { padding: 32px 24px 27px; }
      h1 { font-size: 27px; }
      .contact { grid-template-columns: 1fr; gap: 9px; }
      .content { padding: 8px 24px 32px; }
    }

    @media print {
      @page { size: A4; margin: 12mm; }
      body { padding: 0; background: #fff; }
      .resume { max-width: none; border: 0; border-radius: 0; box-shadow: none; }
      .top { print-color-adjust: exact; -webkit-print-color-adjust: exact; }
      .education-item { break-inside: avoid; }
    }
  </style>
</head>
<body>
  <main class="resume">
    <header class="top">
      <p class="eyebrow">Currículo profissional</p>
      <h1>Augusto José Longo</h1>
      <span class="target">Jovem Aprendiz · Área de Automação</span>

      <div class="contact">
        <div class="contact-item">
          <span class="contact-label">E-mail</span>
          augustojlongo@gmail.com
        </div>
        <div class="contact-item">
          <span class="contact-label">Telefone</span>
          (+55) 47 98828-4941
        </div>
        <div class="contact-item">
          <span class="contact-label">Endereço</span>
          Rio dos Cedros, Bairro Dolorata, Rua Duque de Caxias, 1010
        </div>
      </div>
    </header>

    <div class="content">
      <section>
        <h2>Objetivo profissional</h2>
        <p class="profile">Jovem Aprendiz — Área de Automação.</p>
      </section>

      <section>
        <h2>Perfil</h2>
        <p class="profile">
          Estudante do curso Auxiliar em Instalações Elétricas, Automação e
          Processos de Apoio Industrial no SENAI e do segundo ano do Ensino
          Médio Técnico em Administração na Escola de Ensino Básico Professor
          Giovani Trentini. Possui formação concluída em Aprendizagem Industrial
          em Programador de Sistemas da Informação e cursos de robótica. Busca
          uma oportunidade como Jovem Aprendiz na área de automação para
          desenvolver conhecimentos e adquirir experiência profissional.
        </p>
      </section>

      <section>
        <h2>Formação</h2>
        <div class="education-list">
          <article class="education-item">
            <strong class="course">Ensino Médio Técnico em Administração</strong>
            <span class="institution">Escola de Ensino Básico Professor Giovani Trentini</span>
            <span class="period">2025 a 2027 — Concluindo</span>
          </article>

          <article class="education-item">
            <strong class="course">Ensino Fundamental</strong>
            <span class="period">2016 a 2024 — Concluído</span>
          </article>

          <article class="education-item">
            <strong class="course">Auxiliar em Instalações Elétricas, Automação e Processos de Apoio Industrial — SENAI</strong>
            <span class="period">Janeiro de 2026 a dezembro de 2026 — Concluindo</span>
          </article>

          <article class="education-item">
            <strong class="course">Aprendizagem Industrial em Programador de Sistemas da Informação — SENAI</strong>
            <span class="period">Janeiro de 2025 a dezembro de 2025 — Concluído</span>
          </article>

          <article class="education-item">
            <strong class="course">Robotics 1-2-3 EDUCAR RDC</strong>
            <span class="period">2018 a 2022 — Concluído</span>
          </article>

          <article class="education-item">
            <strong class="course">Robótica Inventors EDUCAR RDC</strong>
            <span class="period">2017 a 2018 — Concluído</span>
          </article>
        </div>
      </section>

      <footer class="footer">Augusto José Longo · Currículo — Jovem Aprendiz</footer>
    </div>
  </main>
</body>
</html>
"""

path = Path("/mnt/data/curriculo_augusto_automacao_formatado.html")
path.write_text(html, encoding="utf-8")
print(f"Arquivo HTML criado: {path}")
