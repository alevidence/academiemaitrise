[index.html](https://github.com/user-attachments/files/28520589/index.html)
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>L'Académie de la Maîtrise — La transformation en profondeur</title>
<meta name="description" content="200+ modules vidéo. Quatre programmes progressifs. Devenez l'auteur conscient de votre vie. Abonnement mensuel sans engagement.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%230f0f1a'/%3E%3Ctext x='16' y='23' text-anchor='middle' font-family='Georgia,serif' font-size='18' font-weight='bold' fill='%23C9A84C'%3EA%3C/text%3E%3C/svg%3E">
<style>
:root {
  --noir: #0f0f1a;
  --noir2: #16162a;
  --noir3: #1e1e35;
  --or: #C9A84C;
  --or-cl: #e8d49a;
  --or-dark: #a07830;
  --blanc: #ffffff;
  --gris: #8892a4;
  --gris-cl: #f4f4f6;
  --texte: #2a2a3e;
  --creme: #faf8f2;
}
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { font-family: 'Inter', sans-serif; background: var(--blanc); color: var(--texte); line-height: 1.7; overflow-x: hidden; }

/* ── NAV ── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  background: rgba(15,15,26,0.96); backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(201,168,76,0.15);
  padding: 0 40px; height: 68px;
  display: flex; align-items: center; justify-content: space-between;
}
.nav-logo { font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; letter-spacing: 0.18em; color: var(--or); text-transform: uppercase; font-weight: 600; text-decoration: none; }
.nav-links { display: flex; gap: 32px; list-style: none; }
.nav-links a { font-size: 0.72rem; letter-spacing: 0.12em; text-transform: uppercase; color: rgba(255,255,255,0.65); text-decoration: none; transition: color 0.2s; }
.nav-links a:hover { color: var(--or); }
.nav-cta { font-family: 'Inter', sans-serif; font-size: 0.7rem; font-weight: 600; letter-spacing: 0.1em; text-transform: uppercase; background: var(--or); color: var(--noir); padding: 9px 22px; border: none; cursor: pointer; text-decoration: none; transition: background 0.2s; }
.nav-cta:hover { background: var(--or-cl); }
.nav-hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; }
.nav-hamburger span { display: block; width: 22px; height: 2px; background: var(--or); }

/* ── HERO ── */
#hero {
  min-height: 100vh; background: var(--noir);
  display: flex; align-items: center; justify-content: center;
  text-align: center; padding: 120px 40px 80px;
  position: relative; overflow: hidden;
}
#hero::before {
  content: ''; position: absolute; inset: 0;
  background: radial-gradient(ellipse 80% 60% at 50% 30%, rgba(201,168,76,0.08) 0%, transparent 70%);
}
#hero::after {
  content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 1px;
  background: linear-gradient(90deg, transparent, rgba(201,168,76,0.3), transparent);
}
.hero-inner { position: relative; z-index: 1; max-width: 800px; }
.hero-badge { display: inline-block; font-family: 'Inter', sans-serif; font-size: 0.62rem; letter-spacing: 0.28em; color: var(--or); text-transform: uppercase; border: 1px solid rgba(201,168,76,0.35); padding: 6px 18px; margin-bottom: 36px; }
.hero-h1 { font-family: 'Cormorant Garamond', serif; font-size: clamp(2.4rem, 5vw, 4rem); color: var(--blanc); line-height: 1.1; font-weight: 300; margin-bottom: 28px; }
.hero-h1 em { color: var(--or); font-style: italic; }
.hero-sub { font-size: 0.95rem; color: rgba(255,255,255,0.55); max-width: 520px; margin: 0 auto 48px; line-height: 1.9; }
.hero-ctas { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; }
.btn-primary { font-family: 'Inter', sans-serif; font-size: 0.75rem; font-weight: 600; letter-spacing: 0.12em; text-transform: uppercase; background: var(--or); color: var(--noir); padding: 16px 40px; border: none; cursor: pointer; text-decoration: none; display: inline-block; transition: all 0.2s; }
.btn-primary:hover { background: var(--or-cl); transform: translateY(-1px); }
.btn-ghost { font-family: 'Inter', sans-serif; font-size: 0.75rem; font-weight: 500; letter-spacing: 0.12em; text-transform: uppercase; background: transparent; color: rgba(255,255,255,0.7); padding: 16px 40px; border: 1px solid rgba(255,255,255,0.2); cursor: pointer; text-decoration: none; display: inline-block; transition: all 0.2s; }
.btn-ghost:hover { border-color: var(--or); color: var(--or); }
.hero-stats { margin-top: 72px; display: flex; gap: 48px; justify-content: center; flex-wrap: wrap; padding-top: 48px; border-top: 1px solid rgba(255,255,255,0.08); }
.hero-stat { text-align: center; }
.hero-stat-num { font-family: 'Cormorant Garamond', serif; font-size: 2.2rem; color: var(--or); font-weight: 600; display: block; }
.hero-stat-label { font-size: 0.7rem; color: var(--gris); letter-spacing: 0.1em; text-transform: uppercase; margin-top: 4px; }

/* ── SECTIONS GÉNÉRALES ── */
section { padding: 100px 40px; }
.section-inner { max-width: 1100px; margin: 0 auto; }
.section-label { font-size: 0.62rem; letter-spacing: 0.28em; color: var(--or); text-transform: uppercase; margin-bottom: 16px; display: block; }
.section-h2 { font-family: 'Cormorant Garamond', serif; font-size: clamp(1.8rem, 3vw, 2.8rem); font-weight: 300; line-height: 1.2; margin-bottom: 20px; }
.section-h2.light { color: var(--blanc); }
.or-line { width: 48px; height: 1px; background: var(--or); margin: 0 0 36px; }
.or-line.center { margin: 0 auto 36px; }

/* ── MANIFESTE ── */
#manifeste { background: var(--creme); }
.manifeste-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
.manifeste-text p { font-size: 1rem; color: var(--texte); line-height: 1.95; margin-bottom: 20px; }
.manifeste-text p:first-of-type { font-family: 'Cormorant Garamond', serif; font-size: 1.4rem; font-weight: 300; line-height: 1.7; color: var(--texte); }
.manifeste-quote { background: var(--noir); padding: 48px 44px; border-left: 3px solid var(--or); }
.manifeste-quote blockquote { font-family: 'Cormorant Garamond', serif; font-size: 1.35rem; color: rgba(255,255,255,0.9); line-height: 1.8; font-style: italic; font-weight: 300; }
.manifeste-quote blockquote em { color: var(--or); font-style: normal; }
.manifeste-quote cite { display: block; margin-top: 24px; font-size: 0.7rem; color: var(--gris); letter-spacing: 0.12em; text-transform: uppercase; font-style: normal; }

/* ── PROBLÈME ── */
#probleme { background: var(--blanc); }
.prob-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 2px; margin-top: 48px; }
.prob-item { padding: 36px 32px; background: var(--gris-cl); border-top: 2px solid transparent; transition: border-color 0.3s; }
.prob-item:hover { border-top-color: var(--or); }
.prob-num { font-family: 'Cormorant Garamond', serif; font-size: 2.5rem; color: rgba(201,168,76,0.2); font-weight: 600; display: block; margin-bottom: 12px; }
.prob-item p { font-size: 0.9rem; color: var(--texte); line-height: 1.85; }

