# Cadência

**Ciclo e revisão para concursos.** Plataforma em Next.js + Tailwind CSS para concurseiros organizarem seus estudos em ciclo contínuo, automatizarem revisões espaçadas (24h, 7 e 30 dias) e acompanharem sua evolução no edital verticalizado.

## Funcionalidades

- **Hoje:** próximo bloco do ciclo com cronômetro integrado, revisões pendentes do dia, sequência de dias seguidos, indicadores semanais e lembretes.
- **Ciclo contínuo:** organização flexível por blocos e pesos — perder um dia não quebra o cronograma.
- **Revisões automáticas (24h, 7 e 30 dias):** criadas ao registrar cada sessão de estudo, com filas de *Atrasadas*, *Hoje*, *Próximas* e *Concluídas*.
- **Edital verticalizado:** acompanhamento por matéria/tópico, taxa de acerto em questões e **importação em lote** (colar vários tópicos de uma vez).
- **Evolução e metas:** gráfico semanal, metas ajustáveis, desempenho por matéria, alerta automático de ponto fraco, lembretes e histórico de sessões.
- **Plano & dados:** prévia *Gratuito vs. Pro*, backup/restauração em JSON e estrutura pronta para conectar ao **Supabase**.

## Como rodar localmente

```bash
npm install
npm run dev
```

Abra `http://localhost:3000` no navegador.

## Conectar ao Supabase (opcional)

Por padrão, os dados são salvos localmente no navegador (`localStorage`). Para ativar login e sincronização na nuvem:

1. Crie um projeto gratuito em [supabase.com](https://supabase.com).
2. Execute `src/lib/supabase/schema.sql` no SQL Editor (inclui tabelas e políticas de Row Level Security).
3. Copie `.env.example` para `.env.local` e preencha `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY`.

## Personalização rápida

O nome do produto, slogan, intervalos de revisão e paleta de cores das matérias ficam centralizados em `src/lib/config.ts`.
