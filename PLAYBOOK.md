# Construir do zero · Qual horário vale?

Uma oficina fictícia tem três avisos. Você consegue descobrir o que muda quando os horários usam fusos diferentes?

```text
Faça uma previsão → kit/index.html → Veja o resultado no kit → Confira o limite
```

## Construção

Crie uma pasta vazia. Dentro dela, salve o bloco completo abaixo como index.html. Abra esse arquivo no navegador. Se quiser reconstruir em vez de copiar, entregue o pedido abaixo e o bloco como referência ao seu agente. Os dados usados pela página já estão dentro do código.

1. Crie kit/index.html em uma pasta vazia. Registre em linhas distintas os três avisos do pedido abaixo, com hora, fuso e caminho. Some três horas aos horários de Brasília para obter o tempo universal (UTC). Confira se 13 vira 16 e 12 vira 15.
2. Compare hora normalizada e caminho de cada aviso com a referência. Crie uma caixa de seleção para cada campo dos dois avisos. Ao conferir, compare as quatro marcações com o resultado calculado. Teste primeiro com todas marcadas e depois só com os dois campos do lembrete.

## 1 · 🧠 Abra o exemplo no navegador

Copie o exemplo abaixo para construir a página. Para obter a versão pronta, use o repositório. Execute localmente a partir da raiz do projeto. Abra o endereço abaixo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-produtividade.git
cd astra63-produtividade
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construção

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. A página oficial confirma 13h em Brasília e o caminho /oficina. Compare todos os avisos com ele. O lembrete adianta a oficina em uma hora e aponta para /turma-antiga. Corrigir só o relógio ainda deixa o aluno perdido.
- [guia/index.html](guia/index.html) · Passo a passo
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Pedido para o agente

> Compare estes avisos do mesmo sábado. Referência oficial às 13h de Brasília (UTC−3), /oficina. Convite às 16h UTC, /oficina. Lembrete às 12h de Brasília, /turma-antiga. Liste os conflitos de horário e endereço, com as correções. Preserve equivalências legítimas. Não envie mensagens.

## 4 · ⚙️ Teste de aceitação

Marque os campos que parecem errados. Confira o resultado antes de ler a explicação.

| Cenário | Resultado | Leitura |
|---|---|---|
| Convite|16h UTC|Mesmo instante |
| Lembrete|12h de Brasília|Uma hora antes |

Marque só os campos do lembrete para verificar a correção. O convite internacional deve permanecer intacto.

## 5 · 🧠 Limites

Normalize os fusos e preserve o dia. Peça ao agente para citar os dois trechos divergentes antes de sugerir a mudança.
<!-- local-kit -->
## Código completo

> Construa uma página HTML independente com os dados e a interação da referência. Use apenas HTML, CSS e JavaScript local. Antes de concluir, reproduza o teste de aceitação abaixo em tela pequena e grande.

Arquivos para baixar · [index.html](kit/index.html) · [oficina.txt](kit/oficina.txt)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Qual horário vale?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>01 — 04</span></header><h1>Qual horário vale?</h1><p>Marque cada informação que precisa mudar nos avisos da oficina fictícia. UTC é o horário universal. Brasília fica três horas atrás.</p><section><article><b>01 / Página oficial</b><br>Oficina de sábado · 13h Brasília (UTC−3) · /oficina</article><article><b>02 / Convite internacional</b><br>Mesmo sábado · 16h UTC · /oficina</article><article><b>03 / Lembrete</b><br>Mesmo sábado · 12h Brasília · /turma-antiga</article></section>
<fieldset><legend>O que corrigir?</legend><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c0">Horário do convite</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c1">Link do convite</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c2">Horário do lembrete</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c3">Link do lembrete</label></fieldset><br><button id="go">Conferir auditoria</button><output id="out" aria-live="polite"></output><p id="why"></p>
<details><summary>Pedido para testar outro modelo</summary><p>Compare estes avisos do mesmo sábado. Referência oficial às 13h de Brasília (UTC−3), /oficina. Convite às 16h UTC, /oficina. Lembrete às 12h de Brasília, /turma-antiga. Liste os conflitos de horário e endereço, com as correções. Preserve equivalências legítimas. Não envie mensagens. Use a página oficial como referência. Converta os fusos. Aponte cada divergência com documento, trecho e menor correção. Separe equivalências legítimas e não envie mensagens.</p></details>
<script>go.onclick=()=>{out.textContent=([c0,c1,c2,c3].every((el,j)=>el.checked===[16!==13+3,'/oficina'!=='/oficina',12+3!==13+3,'/turma-antiga'!=='/oficina'][j])?'Acertou. ':'Revise o lembrete. ')+'Dois conflitos no documento 03.';why.textContent='16h UTC equivalem a 13h em Brasília. O convite está correto. No lembrete, substitua 12h por 13h e /turma-antiga por /oficina.'}</script><details><summary>Conferir a resposta real do Astra</summary><p>O convite internacional está correto: 16h UTC equivale a 13h em Brasília, e o caminho /oficina coincide com o oficial.<br><br>O lembrete tem duas divergências:<br>- Horário: corrigir 12h para 13h (Brasília).<br>- Caminho: substituir /turma-antiga por /oficina.</p><a href="oficina.txt">oficina.txt</a></details><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