/* ── PROGRAMMES ── */
#programmes { background: var(--noir); }
.prog-intro { max-width: 640px; margin-bottom: 64px; }
.prog-tabs { display: flex; gap: 0; margin-bottom: 48px; border-bottom: 1px solid rgba(255,255,255,0.1); }
.prog-tab { font-family: 'Inter', sans-serif; font-size: 0.7rem; letter-spacing: 0.1em; text-transform: uppercase; padding: 14px 24px; color: var(--gris); background: none; border: none; cursor: pointer; border-bottom: 2px solid transparent; margin-bottom: -1px; transition: all 0.2s; }
.prog-tab.active, .prog-tab:hover { color: var(--or); border-bottom-color: var(--or); }
.prog-panel { display: none; }
.prog-panel.active { display: grid; grid-template-columns: 1fr 1fr; gap: 32px; }
.prog-card { background: var(--noir2); padding: 36px 32px; border: 1px solid rgba(255,255,255,0.06); transition: border-color 0.3s; }
.prog-card:hover { border-color: rgba(201,168,76,0.3); }
.prog-card-num { font-size: 0.62rem; letter-spacing: 0.22em; text-transform: uppercase; color: var(--or); margin-bottom: 14px; display: block; }
.prog-card h3 { font-family: 'Cormorant Garamond', serif; font-size: 1.15rem; color: var(--blanc); margin-bottom: 10px; font-weight: 400; line-height: 1.4; }
.prog-card p { font-size: 0.82rem; color: var(--gris); line-height: 1.75; }
.prog-overview { display: grid; grid-template-columns: repeat(4,1fr); gap: 20px; margin-top: 64px; padding-top: 48px; border-top: 1px solid rgba(255,255,255,0.08); }
.prog-ov-item { text-align: center; padding: 32px 20px; border: 1px solid rgba(255,255,255,0.06); transition: border-color 0.3s; cursor: pointer; }
.prog-ov-item:hover, .prog-ov-item.active { border-color: rgba(201,168,76,0.4); }
.prog-ov-item.active .prog-ov-name { color: var(--or); }
.prog-ov-num { font-size: 0.6rem; letter-spacing: 0.2em; color: var(--gris); text-transform: uppercase; margin-bottom: 10px; display: block; }
.prog-ov-name { font-family: 'Cormorant Garamond', serif; font-size: 1rem; color: rgba(255,255,255,0.8); margin-bottom: 8px; font-weight: 400; }
.prog-ov-count { font-size: 0.7rem; color: var(--gris); }
.prog-ov-count strong { color: var(--or); }

