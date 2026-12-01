<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 460" width="920" height="460">
  <defs>
    
    <pattern id="bgGrid" width="24" height="24" patternUnits="userSpaceOnUse">
      <path d="M 24 0 L 0 0 0 24" fill="none" stroke="#151922" stroke-width="0.8" />
    </pattern>

    
    <pattern id="dotMatrix" width="5" height="5" patternUnits="userSpaceOnUse">
      <circle cx="2.2" cy="2.2" r="1.45" fill="#E2E8F0" />
      <circle cx="4.5" cy="4.5" r="0.6" fill="#475569" />
    </pattern>

    
    <pattern id="scanlines" width="4" height="4" patternUnits="userSpaceOnUse">
      <line x1="0" y1="0" x2="4" y2="0" stroke="#000000" stroke-width="1.3" stroke-opacity="0.38" />
    </pattern>

    
    <linearGradient id="frameBorder" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#94A3B8" stop-opacity="0.85" />
      <stop offset="50%" stop-color="#1E293B" stop-opacity="0.45" />
      <stop offset="100%" stop-color="#7DD3FC" stop-opacity="0.85" />
    </linearGradient>

    
    <radialGradient id="noirGlow" cx="50%" cy="48%" r="55%">
      <stop offset="0%" stop-color="#334155" stop-opacity="0.45" />
      <stop offset="100%" stop-color="#090A0F" stop-opacity="0" />
    </radialGradient>

    
    <linearGradient id="laserTrail" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" stop-color="#7DD3FC" stop-opacity="0" />
      <stop offset="50%" stop-color="#7DD3FC" stop-opacity="0.22" />
      <stop offset="100%" stop-color="#7DD3FC" stop-opacity="0" />
    </linearGradient>
  </defs>

  
  <rect width="920" height="460" rx="14" fill="#090A0F" />
  <rect width="920" height="460" rx="14" fill="url(#bgGrid)" />
  <rect x="1" y="1" width="918" height="458" rx="13" fill="none" stroke="url(#frameBorder)" stroke-width="1.3" />

  
  <rect x="20" y="20" width="268" height="420" rx="10" fill="#0C0E15" stroke="#1E2433" stroke-width="1" />
  <ellipse cx="154" cy="222" rx="115" ry="155" fill="url(#noirGlow)" />

  
  <path d="M 30 40 L 30 30 L 40 30" fill="none" stroke="#E2E8F0" stroke-width="1.6" />
  <path d="M 268 30 L 278 30 L 278 40" fill="none" stroke="#E2E8F0" stroke-width="1.6" />
  <path d="M 30 420 L 30 430 L 40 430" fill="none" stroke="#E2E8F0" stroke-width="1.6" />
  <path d="M 268 430 L 278 430 L 278 420" fill="none" stroke="#E2E8F0" stroke-width="1.6" />

  
  <text x="46" y="45" font-family="monospace" font-size="10" letter-spacing="1.5" fill="#94A3B8">NODE.01 // ELRYBI-SYS</text>
  <rect x="234" y="36" width="3" height="10" fill="#7DD3FC">
    <animate attributeName="height" values="4;11;5;10;4" dur="1.1s" repeatCount="indefinite" />
  </rect>
  <rect x="240" y="36" width="3" height="10" fill="#E2E8F0">
    <animate attributeName="height" values="10;4;11;6;10" dur="0.9s" repeatCount="indefinite" />
  </rect>
  <rect x="246" y="36" width="3" height="10" fill="#7DD3FC">
    <animate attributeName="height" values="6;11;4;9;6" dur="1.3s" repeatCount="indefinite" />
  </rect>
  <rect x="252" y="36" width="3" height="10" fill="#94A3B8">
    <animate attributeName="height" values="11;5;9;4;11" dur="0.8s" repeatCount="indefinite" />
  </rect>
  <line x1="34" y1="56" x2="274" y2="56" stroke="#1E2433" stroke-width="1" />

  
  <circle cx="154" cy="220" r="102" fill="none" stroke="#334155" stroke-width="1" stroke-dasharray="14 6 3 6">
    <animateTransform attributeName="transform" type="rotate" from="0 154 220" to="360 154 220" dur="28s" repeatCount="indefinite" />
  </circle>
  <circle cx="154" cy="220" r="82" fill="none" stroke="#7DD3FC" stroke-width="0.8" stroke-opacity="0.4" stroke-dasharray="4 8">
    <animateTransform attributeName="transform" type="rotate" from="360 154 220" to="0 154 220" dur="18s" repeatCount="indefinite" />
  </circle>

  
  <g transform="translate(4, 14)">
    <path d="M 116 112 C 118 82, 182 82, 184 112 Z" fill="url(#dotMatrix)" stroke="#CBD5E1" stroke-width="0.6" stroke-opacity="0.45" />
    <ellipse cx="150" cy="115" rx="60" ry="10" fill="url(#dotMatrix)" stroke="#E2E8F0" stroke-width="0.7" stroke-opacity="0.55" />
    <path d="M 124 122 C 122 152, 132 174, 150 176 C 168 174, 178 152, 176 122 Z" fill="url(#dotMatrix)" stroke="#CBD5E1" stroke-width="0.6" stroke-opacity="0.45" />
    <path d="M 134 174 L 166 174 L 172 198 L 128 198 Z" fill="url(#dotMatrix)" />
    <path d="M 62 348 L 75 232 C 79 208, 104 196, 128 194 L 150 226 L 172 194 C 196 196, 221 208, 225 232 L 238 348 Z" fill="url(#dotMatrix)" stroke="#E2E8F0" stroke-width="0.7" stroke-opacity="0.5" />
    <path d="M 128 194 L 150 258 L 172 194" fill="none" stroke="#090A0F" stroke-width="3" />
    <path d="M 128 194 L 150 258 L 172 194" fill="none" stroke="#F8FAFC" stroke-width="0.9" stroke-opacity="0.7" />
  </g>

  
  <rect x="21" y="57" width="266" height="338" fill="url(#scanlines)" />

  
  <rect x="24" y="64" width="260" height="18" fill="url(#laserTrail)">
    <animate attributeName="y" values="64;368;64" dur="4.2s" repeatCount="indefinite" />
  </rect>
  <rect x="24" y="72" width="260" height="1.8" fill="#7DD3FC">
    <animate attributeName="y" values="72;376;72" dur="4.2s" repeatCount="indefinite" />
    <animate attributeName="opacity" values="0.3;1;0.3" dur="4.2s" repeatCount="indefinite" />
  </rect>

  
  <line x1="34" y1="396" x2="274" y2="396" stroke="#1E2433" stroke-width="1" />
  <circle cx="46" cy="415" r="4" fill="#7DD3FC">
    <animate attributeName="opacity" values="1;0.2;1" dur="1.8s" repeatCount="indefinite" />
  </circle>
  <text x="58" y="419" font-family="monospace" font-size="10" letter-spacing="1.2" fill="#E2E8F0">ONLINE // BEKASI, ID</text>

  
  <rect x="304" y="20" width="596" height="420" rx="10" fill="#0C0E15" stroke="#1E2433" stroke-width="1" />

  
  <circle cx="326" cy="40" r="4.5" fill="#475569" />
  <circle cx="342" cy="40" r="4.5" fill="#64748B" />
  <circle cx="358" cy="40" r="4.5" fill="#E2E8F0" />
  <text x="380" y="44" font-family="monospace" font-size="10.5" letter-spacing="1" fill="#94A3B8">root@elrybi-sys: ~/architecture/full-spectrum.sh</text>
  <text x="822" y="44" font-family="monospace" font-size="9.5" fill="#7DD3FC">[VERIFIED]</text>
  <line x1="304" y1="56" x2="900" y2="56" stroke="#1E2433" stroke-width="1" />

  
  <text x="326" y="80" font-family="monospace" font-size="10.5" font-weight="bold" letter-spacing="2" fill="#7DD3FC">01 // SYSTEM_IDENTITY</text>

  <text x="326" y="102" font-family="monospace" font-size="12" fill="#94A3B8">Subject     :</text>
  <text x="438" y="102" font-family="monospace" font-size="12" font-weight="bold" fill="#F8FAFC">Alfian Afandi [Elrybi]</text>

  <text x="326" y="122" font-family="monospace" font-size="12" fill="#94A3B8">Designation :</text>
  <text x="438" y="122" font-family="monospace" font-size="12" fill="#E2E8F0">Full-Spectrum Dev • SysAdmin • NetSec</text>

  <text x="326" y="142" font-family="monospace" font-size="12" fill="#94A3B8">Workstation :</text>
  <text x="438" y="142" font-family="monospace" font-size="12" fill="#CBD5E1">Arch Linux (Hyprland) / Ubuntu Server LTS</text>

  <text x="326" y="162" font-family="monospace" font-size="12" fill="#94A3B8">Endpoint    :</text>
  <text x="438" y="162" font-family="monospace" font-size="12" font-weight="bold" fill="#7DD3FC">https://alfian.tjuatja.web.id</text>

  
  <line x1="326" y1="180" x2="878" y2="180" stroke="#1E2433" stroke-width="1" />
  <circle cx="326" cy="180" r="2.2" fill="#7DD3FC">
    <animate attributeName="cx" values="326;878" dur="3.4s" repeatCount="indefinite" />
    <animate attributeName="opacity" values="0;1;1;0" dur="3.4s" repeatCount="indefinite" />
  </circle>

  
  <text x="326" y="203" font-family="monospace" font-size="10.5" font-weight="bold" letter-spacing="2" fill="#7DD3FC">02 // FULL_STACK_ENGINEERING</text>

  <text x="326" y="225" font-family="monospace" font-size="12" fill="#94A3B8">Frontend    :</text>
  <text x="438" y="225" font-family="monospace" font-size="12" fill="#E2E8F0">React 19 • Next.js • TypeScript • Tailwind CSS</text>

  <text x="326" y="245" font-family="monospace" font-size="12" fill="#94A3B8">Backend     :</text>
  <text x="438" y="245" font-family="monospace" font-size="12" fill="#E2E8F0">Node.js • Hono • Python • C++ • Prisma • Drizzle</text>

  <text x="326" y="265" font-family="monospace" font-size="12" fill="#94A3B8">Databases   :</text>
  <text x="438" y="265" font-family="monospace" font-size="12" fill="#CBD5E1">PostgreSQL • MySQL • MariaDB • SQLite (WAL)</text>

  
  <line x1="326" y1="283" x2="878" y2="283" stroke="#1E2433" stroke-width="1" />
  <circle cx="878" cy="283" r="2.2" fill="#E2E8F0">
    <animate attributeName="cx" values="878;326" dur="4.1s" repeatCount="indefinite" />
    <animate attributeName="opacity" values="0;1;1;0" dur="4.1s" repeatCount="indefinite" />
  </circle>

  
  <text x="326" y="306" font-family="monospace" font-size="10.5" font-weight="bold" letter-spacing="2" fill="#7DD3FC">03 // INFRASTRUCTURE_AND_NETSEC</text>

  <text x="326" y="328" font-family="monospace" font-size="12" fill="#94A3B8">Routing     :</text>
  <text x="438" y="328" font-family="monospace" font-size="12" fill="#E2E8F0">MikroTik RouterOS (Dual-WAN PCC Failover)</text>

  <text x="326" y="348" font-family="monospace" font-size="12" fill="#94A3B8">Operations  :</text>
  <text x="438" y="348" font-family="monospace" font-size="12" fill="#E2E8F0">Docker • Nginx • Nextcloud • Windows Server AD</text>

  <text x="326" y="368" font-family="monospace" font-size="12" fill="#94A3B8">Hardening   :</text>
  <text x="438" y="368" font-family="monospace" font-size="12" fill="#CBD5E1">OWASP • AES-256-GCM • Ed25519 • Modbus TCP/IP</text>

  
  <line x1="304" y1="396" x2="900" y2="396" stroke="#1E2433" stroke-width="1" />
  <text x="326" y="419" font-family="monospace" font-size="11.5" fill="#94A3B8">[root@elrybi-sys]:~$ <tspan fill="#F8FAFC">systemctl status portfolio.service --active</tspan><tspan fill="#7DD3FC"> █<animate attributeName="opacity" values="1;0;1" dur="1.1s" repeatCount="indefinite" /></tspan></text>
</svg>
