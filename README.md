# Sistema 2027 — Evoluir de dentro pra fora

Site estático em um arquivo (`index.html`), sem bibliotecas, publicado pelo GitHub Pages a partir da `main`.

## Como usar
- Abas: Mapa, Hoje, Ano, Meses, Semana, Agenda-Calendário, Metas, EQI Capacitação, Revisão e Dados.
- Clique em uma área, meta ou item para ver o detalhe. Itens podem ser concluídos, reagendados ou descartados.
- Marque em **Hoje** as confirmações que já aconteceram para liberar metas que dependem delas.
- Calendário: 29/12/2026 a 31/12/2027. O ciclo começa em 11/01/2027.

## Dados e privacidade
- O repositório e o site são **públicos**. Nunca grave aqui dados pessoais, financeiros, de clientes ou segredos.
- O progresso fica no `localStorage` (chave `sistema2027:v3`). As chaves antigas são copiadas e nunca apagadas.
- **Exportar backup** gera um JSON sem criptografia. **Importar** mescla o arquivo: valores dele substituem os atuais e o que só existe no navegador é mantido.
- Um arquivo de perfil privado (`"_tipo": "perfil"`) pode ser importado. Ele fica só no navegador e nos seus backups; não faça commit dele.
- Não há login. Esconder conteúdo no front-end não protege nada.

## Arquitetura futura de login (não implementada)
Exige aprovação e configuração do dono, em um projeto Supabase novo, sem reutilizar tabelas de outros sites.

```sql
create table sistema2027_state (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null default '{}',
  updated_at timestamptz not null default now()
);
alter table sistema2027_state enable row level security;
create policy "somente o dono" on sistema2027_state for all to authenticated
  using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id);
```
No navegador só pode existir a chave pública (anon), nunca a `service_role`.

## Provisórios / aguardando confirmação
- Horário oficial, trajeto (estimativa de ~1h50 por trecho e 30 min de margem na ida) e horário de treino.
- Primeiro salário, aproveitamento por escrito e matrícula na faculdade (liberam ADM; o primeiro libera Inglês).
- Prazos da mini-reserva, da reserva e da moradia.
- Horários de blocos, metas mensais e prioridades são propostas ajustáveis.

## Fontes e princípios
- [Implementation Intentions (NCI)](https://cancercontrol.cancer.gov/brp/research/constructs/implementation-intentions)
- [Monitorar o progresso (APA)](https://www.apa.org/news/press/releases/2015/10/progress-goals)
- [ANBIMA — certificações de distribuição](https://www.anbima.com.br/pt_br/especial/novas-certificacoes-de-distribuicao.htm)
- [B3 Educação](https://www.b3.com.br/en/educacao) · [CVM](https://www.gov.br/cvm/pt-br) · [Finanças pessoais (gov.br)](https://www.gov.br/pt-br/servicos/aprender-a-administrar-suas-financas-pessoais)
- Três prioridades e revisão semanal são práticas adotadas, sem fonte citada.