/* ── MÉTHODE ── */
#methode { background: var(--creme); }
.methode-steps { display: grid; grid-template-columns: repeat(3,1fr); gap: 40px; margin-top: 56px; }
.methode-step { padding: 40px 32px; background: var(--blanc); position: relative; }
.methode-step::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px; background: var(--or); }
.step-num { font-family: 'Cormorant Garamond', serif; font-size: 3rem; color: rgba(201,168,76,0.15); font-weight: 600; display: block; margin-bottom: 16px; line-height: 1; }
.methode-step h3 { font-family: 'Cormorant Garamond', serif; font-size: 1.2rem; color: var(--texte); margin-bottom: 14px; font-weight: 400; }
.methode-step p { font-size: 0.85rem; color: #5a5a72; line-height: 1.8; }
.methode-encadre { margin-top: 56px; background: var(--noir); padding: 56px 64px; display: grid; grid-template-columns: 1fr 2fr; gap: 56px; align-items: center; }
.methode-encadre-label { font-family: 'Cormorant Garamond', serif; font-size: 1.8rem; color: var(--or); font-weight: 300; line-height: 1.3; }
.methode-encadre-text { font-size: 0.9rem; color: rgba(255,255,255,0.7); line-height: 2; }
.methode-encadre-text strong { color: var(--blanc); }

/* ── FORMATEUR ── */
#formateur { background: var(--blanc); }
.formateur-grid { display: grid; grid-template-columns: 1fr 1.8fr; gap: 80px; align-items: start; }
.formateur-visual { background: var(--noir); padding: 64px 40px; text-align: center; position: relative; }
.formateur-visual::before { content: ''; position: absolute; inset: 0; background: radial-gradient(ellipse at 50% 0%, rgba(201,168,76,0.1), transparent 70%); }
.formateur-avatar { width: 120px; height: 120px; border-radius: 50%; background: var(--noir3); border: 2px solid rgba(201,168,76,0.3); margin: 0 auto 24px; display: flex; align-items: center; justify-content: center; position: relative; z-index: 1; }
.formateur-avatar-letter { font-family: 'Cormorant Garamond', serif; font-size: 3rem; color: var(--or); font-weight: 600; }
.formateur-visual-name { font-family: 'Cormorant Garamond', serif; font-size: 1.4rem; color: var(--blanc); font-weight: 300; position: relative; z-index: 1; margin-bottom: 8px; }
.formateur-visual-title { font-size: 0.7rem; color: var(--gris); letter-spacing: 0.1em; text-transform: uppercase; position: relative; z-index: 1; }
.formateur-credentials { margin-top: 32px; display: flex; flex-direction: column; gap: 12px; position: relative; z-index: 1; }
.cred-item { display: flex; align-items: center; gap: 12px; padding: 12px 16px; background: rgba(255,255,255,0.04); border-left: 2px solid var(--or); }
.cred-item span { font-size: 0.78rem; color: rgba(255,255,255,0.7); }
.formateur-content h2 { font-family: 'Cormorant Garamond', serif; font-size: clamp(1.8rem,3vw,2.8rem); font-weight: 300; margin-bottom: 16px; }
.formateur-content .or-line { margin-bottom: 28px; }
.formateur-content p { font-size: 0.9rem; color: #4a4a60; line-height: 1.95; margin-bottom: 18px; }
.formateur-content p:first-of-type { font-family: 'Cormorant Garamond', serif; font-size: 1.2rem; color: var(--texte); font-weight: 300; line-height: 1.8; }
.formateur-chiffres { display: grid; grid-template-columns: repeat(3,1fr); gap: 24px; margin-top: 40px; padding-top: 40px; border-top: 1px solid #e8e8f0; }
.form-chiffre { text-align: center; }
.form-chiffre-num { font-family: 'Cormorant Garamond', serif; font-size: 2.2rem; color: var(--or); font-weight: 600; display: block; }
.form-chiffre-label { font-size: 0.72rem; color: var(--gris); text-transform: uppercase; letter-spacing: 0.1em; margin-top: 4px; }

/* ── TÉMOIGNAGES ── */
#temoignages { background: var(--noir2); }
.temoignages-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 24px; margin-top: 56px; }
.temoignage { background: var(--noir3); padding: 36px 32px; border: 1px solid rgba(255,255,255,0.06); position: relative; }
.temoignage::before { content: '"'; font-family: 'Cormorant Garamond', serif; font-size: 5rem; color: rgba(201,168,76,0.15); position: absolute; top: 16px; left: 24px; line-height: 1; }
.temoignage-text { font-size: 0.88rem; color: rgba(255,255,255,0.75); line-height: 1.85; margin-bottom: 28px; padding-top: 32px; font-style: italic; }
.temoignage-author { display: flex; align-items: center; gap: 14px; }
.temoignage-avatar { width: 40px; height: 40px; border-radius: 50%; background: var(--noir); border: 1px solid rgba(201,168,76,0.2); display: flex; align-items: center; justify-content: center; font-family: 'Cormorant Garamond', serif; color: var(--or); font-size: 1rem; flex-shrink: 0; }
.temoignage-name { font-size: 0.8rem; color: rgba(255,255,255,0.85); font-weight: 500; }
.temoignage-role { font-size: 0.7rem; color: var(--gris); margin-top: 2px; }
.stars { color: var(--or); font-size: 0.75rem; margin-bottom: 16px; letter-spacing: 2px; }

/* ── TARIFS ── */
#tarifs { background: var(--creme); }
.tarifs-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 24px; margin-top: 56px; }
.tarif-card { background: var(--blanc); padding: 44px 36px; border: 1px solid #e0e0ee; position: relative; transition: transform 0.2s, box-shadow 0.2s; }
.tarif-card:hover { transform: translateY(-4px); box-shadow: 0 20px 60px rgba(0,0,0,0.08); }
.tarif-card.featured { background: var(--noir); border-color: var(--or); }
.tarif-card.featured::before { content: 'Plus populaire'; position: absolute; top: -12px; left: 50%; transform: translateX(-50%); background: var(--or); color: var(--noir); font-size: 0.62rem; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; padding: 4px 16px; white-space: nowrap; }
.tarif-name { font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--or); margin-bottom: 16px; display: block; }
.tarif-price { font-family: 'Cormorant Garamond', serif; font-size: 3rem; font-weight: 300; color: var(--texte); line-height: 1; margin-bottom: 6px; }
.tarif-card.featured .tarif-price { color: var(--blanc); }
.tarif-price sup { font-size: 1.2rem; vertical-align: top; margin-top: 8px; }
.tarif-price sub { font-size: 0.9rem; }
.tarif-period { font-size: 0.75rem; color: var(--gris); margin-bottom: 32px; display: block; }
.tarif-features { list-style: none; margin-bottom: 36px; display: flex; flex-direction: column; gap: 12px; }
.tarif-features li { font-size: 0.84rem; color: #4a4a60; display: flex; gap: 10px; align-items: flex-start; line-height: 1.5; }
.tarif-card.featured .tarif-features li { color: rgba(255,255,255,0.75); }
.tarif-features li::before { content: '◆'; color: var(--or); font-size: 0.5rem; margin-top: 5px; flex-shrink: 0; }
.tarif-btn { width: 100%; padding: 14px; font-family: 'Inter', sans-serif; font-size: 0.75rem; font-weight: 600; letter-spacing: 0.1em; text-transform: uppercase; cursor: pointer; border: 1px solid var(--or); background: transparent; color: var(--or); transition: all 0.2s; }
.tarif-btn:hover, .tarif-card.featured .tarif-btn { background: var(--or); color: var(--noir); }
.tarifs-note { text-align: center; margin-top: 32px; font-size: 0.78rem; color: var(--gris); }

/* ── FAQ ── */
#faq { background: var(--blanc); }
.faq-inner { max-width: 760px; margin: 0 auto; }
.faq-list { margin-top: 48px; }
.faq-item { border-bottom: 1px solid #e8e8f0; }
.faq-question { width: 100%; background: none; border: none; padding: 24px 0; display: flex; justify-content: space-between; align-items: center; cursor: pointer; text-align: left; }
.faq-question span { font-size: 0.95rem; color: var(--texte); font-weight: 500; line-height: 1.5; padding-right: 24px; }
.faq-icon { width: 24px; height: 24px; border: 1px solid var(--or); border-radius: 50%; display: flex; align-items: center; justify-content: center; flex-shrink: 0; color: var(--or); font-size: 1rem; transition: transform 0.3s; }
.faq-item.open .faq-icon { transform: rotate(45deg); }
.faq-answer { display: none; padding: 0 0 24px; font-size: 0.88rem; color: #5a5a72; line-height: 1.9; }
.faq-item.open .faq-answer { display: block; }

/* ── INSCRIPTION ── */
#inscription { background: var(--noir); }
.inscription-inner { max-width: 680px; margin: 0 auto; text-align: center; }
.inscription-inner .section-h2 { margin-bottom: 16px; }
.inscription-inner .or-line { margin: 0 auto 28px; }
.inscription-sub { font-size: 0.9rem; color: rgba(255,255,255,0.5); margin-bottom: 48px; line-height: 1.8; }
.form-wrap { background: var(--noir2); padding: 44px; border: 1px solid rgba(201,168,76,0.15); text-align: left; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 16px; }
.form-field label { display: block; font-size: 0.62rem; letter-spacing: 0.12em; text-transform: uppercase; color: var(--gris); margin-bottom: 8px; }
.form-field input, .form-field select { width: 100%; padding: 12px 16px; background: var(--noir3); border: 1px solid rgba(255,255,255,0.1); color: var(--blanc); font-family: 'Inter', sans-serif; font-size: 0.85rem; transition: border-color 0.2s; }
.form-field input:focus, .form-field select:focus { outline: none; border-color: var(--or); }
.form-field input::placeholder { color: rgba(255,255,255,0.25); }
.form-submit { width: 100%; padding: 16px; background: var(--or); color: var(--noir); font-family: 'Inter', sans-serif; font-size: 0.78rem; font-weight: 700; letter-spacing: 0.14em; text-transform: uppercase; border: none; cursor: pointer; margin-top: 8px; transition: background 0.2s; }
.form-submit:hover { background: var(--or-cl); }
.form-note { font-size: 0.7rem; color: var(--gris); text-align: center; margin-top: 16px; line-height: 1.6; }
.form-msg { font-size: 0.8rem; text-align: center; margin-top: 12px; min-height: 20px; }
.avantages { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; margin-bottom: 40px; }
.avantage { text-align: center; padding: 20px 12px; }
.av-num { font-family: 'Cormorant Garamond', serif; font-size: 1.6rem; color: var(--or); display: block; margin-bottom: 6px; }
.av-text { font-size: 0.72rem; color: var(--gris); line-height: 1.6; }

/* ── FOOTER ── */
footer { background: #08080f; padding: 60px 40px 40px; }
.footer-inner { max-width: 1100px; margin: 0 auto; }
.footer-top { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 48px; margin-bottom: 48px; }
.footer-brand-name { font-family: 'Cormorant Garamond', serif; font-size: 1.1rem; letter-spacing: 0.16em; color: var(--or); text-transform: uppercase; margin-bottom: 14px; }
.footer-brand-desc { font-size: 0.8rem; color: rgba(255,255,255,0.35); line-height: 1.8; }
.footer-col h4 { font-size: 0.62rem; letter-spacing: 0.18em; color: var(--or); text-transform: uppercase; margin-bottom: 20px; }
.footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 10px; }
.footer-col ul a { font-size: 0.78rem; color: rgba(255,255,255,0.4); text-decoration: none; transition: color 0.2s; }
.footer-col ul a:hover { color: var(--or); }
.footer-bottom { border-top: 1px solid rgba(255,255,255,0.06); padding-top: 24px; display: flex; justify-content: space-between; align-items: center; }
.footer-copy { font-size: 0.68rem; color: rgba(255,255,255,0.2); }
.footer-tagline { font-family: 'Cormorant Garamond', serif; font-size: 0.82rem; color: rgba(255,255,255,0.25); font-style: italic; }

/* ── RESPONSIVE ── */
@media (max-width: 900px) {
  nav { padding: 0 24px; }
  .nav-links, .nav-cta { display: none; }
  .nav-hamburger { display: flex; }
  section { padding: 72px 24px; }
  .manifeste-grid, .formateur-grid { grid-template-columns: 1fr; gap: 40px; }
  .prob-grid, .methode-steps, .temoignages-grid, .tarifs-grid { grid-template-columns: 1fr; }
  .prog-overview { grid-template-columns: repeat(2,1fr); }
  .prog-panel.active { grid-template-columns: 1fr; }
  .footer-top { grid-template-columns: 1fr 1fr; gap: 32px; }
  .footer-bottom { flex-direction: column; gap: 12px; text-align: center; }
  .form-row { grid-template-columns: 1fr; }
  .avantages { grid-template-columns: 1fr; }
  .methode-encadre { grid-template-columns: 1fr; gap: 24px; padding: 36px 28px; }
  .formateur-chiffres { grid-template-columns: repeat(3,1fr); }
}

/* ── ANIMATIONS ── */
.fade-in { opacity: 0; transform: translateY(24px); transition: opacity 0.7s ease, transform 0.7s ease; }
.fade-in.visible { opacity: 1; transform: translateY(0); }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">L'Académie de la Maîtrise</a>
  <ul class="nav-links">
    <li><a href="#manifeste">La vision</a></li>
    <li><a href="#programmes">Programmes</a></li>
    <li><a href="#methode">Méthode</a></li>
    <li><a href="#formateur">Le formateur</a></li>
    <li><a href="#tarifs">Tarifs</a></li>
  </ul>
  <a href="#tarifs" class="nav-cta">S'abonner</a>
  <div class="nav-hamburger" onclick="toggleMenu()"><span></span><span></span><span></span></div>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-inner">
    <div class="hero-badge">Plateforme de transformation en profondeur</div>
    <h1 class="hero-h1">Vous n'avez pas besoin<br>de plus d'information.<br>Vous avez besoin de <em>maîtrise</em>.</h1>
    <p class="hero-sub">147 modules vidéo. Quatre programmes progressifs. Une seule ambition : devenir l'auteur conscient de votre vie — dans chaque domaine, sans exception.</p>
    <div class="hero-ctas">
      <a href="#tarifs" class="btn-primary">Choisir mon abonnement</a>
      <a href="#programmes" class="btn-ghost">Découvrir les programmes</a>
    </div>
    <div class="hero-stats">
      <div class="hero-stat"><span class="hero-stat-num">147</span><span class="hero-stat-label">Modules vidéo</span></div>
      <div class="hero-stat"><span class="hero-stat-num">4</span><span class="hero-stat-label">Programmes progressifs</span></div>
      <div class="hero-stat"><span class="hero-stat-num">71h</span><span class="hero-stat-label">De contenu expert</span></div>
      <div class="hero-stat"><span class="hero-stat-num">∞</span><span class="hero-stat-label">Accès illimité</span></div>
    </div>
  </div>
</section>

<!-- MANIFESTE -->
<section id="manifeste">
  <div class="section-inner">
    <div class="manifeste-grid">
      <div class="manifeste-text fade-in">
        <span class="section-label">Notre conviction</span>
        <h2 class="section-h2">Ce qui change une vie n'est pas ce qu'on sait. C'est ce qu'on est devenu.</h2>
        <div class="or-line"></div>
        <p>Vous avez lu des dizaines de livres. Suivi des formations. Assisté à des séminaires. Regardé des centaines d'heures de contenu. Et pourtant, quelque chose résiste. Un écart persiste entre ce que vous savez et ce que vous vivez réellement.</p>
        <p>Ce n'est pas un manque de motivation. Ce n'est pas un défaut de volonté. C'est que la connaissance seule ne transforme pas. Ce qui transforme, c'est l'intégration profonde — répétée, ancrée, vécue de l'intérieur.</p>
        <p>L'Académie de la Maîtrise a été conçue pour ceux qui ont dépassé le stade des promesses rapides. Ceux qui veulent du fond. Du vrai. Du durable.</p>
      </div>
      <div class="fade-in">
        <div class="manifeste-quote">
          <blockquote>
            "La différence entre celui qui réussit et celui qui stagne n'est pas dans l'information qu'il possède. Elle est dans le niveau de <em>conscience</em> depuis lequel il agit — et dans la capacité à maintenir cet état sous pression."
          </blockquote>
          <cite>— Principe fondateur de l'Académie</cite>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROBLÈME -->
<section id="probleme">
  <div class="section-inner">
    <div class="fade-in">
      <span class="section-label">Vous vous reconnaissez ?</span>
      <h2 class="section-h2">Quatre réalités que personne n'ose nommer.</h2>
      <div class="or-line"></div>
    </div>
    <div class="prob-grid">
      <div class="prob-item fade-in">
        <span class="prob-num">01</span>
        <p>Vous avancez — mais vous sentez qu'une partie de vous ne suit pas entièrement. Un frein invisible. Une distance entre ce que vous voulez profondément et ce que vous vivez au quotidien.</p>
      </div>
      <div class="prob-item fade-in">
        <span class="prob-num">02</span>
        <p>Vous avez investi dans des formations, des coachings, des retraites. Certains ont allumé quelque chose. Mais rien n'a encore tout changé. Il manque une profondeur que les surfaces ne donnent pas.</p>
      </div>
      <div class="prob-item fade-in">
        <span class="prob-num">03</span>
        <p>Vous dirigez, vous créez, vous construisez. Mais le leadership intérieur — la maîtrise de soi en toutes conditions — reste le chantier non terminé. Le plus important. Et le plus négligé.</p>
      </div>
      <div class="prob-item fade-in">
        <span class="prob-num">04</span>
        <p>Vous cherchez du fond, pas du spectacle. De la substance, pas de la motivation à durée limitée. Quelque chose qui tienne dans le temps et dans la réalité de votre vie, pas sur scène.</p>
      </div>
    </div>
  </div>
</section>

<!-- PROGRAMMES -->
<section id="programmes">
  <div class="section-inner">
    <div class="prog-intro fade-in">
      <span class="section-label">Le catalogue</span>
      <h2 class="section-h2 light">Quatre programmes. Une progression complète.</h2>
      <div class="or-line"></div>
      <p style="font-size:0.9rem;color:var(--gris);line-height:1.9;">Du premier éveil à l'intégration finale. Chaque programme s'appuie sur le précédent, sans jamais le rendre obligatoire. Vous entrez là où vous êtes. Vous avancez à votre rythme.</p>
    </div>

    <div class="prog-overview">
      <div class="prog-ov-item active" onclick="switchProg(0)">
        <span class="prog-ov-num">Programme 0</span>
        <div class="prog-ov-name">L'Éveil</div>
        <div class="prog-ov-count"><strong>8</strong> modules · Accès gratuit</div>
      </div>
      <div class="prog-ov-item" onclick="switchProg(1)">
        <span class="prog-ov-num">Programme 1</span>
        <div class="prog-ov-name">Le Code du Désir</div>
        <div class="prog-ov-count"><strong>32</strong> modules · Fondations</div>
      </div>
      <div class="prog-ov-item" onclick="switchProg(2)">
        <span class="prog-ov-num">Programme 2</span>
        <div class="prog-ov-name">L'Ascension</div>
        <div class="prog-ov-count"><strong>47</strong> modules · Maîtrise</div>
      </div>
      <div class="prog-ov-item" onclick="switchProg(3)">
        <span class="prog-ov-num">Programme 3</span>
        <div class="prog-ov-name">La Haute École</div>
        <div class="prog-ov-count"><strong>60</strong> modules · Excellence</div>
      </div>
    </div>

    <div style="margin-top:48px;">
      <div class="prog-panel active" id="prog-0">
        <div class="prog-card"><span class="prog-card-num">0.1</span><h3>Décoder sa Trajectoire — La Vision qui Précède Tout</h3><p>Comprendre d'où vous venez, où vous êtes, et où vous voulez vraiment aller. La clarté qui précède toute transformation.</p></div>
        <div class="prog-card"><span class="prog-card-num">0.2</span><h3>Les Graines du Possible — Transformer ses Désirs en Cap</h3><p>Passer du désir vague à l'intention précise. Comment aligner ce que vous voulez avec ce que vous êtes prêt à construire.</p></div>
        <div class="prog-card"><span class="prog-card-num">0.3</span><h3>Le Feu Intérieur — Ce qui Brûle en Vous</h3><p>Identifier la source profonde de votre motivation — celle qui ne s'éteint pas sous pression. Le carburant de toute vie accomplie.</p></div>
        <div class="prog-card"><span class="prog-card-num">0.4</span><h3>L'Action Malgré Tout — Briser le Cycle de l'Inertie</h3><p>Comprendre pourquoi vous n'agissez pas, même quand vous savez quoi faire. Et comment sortir définitivement de cette prison.</p></div>
        <div class="prog-card"><span class="prog-card-num">0.5</span><h3>Les Prédateurs Silencieux — Ces Pensées qui Vous Freinent</h3><p>Identifier les croyances invisibles qui sabotent vos résultats. Voir enfin ce qui opère en coulisses depuis des années.</p></div>
        <div class="prog-card"><span class="prog-card-num">0.6</span><h3>Le Nettoyage Mental — Reprendre Possession de Votre Esprit</h3><p>Techniques concrètes pour désencombrer votre espace mental et reprendre le contrôle de ce qui occupe votre attention.</p></div>
        <div class="prog-card"><span class="prog-card-num">0.7</span><h3>Le Tribunal du Doute — Ces Voix qui Jugent et Condamnent</h3><p>Reconnaître et neutraliser le critique intérieur. Comprendre d'où il vient et pourquoi il n'a aucune autorité sur votre avenir.</p></div>
        <div class="prog-card"><span class="prog-card-num">0.8</span><h3>L'Acquittement — Se Libérer de Tout Verdict Intérieur</h3><p>Le module de clôture de l'Éveil. Vous prononcez votre propre acquittement et posez les bases de ce qui vient ensuite.</p></div>
      </div>

      <div class="prog-panel" id="prog-1">
        <div class="prog-card"><span class="prog-card-num">1.1 — 1.8</span><h3>La Mécanique du Désir et les Fondations</h3><p>Comprendre ce qui vous fait vraiment vibrer. Se connecter à ce qui compte. Entrer dans la présence totale comme outil de performance.</p></div>
        <div class="prog-card"><span class="prog-card-num">1.9 — 1.16</span><h3>La Fréquence du Succès et les Émotions</h3><p>Comment attirer ce que vous voulez. Utiliser vos émotions comme levier, pas comme obstacle. Identifier le mur invisible qui bloque l'abondance.</p></div>
        <div class="prog-card"><span class="prog-card-num">1.17 — 1.24</span><h3>Reprogrammer et Visualiser</h3><p>La gratitude comme outil de transformation. Les rituels du gagnant. Réécrire son futur. La visualisation multisensorielle avancée.</p></div>
        <div class="prog-card"><span class="prog-card-num">1.25 — 1.32</span><h3>L'Action Inspirée et le Plan de Vie</h3><p>La patience stratégique. Agir depuis la force, pas la peur. Reconnaître les portes qui s'ouvrent. Construire votre feuille de route personnelle.</p></div>
      </div>

      <div class="prog-panel" id="prog-2">
        <div class="prog-card"><span class="prog-card-num">Bloc A</span><h3>L'Ingénierie Mentale — 8 modules</h3><p>Cartographier votre terrain intérieur. Reprogrammer vos filtres de perception. Récupérer votre énergie personnelle. La discipline libératrice.</p></div>
        <div class="prog-card"><span class="prog-card-num">Bloc B</span><h3>Créer sa Réalité — 8 modules</h3><p>La création consciente en 7 étapes. La vision vivante. S'accorder à ce qu'on veut. Le plan de 90 jours pour transformer votre vie.</p></div>
        <div class="prog-card"><span class="prog-card-num">Bloc C</span><h3>L'ADN du Leader — 6 modules</h3><p>Les 7 qualités de l'être d'exception. L'autorité naturelle. Décider — l'acte fondamental. La résilience et le leadership multiplicateur.</p></div>
        <div class="prog-card"><span class="prog-card-num">Bloc D</span><h3>Piloter sa Vie — 6 modules</h3><p>Mesurer pour progresser. Les 10 indicateurs de maîtrise. Construire son tableau de bord personnel. Les micro-corrections qui changent tout.</p></div>
        <div class="prog-card"><span class="prog-card-num">Bloc E</span><h3>Le Laboratoire du Soi — 12 modules</h3><p>Décoder le subconscient. La reprogrammation avancée. Maîtriser ses émotions en temps réel. La communication du maître.</p></div>
        <div class="prog-card"><span class="prog-card-num">Bloc F</span><h3>L'Intégration Totale — 7 modules</h3><p>Travailler les zones d'ombre. La liberté inconditionnelle. L'équanimité permanente. Le service comme voie. Construire son héritage.</p></div>
      </div>

      <div class="prog-panel" id="prog-3">
        <div class="prog-card"><span class="prog-card-num">3.01 — 3.15</span><h3>La Vérité sur la Maîtrise et l'Architecture Cognitive</h3><p>Les lois cachées qui gouvernent vos résultats. Libérer les blocages experts. Comment vous pensez vraiment. Les habitudes du sommet.</p></div>
        <div class="prog-card"><span class="prog-card-num">3.16 — 3.30</span><h3>Performance, Relations et Prospérité</h3><p>Le cercle des champions. Le corps du maître. L'alchimie du temps. L'influence éthique. Transformer la peur en carburant.</p></div>
        <div class="prog-card"><span class="prog-card-num">3.31 — 3.45</span><h3>La Mission de Vie et le Leadership Intérieur</h3><p>Trouver, nommer et vivre sa mission. Solder le passé. L'abondance totale. La résilience absolue. La méditation active avancée.</p></div>
        <div class="prog-card"><span class="prog-card-num">3.46 — 3.60</span><h3>L'Alignement Total et l'Héritage</h3><p>L'alignement total. L'engagement sans retour. La sagesse dans l'incertitude. L'amour comme fondation. L'intégration finale.</p></div>
      </div>
    </div>
  </div>
</section>

<!-- MÉTHODE -->
<section id="methode">
  <div class="section-inner">
    <div class="fade-in" style="max-width:640px;">
      <span class="section-label">Comment ça fonctionne</span>
      <h2 class="section-h2">Une méthode construite pour l'intégration réelle, pas pour la consommation.</h2>
      <div class="or-line"></div>
    </div>
    <div class="methode-steps">
      <div class="methode-step fade-in">
        <span class="step-num">01</span>
        <h3>Un concept par module</h3>
        <p>Chaque module traite un seul sujet, à fond. Pas de dilution. Pas de survol. Vous entrez dans un concept, vous en sortez avec une compréhension opérationnelle et un outil applicable dès le soir même.</p>
      </div>
      <div class="methode-step fade-in">
        <span class="step-num">02</span>
        <h3>Structure en 5 temps</h3>
        <p>Chaque module suit une séquence invariable : Ancrage — Contenu — Démonstration — Outil — Fermeture. Cette répétition de structure accélère l'apprentissage et grave l'information en profondeur.</p>
      </div>
      <div class="methode-step fade-in">
        <span class="step-num">03</span>
        <h3>Progression cohérente</h3>
        <p>Les 147 modules forment une architecture précise. Chaque leçon s'appuie sur la précédente. Vous ne sautez pas d'étape — vous construisez. Ce qui prend du temps est fait pour durer.</p>
      </div>
    </div>
    <div class="methode-encadre fade-in">
      <div class="methode-encadre-label">20 minutes.<br>Un outil.<br>Un changement.</div>
      <div class="methode-encadre-text">Chaque module dure 20 minutes maximum. C'est un choix délibéré. <strong>Ce n'est pas la durée qui transforme — c'est la profondeur.</strong> En 20 minutes de qualité réelle, vous pouvez recevoir quelque chose qui va travailler en vous pendant des jours. La pratique régulière prime sur l'accumulation.</div>
    </div>
  </div>
</section>

<!-- FORMATEUR -->
<section id="formateur">
  <div class="section-inner">
    <div class="formateur-grid">
      <div class="formateur-visual fade-in">
        <div class="formateur-avatar"><span class="formateur-avatar-letter">A</span></div>
        <div class="formateur-visual-name">Le Formateur</div>
        <div class="formateur-visual-title">Expert en transformation humaine</div>
        <div class="formateur-credentials">
          <div class="cred-item"><span>30 ans d'expérience terrain</span></div>
          <div class="cred-item"><span>Coach certifié RNCP</span></div>
          <div class="cred-item"><span>Formateur certifié</span></div>
          <div class="cred-item"><span>Expert en leadership & prise de parole</span></div>
          <div class="cred-item"><span>Entrepreneur — Immobilier & Formation</span></div>
        </div>
      </div>
      <div class="formateur-content fade-in">
        <span class="section-label">Votre guide</span>
        <h2 class="section-h2">Pas un théoricien. Un praticien qui a traversé ce qu'il enseigne.</h2>
        <div class="or-line"></div>
        <p>Il y a une différence fondamentale entre quelqu'un qui a étudié la transformation humaine et quelqu'un qui l'a vécue — dans le feu des affaires, sous pression, avec des enjeux réels. Le formateur de l'Académie de la Maîtrise est de la seconde catégorie.</p>
        <p>Trente ans d'entrepreneuriat. Des dizaines de milliers d'heures passées à étudier la psychologie humaine, les neurosciences appliquées, la mécanique du désir et les leviers de la transformation profonde. Et autant d'heures à enseigner, accompagner, confronter la théorie à la réalité du terrain.</p>
        <p>Ce qu'il transmet ici n'est pas un système importé. C'est une distillation de ce qui fonctionne vraiment — validé dans des contextes exigeants, épuré de tout ce qui ne résiste pas à l'épreuve du réel.</p>
        <div class="formateur-chiffres">
          <div class="form-chiffre"><span class="form-chiffre-num">30+</span><span class="form-chiffre-label">Années terrain</span></div>
          <div class="form-chiffre"><span class="form-chiffre-num">1000+</span><span class="form-chiffre-label">Personnes accompagnées</span></div>
          <div class="form-chiffre"><span class="form-chiffre-num">147</span><span class="form-chiffre-label">Modules créés</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TÉMOIGNAGES -->
<section id="temoignages">
  <div class="section-inner">
    <div class="fade-in" style="text-align:center;max-width:560px;margin:0 auto 56px;">
      <span class="section-label">Ils ont commencé</span>
      <h2 class="section-h2 light">Ce que disent ceux qui ont plongé.</h2>
      <div class="or-line center"></div>
    </div>
    <div class="temoignages-grid">
      <div class="temoignage fade-in">
        <div class="stars">★★★★★</div>
        <p class="temoignage-text">Je cherchais quelque chose de différent depuis des années. Pas du contenu de plus — une vraie profondeur. Les premiers modules du Programme 0 m'ont donné exactement ça. Je n'avais pas compris à quel point je m'auto-sabotais.</p>
        <div class="temoignage-author">
          <div class="temoignage-avatar">M</div>
          <div><div class="temoignage-name">Marc D.</div><div class="temoignage-role">Directeur commercial — Lyon</div></div>
        </div>
      </div>
      <div class="temoignage fade-in">
        <div class="stars">★★★★★</div>
        <p class="temoignage-text">En 20 minutes par module, j'ai compris des choses sur moi-même que 3 ans de coaching n'avaient pas réussi à faire émerger. La structure est brillante. Chaque outil est immédiatement applicable.</p>
        <div class="temoignage-author">
          <div class="temoignage-avatar">S</div>
          <div><div class="temoignage-name">Sophie L.</div><div class="temoignage-role">Entrepreneur — Genève</div></div>
        </div>
      </div>
      <div class="temoignage fade-in">
        <div class="stars">★★★★★</div>
        <p class="temoignage-text">Ce qui m'a frappé, c'est l'absence de promesses. Pas de "devenez riche en 30 jours". Juste du travail vrai, avec des résultats vrais. C'est exactement ce que j'attendais depuis longtemps.</p>
        <div class="temoignage-author">
          <div class="temoignage-avatar">K</div>
          <div><div class="temoignage-name">Karim B.</div><div class="temoignage-role">Dirigeant PME — Montréal</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TARIFS -->
<section id="tarifs">
  <div class="section-inner">
    <div class="fade-in" style="text-align:center;max-width:560px;margin:0 auto;">
      <span class="section-label">Accès à la plateforme</span>
      <h2 class="section-h2">Un investissement dans ce qui dure.</h2>
      <div class="or-line center"></div>
      <p style="font-size:0.88rem;color:var(--gris);margin-bottom:0;">Sans engagement. Sans frais cachés. Annulable à tout moment.</p>
    </div>
    <div class="tarifs-grid fade-in">
      <div class="tarif-card">
        <span class="tarif-name">Éveil</span>
        <div class="tarif-price"><sup>€</sup>0<sub>/mois</sub></div>
        <span class="tarif-period">Accès gratuit permanent</span>
        <ul class="tarif-features">
          <li>Programme 0 complet — 8 modules</li>
          <li>Accès immédiat sans CB</li>
          <li>PDF ressource de chaque module</li>
          <li>Mise à jour incluse</li>
        </ul>
        <a href="https://buy.stripe.com/fZu3cwc4ze5OgZN3kGbV600" target="_blank" class="tarif-btn" style="display:block;text-align:center;text-decoration:none;">Commencer gratuitement</a>
      </div>
      <div class="tarif-card featured">
        <span class="tarif-name">Fondations</span>
        <div class="tarif-price" style="color:var(--blanc);"><sup>€</sup>29<sub>/mois</sub></div>
        <span class="tarif-period" style="color:var(--gris);">Programmes 0 + 1 complets</span>
        <ul class="tarif-features">
          <li>Programme 0 — 8 modules</li>
          <li>Programme 1 — 32 modules</li>
          <li>40 modules au total</li>
          <li>PDF ressources inclus</li>
          <li>Accès aux mises à jour</li>
        </ul>
        <a href="https://buy.stripe.com/fZu3cwc4ze5OgZN3kGbV600" target="_blank" class="tarif-btn" style="display:block;text-align:center;text-decoration:none;">S'abonner — 29€/mois</a>
      </div>
      <div class="tarif-card">
        <span class="tarif-name">Maîtrise Totale</span>
        <div class="tarif-price"><sup>€</sup>59<sub>/mois</sub></div>
        <span class="tarif-period">Accès intégral aux 4 programmes</span>
        <ul class="tarif-features">
          <li>Les 147 modules — accès illimité</li>
          <li>Programmes 0, 1, 2 et 3</li>
          <li>Tous les PDF ressources</li>
          <li>Accès prioritaire aux nouveaux contenus</li>
          <li>Tarif de lancement bloqué à vie</li>
        </ul>
        <a href="https://buy.stripe.com/4gMdRaecHbXG24Tg7sbV601" target="_blank" class="tarif-btn" style="display:block;text-align:center;text-decoration:none;">S'abonner — 59€/mois</a>
      </div>
    </div>
    <p class="tarifs-note">Tarifs de lancement — réservés aux premiers inscrits sur la liste d'attente. Ces prix seront augmentés à l'ouverture officielle.</p>
  </div>
</section>

<!-- FAQ -->
<section id="faq">
  <div class="section-inner">
    <div class="faq-inner">
      <div class="fade-in" style="text-align:center;margin-bottom:0;">
        <span class="section-label">Questions fréquentes</span>
        <h2 class="section-h2">Ce que vous voulez savoir avant de vous engager.</h2>
        <div class="or-line center"></div>
      </div>
      <div class="faq-list">
        <div class="faq-item">
          <button class="faq-question" onclick="toggleFaq(this)">
            <span>À qui s'adresse vraiment l'Académie de la Maîtrise ?</span>
            <span class="faq-icon">+</span>
          </button>
          <div class="faq-answer">À des adultes francophones de 30 à 55 ans — ambitieux, actifs, déjà sensibilisés au développement personnel — qui cherchent de la profondeur et de l'applicabilité immédiate. Pas des débutants en quête de motivation. Des personnes prêtes à travailler vraiment, sur elles-mêmes, avec sérieux.</div>
        </div>
        <div class="faq-item">
          <button class="faq-question" onclick="toggleFaq(this)">
            <span>Combien de temps dois-je consacrer par semaine ?</span>
            <span class="faq-icon">+</span>
          </button>
          <div class="faq-answer">Un module dure 20 minutes. À raison d'un module par jour, vous parcourez l'ensemble du catalogue en 5 mois. Mais l'Académie n'est pas conçue pour être consommée rapidement — elle est conçue pour être intégrée. Prenez le temps qu'il faut entre chaque module. La répétition et la réflexion comptent autant que le visionnage.</div>
        </div>
        <div class="faq-item">
          <button class="faq-question" onclick="toggleFaq(this)">
            <span>Est-ce que je dois suivre les programmes dans l'ordre ?</span>
            <span class="faq-icon">+</span>
          </button>
          <div class="faq-answer">Le Programme 0 est conçu comme une porte d'entrée — nous recommandons de commencer par là. Ensuite, la progression naturelle est 0 → 1 → 2 → 3. Chaque programme s'appuie sur le précédent. Vous pouvez entrer par un bloc spécifique du Programme 2 si votre besoin est ciblé, mais la progression linéaire donne les meilleurs résultats.</div>
        </div>
        <div class="faq-item">
          <button class="faq-question" onclick="toggleFaq(this)">
            <span>Quelles sont les garanties ?</span>
            <span class="faq-icon">+</span>
          </button>
          <div class="faq-answer">L'Académie ne promet pas de résultats garantis. Ce serait malhonnête — les résultats dépendent de votre engagement et de votre travail. Ce que nous garantissons : la qualité du contenu, l'applicabilité de chaque outil, et la possibilité d'annuler votre abonnement à tout moment, sans justification ni frais.</div>
        </div>
        <div class="faq-item">
          <button class="faq-question" onclick="toggleFaq(this)">
            <span>Comment fonctionne l'accès à la plateforme ?</span>
            <span class="faq-icon">+</span>
          </button>
          <div class="faq-answer">La plateforme est en cours de finalisation. En rejoignant la liste d'attente aujourd'hui, vous bénéficiez d'un accès prioritaire dès l'ouverture, d'un tarif de lancement bloqué, et d'un accès immédiat au Programme 0 dès l'ouverture de votre compte. Aucun paiement n'est requis pour s'inscrire sur la liste.</div>
        </div>
        <div class="faq-item">
          <button class="faq-question" onclick="toggleFaq(this)">
            <span>La plateforme est-elle accessible depuis n'importe où dans le monde ?</span>
            <span class="faq-icon">+</span>
          </button>
          <div class="faq-answer">Oui. L'Académie de la Maîtrise est conçue pour toute la francophonie — France, Belgique, Suisse, Canada, Québec, Afrique francophone. Le contenu est en français standard, accessible et compréhensible partout. Tout ce dont vous avez besoin : une connexion internet et un écran.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA FINAL -->
<section id="inscription" style="background:var(--noir);text-align:center;">
  <div class="section-inner">
    <div style="max-width:640px;margin:0 auto;">
      <span class="section-label">Commencez maintenant</span>
      <h2 class="section-h2 light" style="margin-bottom:16px;">Prêt à aller vraiment loin ?</h2>
      <div class="or-line center"></div>
      <p style="font-size:0.95rem;color:rgba(255,255,255,0.5);margin-bottom:48px;line-height:1.9;">Choisissez votre programme. Accès immédiat. Sans engagement.<br>Annulable à tout moment.</p>
      <div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;">
        <a href="https://buy.stripe.com/fZu3cwc4ze5OgZN3kGbV600" target="_blank" class="btn-primary">Fondations — 29€/mois</a>
        <a href="https://buy.stripe.com/4gMdRaecHbXG24Tg7sbV601" target="_blank" class="btn-ghost">Maîtrise Totale — 59€/mois</a>
      </div>
      <p style="font-size:0.72rem;color:rgba(255,255,255,0.2);margin-top:28px;">Paiement sécurisé par Stripe · CB, Apple Pay, Google Pay acceptés</p>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-top">
      <div>
        <div class="footer-brand-name">L'Académie de la Maîtrise</div>
        <p class="footer-brand-desc">La plateforme de transformation en profondeur pour les adultes francophones qui veulent aller vraiment loin — pas plus vite, mais plus profond.</p>
      </div>
      <div class="footer-col">
        <h4>Programmes</h4>
        <ul>
          <li><a href="#programmes" onclick="switchProg(0)">L'Éveil — Programme 0</a></li>
          <li><a href="#programmes" onclick="switchProg(1)">Le Code du Désir — P1</a></li>
          <li><a href="#programmes" onclick="switchProg(2)">L'Ascension — P2</a></li>
          <li><a href="#programmes" onclick="switchProg(3)">La Haute École — P3</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Plateforme</h4>
        <ul>
          <li><a href="#methode">La méthode</a></li>
          <li><a href="#formateur">Le formateur</a></li>
          <li><a href="#tarifs">Tarifs</a></li>
          <li><a href="#faq">FAQ</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Légal</h4>
        <ul>
          <li><a href="#">Mentions légales</a></li>
          <li><a href="#">Politique de confidentialité</a></li>
          <li><a href="#">CGU</a></li>
          <li><a href="#inscription">Contact</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span class="footer-copy">© 2026 L'Académie de la Maîtrise — Tous droits réservés</span>
      <span class="footer-tagline">La transformation en profondeur. Pour ceux qui sont prêts.</span>
    </div>
  </div>
</footer>

<script>
// Formulaire
function submitForm() {
  var prenom = document.getElementById('f-prenom').value.trim();
  var email = document.getElementById('f-email').value.trim();
  var pays = document.getElementById('f-pays').value;
  var profil = document.getElementById('f-profil').value;
  var msg = document.getElementById('form-msg');
  var btn = document.getElementById('btn-submit');
  if (!prenom || !email) {
    msg.style.color = '#C9A84C';
    msg.textContent = 'Merci de renseigner votre prénom et votre email.';
    return;
  }
  btn.disabled = true;
  btn.textContent = 'Envoi en cours…';
  fetch('https://script.google.com/macros/s/AKfycbzfaipVP9mDq-BVHnSM6UbBeVNGGZTaoDhfV_cumyRDKNs4xVbUzGH-9G7Qfw1rjkc/exec', {
    method: 'POST',
    body: JSON.stringify({prenom: prenom, email: email, pays: pays, profil: profil})
  })
  .then(function(r){ return r.json(); })
  .then(function(data){
    if (data.status === 'ok') {
      btn.textContent = '✓ Inscription confirmée';
      btn.style.background = '#2a6e2a';
      msg.style.color = '#8892a4';
      msg.textContent = 'Vous serez parmi les premiers informés du lancement.';
      document.getElementById('f-prenom').value = '';
      document.getElementById('f-email').value = '';
    } else {
      btn.disabled = false; btn.textContent = 'Réserver ma place →';
      msg.style.color = '#c87070';
      msg.textContent = 'Une erreur est survenue. Réessayez.';
    }
  })
  .catch(function(){
    btn.disabled = false; btn.textContent = 'Réserver ma place →';
    msg.style.color = '#c87070';
    msg.textContent = 'Une erreur est survenue. Réessayez.';
  });
}

// Programmes tabs
function switchProg(idx) {
  document.querySelectorAll('.prog-panel').forEach(function(p,i){ p.classList.toggle('active', i===idx); });
  document.querySelectorAll('.prog-ov-item').forEach(function(p,i){ p.classList.toggle('active', i===idx); });
}

// FAQ
function toggleFaq(btn) {
  var item = btn.closest('.faq-item');
  var isOpen = item.classList.contains('open');
  document.querySelectorAll('.faq-item').forEach(function(i){ i.classList.remove('open'); });
  if (!isOpen) item.classList.add('open');
}

// Animations
var observer = new IntersectionObserver(function(entries){
  entries.forEach(function(e){ if(e.isIntersecting){ e.target.classList.add('visible'); } });
}, { threshold: 0.1 });
document.querySelectorAll('.fade-in').forEach(function(el){ observer.observe(el); });

// Menu mobile
function toggleMenu() {
  var links = document.querySelector('.nav-links');
  var cta = document.querySelector('nav .nav-cta');
  if (!document.getElementById('mobile-menu')) {
    var menu = document.createElement('div');
    menu.id = 'mobile-menu';
    menu.style.cssText = 'position:fixed;top:68px;left:0;right:0;background:rgba(15,15,26,0.98);padding:24px 32px;z-index:99;border-bottom:1px solid rgba(201,168,76,0.15);';
    menu.innerHTML = '<a href="#manifeste" style="display:block;padding:12px 0;color:rgba(255,255,255,0.7);text-decoration:none;font-size:0.85rem;letter-spacing:0.1em;text-transform:uppercase;" onclick="document.getElementById(\'mobile-menu\').remove()">La vision</a><a href="#programmes" style="display:block;padding:12px 0;color:rgba(255,255,255,0.7);text-decoration:none;font-size:0.85rem;letter-spacing:0.1em;text-transform:uppercase;" onclick="document.getElementById(\'mobile-menu\').remove()">Programmes</a><a href="#methode" style="display:block;padding:12px 0;color:rgba(255,255,255,0.7);text-decoration:none;font-size:0.85rem;letter-spacing:0.1em;text-transform:uppercase;" onclick="document.getElementById(\'mobile-menu\').remove()">Méthode</a><a href="#formateur" style="display:block;padding:12px 0;color:rgba(255,255,255,0.7);text-decoration:none;font-size:0.85rem;letter-spacing:0.1em;text-transform:uppercase;" onclick="document.getElementById(\'mobile-menu\').remove()">Formateur</a><a href="#tarifs" style="display:block;padding:12px 0;color:rgba(255,255,255,0.7);text-decoration:none;font-size:0.85rem;letter-spacing:0.1em;text-transform:uppercase;" onclick="document.getElementById(\'mobile-menu\').remove()">Tarifs</a><a href="#inscription" style="display:block;margin-top:12px;padding:12px 24px;background:#C9A84C;color:#0f0f1a;text-decoration:none;font-size:0.75rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;text-align:center;" onclick="document.getElementById(\'mobile-menu\').remove()">Rejoindre</a>';
    document.body.appendChild(menu);
  } else {
    document.getElementById('mobile-menu').remove();
  }
}
</script>
</body>
</html>
