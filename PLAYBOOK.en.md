# Build from scratch · Which time is correct?

A fictional workshop has three announcements. Can you figure out what changes when the times are given in different time zones?

```text
Make a prediction → kit/index.html → See the result in the kit → Check the limit
```

## Build

Create an empty folder. Save the entire block below as index.html in that folder. Open the file in your browser. If you want to rebuild the page instead of copying it, give your agent the prompt below and the code block as a reference. The page data is already embedded in the code.

1. Create kit/index.html in an empty folder. Record the three announcements from the prompt below on separate rows, with their time, time zone, and path. Add three hours to the Brasília times to convert them to Coordinated Universal Time (UTC). Check that 13:00 becomes 16:00 and 12:00 becomes 15:00.
2. Compare each announcement's normalized time and path with the official listing. Create a checkbox for each field in the two announcements. When checking the answer, compare all four checkbox states with the calculated result. Test first with all four boxes checked, then with only the two reminder fields checked.

## 1 · 🧠 Open the example in your browser

Copy the example below to build the page. For the ready-to-use version, go to the repository. Run it locally from the project root. Open the address below.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-produtividade.git
cd astra63-produtividade
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Build

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. The official invitation confirms 1 p.m. Brasília time and the path /oficina. Compare every notice against it. The reminder moves the workshop an hour earlier and points to /turma-antiga. Fixing only the time still leaves the participant with the wrong link.
- [guia/en/index.html](guia/en/index.html) · Step by step
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Prompt for the agent

> Compare these announcements for the same Saturday. Official listing at 1 p.m. Brasília time (UTC−3), /oficina. Invitation at 16:00 UTC, /oficina. Reminder at noon Brasília time, /turma-antiga. List the time and address discrepancies and their corrections. Preserve valid equivalences. Do not send any messages.

## 4 · ⚙️ Acceptance test

Check the fields that look wrong. Check your result before reading the explanation.

| Scenario | Result | Interpretation |
|---|---|---|
| Invitation|16:00 UTC|Same moment |
| Reminder|Noon Brasília time|One hour earlier |

Select only the reminder fields to verify the fix. Leave the international invitation unchanged.

## 5 · 🧠 Limits

Normalize the time zones and preserve the date. Ask the agent to quote the two conflicting passages before suggesting a change.
<!-- local-kit -->
## Full code

> Build a standalone HTML page with the data and interactions shown in the reference. Use only local HTML, CSS, and JavaScript. Before you finish, run the acceptance test below on both small and large screens.

Files to download · [index.html](kit/index.html) · [oficina.txt](kit/oficina.txt)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Qual horário vale?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>01 — 04</span></header><h1>Qual horário vale?</h1><p>Marque cada informação que precisa mudar nos avisos da oficina fictícia. UTC é o horário universal. Brasília fica três horas atrás.</p><section><article><b>01 / Página oficial</b><br>Oficina de sábado · 13h Brasília (UTC−3) · /oficina</article><article><b>02 / Convite internacional</b><br>Mesmo sábado · 16h UTC · /oficina</article><article><b>03 / Lembrete</b><br>Mesmo sábado · 12h Brasília · /turma-antiga</article></section>
<fieldset><legend>O que corrigir?</legend><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c0">Horário do convite</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c1">Link do convite</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c2">Horário do lembrete</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c3">Link do lembrete</label></fieldset><br><button id="go">Conferir auditoria</button><output id="out" aria-live="polite"></output><p id="why"></p>
<details><summary>Pedido para testar outro modelo</summary><p>Compare estes avisos do mesmo sábado. Referência oficial às 13h de Brasília (UTC−3), /oficina. Convite às 16h UTC, /oficina. Lembrete às 12h de Brasília, /turma-antiga. Liste os conflitos de horário e endereço, com as correções. Preserve equivalências legítimas. Não envie mensagens. Use a página oficial como referência. Converta os fusos. Aponte cada divergência com documento, trecho e menor correção. Separe equivalências legítimas e não envie mensagens.</p></details>
<script>go.onclick=()=>{out.textContent=([c0,c1,c2,c3].every((el,j)=>el.checked===[16!==13+3,'/oficina'!=='/oficina',12+3!==13+3,'/turma-antiga'!=='/oficina'][j])?'Acertou. ':'Revise o lembrete. ')+'Dois conflitos no documento 03.';why.textContent='16h UTC equivalem a 13h em Brasília. O convite está correto. No lembrete, substitua 12h por 13h e /turma-antiga por /oficina.'}</script><details><summary>Conferir a resposta real do Astra</summary><p>O convite internacional está correto: 16h UTC equivale a 13h em Brasília, e o caminho /oficina coincide com o oficial.<br><br>O lembrete tem duas divergências:<br>- Horário: corrigir 12h para 13h (Brasília).<br>- Caminho: substituir /turma-antiga por /oficina.</p><a href="oficina.txt">oficina.txt</a></details><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
