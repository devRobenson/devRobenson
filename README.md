## // Lance : node generate.js  ->  crée animation.svg
const fs = require("fs");
const NOM = "HONDOUM ROBENSON";
const W = 900, H = 260;
const rand = (a, b) => a + Math.random() * (b - a);

const pluie = Array.from({ length: 45 }, (_, i) => {
  const code = Array.from({ length: 8 }, () => Math.round(Math.random()));
  const spans = code.map(c => `<tspan x="${i * 20 + 8}" dy="16">${c}</tspan>`).join("");
  return `<text class="p" style="animation-duration:${rand(3, 8).toFixed(1)}s;animation-delay:-${rand(0, 8).toFixed(1)}s">${spans}</text>`;
}).join("");

const lettres = [...NOM].map((l, i) =>
  `<tspan class="l" style="animation-delay:${(i * 0.12).toFixed(2)}s">${l === " " ? "&#160;" : l}</tspan>`
).join("");

const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="${W}" height="${H}" viewBox="0 0 ${W} ${H}">
<style>
text{font-family:Consolas,monospace}
.p{fill:#00ff9c;font-size:14px;opacity:.25;animation:tombe linear infinite}
.l{font-size:54px;font-weight:bold;animation:neon 3s ease-in-out infinite}
.s{fill:#fff;font-size:20px;animation:clignote 1.2s steps(2) infinite}
@keyframes tombe{from{transform:translateY(-150px)}to{transform:translateY(${H}px)}}
@keyframes neon{0%,100%{fill:#00e5ff}33%{fill:#ff2bd6}66%{fill:#ffe600}}
@keyframes clignote{50%{opacity:.3}}
</style>
<rect width="100%" height="100%" rx="16" fill="#0d1117"/>
${pluie}
<text x="${W / 2}" y="130" text-anchor="middle">${lettres}</text>
<text class="s" x="${W / 2}" y="180" text-anchor="middle">&gt; Étudiant développeur_</text>
</svg>`;

fs.writeFileSync("animation.svg", svg);Hi there 👋

Mon CV 📑 professionnel  ⏩⏩ (https://devrobenson.github.io/CV/)
