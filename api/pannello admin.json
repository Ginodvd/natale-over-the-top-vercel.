import { Redis } from '@upstash/redis';
const redis = Redis.fromEnv();

export default async function handler(req, res) {
  if (req.method !== 'GET') return res.status(405).json({ error: 'Metodo non consentito' });
  const pass = process.env.NATALE_ADMIN_PASSWORD;
  if (!pass || pass.length < 12) {
    return res.status(503).json({ error: 'Imposta NATALE_ADMIN_PASSWORD in Vercel (12 caratteri minimo)' });
  }
  if (req.headers.authorization !== 'Bearer ' + pass) {
    return res.status(401).json({ error: 'Password errata' });
  }
  try {
    const keys = await redis.keys('player:*');
    const players = [];
    for (const k of keys) {
      const p = await redis.get(k);
      if (p?.name) players.push(p);
    }
    players.sort((a, b) => a.name.localeCompare(b.name, 'it'));
    return res.status(200).json({ players });
  } catch (e) {
    console.error(e);
    return res.status(503).json({ error: 'Archivio non disponibile' });
  }
}
