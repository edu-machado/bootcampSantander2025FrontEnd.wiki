# Estruturando seu HTML + Formatações

Nesta seção, você aprenderá como organizar e estilizar seu conteúdo no HTML utilizando diferentes tags de formatação, agrupamento e apresentação visual, além de entender sobre cores e como aplicá-las em sua página web.

---

## Formatando Textos

HTML oferece várias tags para **destacar, enfatizar ou modificar a aparência do texto**:

- `<strong>` → aplica **ênfase forte** ao texto (geralmente negrito).  
- `<b>` → apenas deixa o texto **em negrito**, sem ênfase semântica.  
- `<i>` → deixa o texto em **itálico**.  
- `<u>` → sublinha o texto.  
- `<mark>` → marca o texto, como se fosse um **highlight**.  
- `<sup>` → texto em **expoente** (acima da linha).  
- `<sub>` → texto em **índice** (abaixo da linha).  
- `<blockquote>` → citação em bloco, ideal para destacar trechos de outras fontes.  

**Exemplo:**

```html
<p>Este é um texto <strong>importante</strong> e <i>em destaque</i>.</p>
<p>Matemática: E = mc<sup>2</sup></p>
<blockquote>“O conhecimento é a base do progresso.”</blockquote>
````

Formatando Textos com ``<font>``
A tag ``<font>`` é obsoleta, mas ainda pode ser utilizada para alterar a aparência do texto em navegadores antigos.

Atributos principais:

color → define a cor do texto.

face → define a família da fonte.

size → define o tamanho da fonte.

Exemplo:

````html
<font color="red" face="Arial" size="4">Texto em vermelho com Arial</font>
````

Tag ``<div>`` e `<span>`
`Essas tags são usadas para agrupamento e estilização de blocos ou trechos de texto:

``<div>`` → cria blocos de conteúdo, geralmente usados para seções.

``<span>`` → aplica formatação inline em pequenas partes do texto.

Exemplo:

````html
<div class="container">
    <p>Este é um parágrafo dentro de um container.</p>
    <span style="color:blue;">Texto destacado em azul.</span>
</div>
````

Tag `<fieldset>` O ``<fieldset>`` é utilizado para agrupamento de elementos de formulário, geralmente com uma legenda (``<legend>``).

Exemplo:

<fieldset>
    <legend>Informações Pessoais</legend>
    <label>Nome: <input type="text"></label>
    <label>Email: <input type="email"></label>
</fieldset>

Tag ``<embed>``
A tag ``<embed>`` permite incluir conteúdo externo, como PDFs, vídeos ou outros arquivos multimídia.

Exemplo:

``<embed src="documento.pdf" type="application/pdf" width="600" height="400">
Tag <iframe>
O <iframe> permite incorporar páginas web ou conteúdos externos dentro da página.
``
Exemplo:


``<iframe src="https://www.wikipedia.org" width="800" height="400"></iframe>``

Resenha sobre Cores
HTML e CSS permitem aplicar cores de diferentes formas:

RGB → combina valores de Red, Green e Blue (0-255).
Ex: rgb(255,0,0) → vermelho puro.

HEX → formato hexadecimal de cores. Ex: #FF0000 → vermelho.

HSL → matiz (Hue), saturação (Saturation), luminosidade (Lightness). Ex: hsl(0, 100%, 50%).

RGBA → RGB com transparência (Alpha). Ex: rgba(255,0,0,0.5).

HSLA → HSL com canal Alpha. Ex: hsla(120, 100%, 50%, 0.3) → verde transparente.

Exemplo:

``
<p style="color: rgb(255,0,0);">Texto em RGB</p>
<p style="color: #00FF00;">Texto em HEX</p>
<p style="color: hsl(240,100%,50%);">Texto em HSL</p>``
