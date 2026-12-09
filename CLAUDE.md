# MoneyTracker: instruções para o Claude

App de finanças do Caio (dono do repositório), da irmã dele e de amigos. Tem uma parte compartilhada da **casa** e uma parte **pessoal**, privada de cada um. Interface toda em português do Brasil.

## Como o Caio quer que eu trabalhe
- **Antes de publicar qualquer mudança visual**, mandar prints da tela (Playwright em viewport de celular 390×844) e esperar ele aprovar. Só depois dar push.
- Ele usa pelo celular: respostas curtas, perguntas fáceis de responder.
- Economizar tokens: ir direto ao ponto.

## Stack e publicação
- Site estático, sem build: `index.html` (HTML, CSS e JS num arquivo só), `manifest.webmanifest`, `icon-*.png`.
- Supabase JS v2 via CDN (`@supabase/supabase-js@2.45.4`, UMD).
- **Netlify** publica sozinho a cada push na `main`. Link: https://moneytracker-caio.netlify.app
- Supabase: projeto **"Minhas Financas"**, id `bcrsezxkgczysnwqjfgl` (org do Caio, plano grátis). A URL e a chave anon estão no topo do `<script>` em `index.html`.
- A confirmação de e-mail no Supabase precisa ficar **desligada**: o e-mail padrão só entrega pra membros da org.

## Banco (schema `public`, todas as tabelas com RLS)
- `households` (id, name, invite_code de 6 caracteres) e `profiles` (id = auth.users.id, name, household_id). Cada conta participa de **uma casa só**.
- `transactions`:
  - `scope`: `'casa'` ou `'pessoal'`. Lançamento da casa é sempre `type='out'` (a casa não tem entradas).
  - `amount`, `descr`, `cat` (a key da categoria), `date`, `paid`
  - `paid_by`: quem pagou sozinho
  - `split` (jsonb): `[{user_id, amount}]` quando o pagamento é dividido. Nesse caso `paid=true` e `paid_by=null`. O trigger `check_split` valida que as partes somam o total e que todos são da casa.
  - `recurring_id`: a conta fixa que gerou o lançamento
- `categories`: as da casa têm `household_id` (só `kind='out'`), as pessoais têm `user_id` (`kind` `in`/`out`). As keys `outros-s` e `outros-e` não podem ser apagadas. Ao apagar uma categoria, um trigger move os lançamentos dela pra "Outros". Categorias padrão são criadas por trigger quando nasce uma casa ou um perfil.
- `recurring_bills`: contas fixas da casa (name, cat, amount, due_day). No app aparecem como "pra lançar" em todo mês que ainda não tem um lançamento com aquele `recurring_id`.
- `shopping_items`: lista de compras com `household_id` (da casa) **ou** `user_id` (pessoal), mais `link` (http/https) e `planned_date`.
- `debts` (dívidas pessoais: parc, n, paid) e `savings_moves` (poupança: amount positivo guarda, negativo tira).
- RPCs: `create_household(p_name)`, `join_household(p_code)`, `my_household()`.

**Regra de privacidade:** o que é da casa, os membros veem. O que é pessoal, só o dono vê. Depois de mexer em RLS, testar com SQL simulando dois usuários (`set local role authenticated` + `request.jwt.claims`) dentro de `begin … rollback`.

## Regras de cálculo
- O % de cada pessoa na casa usa a parte paga (`shareOf`) e `fairPcts`, que garante soma de 100%.
- "Saídas" e gráficos do pessoal = gastos pessoais + a parte da pessoa nas contas da casa.
- Meta da aba Eu: gastos até 70% da renda e poupança de 20%.

## Testar sem o banco real
Interceptar o CDN do supabase-js com um mock em memória e rodar o Playwright no `index.html` local (Chrome em `/usr/bin/google-chrome`). Gerar prints claro e escuro quando mexer em cores.
