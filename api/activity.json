import { Redis } from '@upstash/redis';
const redis = Redis.fromEnv();

export default async function handler(req, res) {
  if (req.method !== 'POST') return res.status(405).json({ error: 'Metodo non consentito' });
  const b = req.body || {};
  const name = String(b.name || '').trim();
  if (name.length < 2 || name.length > 24 || !['visit', 'complete'].includes(b.type)) {
    return res.status(400).json({ error: 'Dati non validi' });
  }
  if (b.type === 'complete' && !/^202(6-12-(2[5-9]|3[01])|7-01-0[1-5])$/.test(b.day || '')) {
    return res.status(400).json({ error: 'Data non valida' });
  }
  try {
    const key = 'player:' + encodeURIComponent(name.toLowerCase());
    const p = (await redis.get(key)) || { name, completed: [] };
    p.name = name;
    p.lastSeen = new Date().toISOString();
    if (b.type === 'complete' && !p.completed.includes(b.day)) p.completed.push(b.day);
    await redis.set(key, p);
    return res.status(200).json({ ok: true });
  } catch (e) {
    console.error(e);
    return res.status(503).json({ error: 'Archivio non disponibile' });
  }
}
