# Construir desde cero · ¿Qué horario es el correcto?

Un taller ficticio tiene tres avisos. ¿Puedes descubrir qué cambia cuando los horarios usan zonas horarias distintas?

```text
Haz una predicción → kit/index.html → Mira el resultado en el kit → Comprueba el límite
```

## Construcción

Crea una carpeta vacía. Guarda en ella el bloque completo de abajo como index.html. Abre el archivo en el navegador. Si prefieres reconstruir la página en lugar de copiarla, dale a tu agente la solicitud de abajo y el bloque de código como referencia. Los datos de la página ya están incluidos en el código. Para que funcionen los enlaces a las hojas de cálculo, guarda los archivos de la lista de descargas en la misma carpeta.

1. Crea kit/index.html en una carpeta vacía. Registra en filas distintas los tres avisos de la solicitud de abajo, con la hora, la zona horaria y la ruta. Suma tres horas a los horarios de Brasilia para obtener el tiempo universal (UTC). Comprueba que las 13:00 se conviertan en las 16:00 y las 12:00 en las 15:00.
2. Compara la hora normalizada y la ruta de cada aviso con la referencia. Crea una casilla para cada campo de los dos avisos. Al comprobar las respuestas, compara las cuatro casillas con el resultado calculado. Prueba primero con todas las casillas marcadas y después solo con las de los dos campos del recordatorio.

## 1 · 🧠 Abre el ejemplo en el navegador

Copia el ejemplo de abajo para crear la página. Para obtener la versión lista para usar, ve al repositorio. Ejecuta el comando localmente desde la raíz del proyecto. Abre la dirección que aparece abajo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-produtividade.git
cd astra63-produtividade
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construcción

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. La invitación oficial confirma las 13 h en Brasilia y la ruta /oficina. Compara todos los avisos con la invitación. El recordatorio adelanta el taller una hora y apunta a /turma-antiga. Corregir solo la hora deja al alumno sin saber adónde ir.
- [guia/es/index.html](guia/es/index.html) · Paso a paso
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Solicitud para el agente

> Compara estos avisos del mismo sábado. Referencia oficial a las 13:00, hora de Brasilia (UTC−3), /oficina. Invitación a las 16:00 UTC, /oficina. Recordatorio a las 12:00, hora de Brasilia, /turma-antiga. Enumera las discrepancias de horario y de dirección, con sus correcciones. Conserva las equivalencias válidas. No envíes mensajes.

## 4 · ⚙️ Prueba de aceptación

Marca los campos que parezcan incorrectos. Comprueba el resultado antes de leer la explicación.

| Escenario | Resultado | Interpretación |
|---|---|---|
| Invitación|16 h UTC|Mismo instante |
| Recordatorio|12 h de Brasilia|Una hora antes |

Marca solo los campos del recordatorio para verificar la corrección. Deja intacta la invitación internacional.

## 5 · 🧠 Límites

Normaliza las zonas horarias y conserva el día. Pide al agente que cite los dos fragmentos que discrepan antes de sugerir un cambio.
<!-- local-kit -->
## Código completo

> Crea una página HTML independiente con los datos y las interacciones de la referencia. Usa únicamente HTML, CSS y JavaScript locales. Antes de terminar, ejecuta la prueba de aceptación de abajo en pantallas pequeñas y grandes.

Archivos para descargar · [index.html](kit/index.html) · [oficina.txt](kit/oficina.txt)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Qual horário vale?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>01 — 04</span></header><h1>Qual horário vale?</h1><p>Marque cada informação que precisa mudar nos avisos da oficina fictícia. UTC é o horário universal. Brasília fica três horas atrás.</p><section><article><b>01 / Página oficial</b><br>Oficina de sábado · 13h Brasília (UTC−3) · /oficina</article><article><b>02 / Convite internacional</b><br>Mesmo sábado · 16h UTC · /oficina</article><article><b>03 / Lembrete</b><br>Mesmo sábado · 12h Brasília · /turma-antiga</article></section>
<fieldset><legend>O que corrigir?</legend><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c0">Horário do convite</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c1">Link do convite</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c2">Horário do lembrete</label><label style="display:flex;align-items:center"><input style="width:24px;height:24px" type="checkbox" id="c3">Link do lembrete</label></fieldset><br><button id="go">Conferir auditoria</button><output id="out" aria-live="polite"></output><p id="why"></p>
<details><summary>Pedido para testar outro modelo</summary><p>Compare estes avisos do mesmo sábado. Referência oficial às 13h de Brasília (UTC−3), /oficina. Convite às 16h UTC, /oficina. Lembrete às 12h de Brasília, /turma-antiga. Liste os conflitos de horário e endereço, com as correções. Preserve equivalências legítimas. Não envie mensagens. Use a página oficial como referência. Converta os fusos. Aponte cada divergência com documento, trecho e menor correção. Separe equivalências legítimas e não envie mensagens.</p></details>
<script>go.onclick=()=>{out.textContent=([c0,c1,c2,c3].every((el,j)=>el.checked===[16!==13+3,'/oficina'!=='/oficina',12+3!==13+3,'/turma-antiga'!=='/oficina'][j])?'Acertou. ':'Revise o lembrete. ')+'Dois conflitos no documento 03.';why.textContent='16h UTC equivalem a 13h em Brasília. O convite está correto. No lembrete, substitua 12h por 13h e /turma-antiga por /oficina.'}</script><details><summary>Conferir a resposta real do Astra</summary><p>O convite internacional está correto: 16h UTC equivale a 13h em Brasília, e o caminho /oficina coincide com o oficial.<br><br>O lembrete tem duas divergências:<br>- Horário: corrigir 12h para 13h (Brasília).<br>- Caminho: substituir /turma-antiga por /oficina.</p><a href="oficina.txt">oficina.txt</a></details><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
