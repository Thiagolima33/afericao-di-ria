# Aferição Diária — Final (Vercel v2)
Pronto para subir no GitHub ou enviar direto ao Vercel.

## Deploy
1) Vercel → New Project → Import → Upload (ou via GitHub).
2) Framework: Other; Build/Output: em branco.
3) Settings → Environment Variables (Production/Preview):
   - DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, JWT_SECRET
4) Redeploy e abra a URL.
5) Teste login: thiago@mc-engenharia.com / 123456

## Debug rápido
- /api/ping → deve retornar { ok: true, ts: ... }
- /api/login (GET) → {"error":"Método inválido"}
Se login falhar, o index mostra o texto do erro que a API retornou.
