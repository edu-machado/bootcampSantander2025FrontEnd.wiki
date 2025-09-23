# Criando Tabelas com HTML

Tabelas são usadas para **organizar dados em linhas e colunas**, permitindo a apresentação clara de informações estruturadas.

---

## Sobre Tabelas

Uma tabela HTML é composta por linhas e colunas, podendo incluir cabeçalhos, corpo e rodapé. Elas são ideais para **comparações, listas de preços, resultados e dados tabulares**.

---

## Tag `<table>`

Define a **tabela** em HTML.  
**Exemplo:**

``<table>``
    ``<!-- conteúdo da tabela -->``
``</table>``

Tag ``<tr>``
Representa uma linha da tabela. Todas as células (<td> ou <th>) devem estar dentro de ``<tr>``.
Exemplo:


````html
<tr>
    <td>Celula 1</td>
    <td>Celula 2</td>
</tr>
````

Tag ``<td>`` e ``<th>``
<td> → célula de dados padrão.

<th> → célula de cabeçalho, geralmente em negrito e centralizada.

Exemplo:

````html
<tr>
    <th>Nome</th>
    <th>Idade</th>
</tr>
<tr>
    <td>João</td>
    <td>30</td>
</tr>
````


Tag ``<tbody>``, ``<thead>`` e ``<tfoot>``
Essas tags ajudam a organizar e separar seções da tabela:

<thead> → cabeçalho da tabela.

<tbody> → corpo da tabela (dados principais).

<tfoot> → rodapé da tabela, geralmente para somas ou notas.

Exemplo:

````html

<table>
    <thead>
        <tr><th>Produto</th><th>Preço</th></tr>
    </thead>
    <tbody>
        <tr><td>Caneta</td><td>R$ 2,50</td></tr>
        <tr><td>Caderno</td><td>R$ 15,00</td></tr>
    </tbody>
    <tfoot>
        <tr><td>Total</td><td>R$ 17,50</td></tr>
    </tfoot>
</table>
````


<table>
    <thead>
        <tr><th>Produto</th><th>Preço</th></tr>
    </thead>
    <tbody>
        <tr><td>Caneta</td><td>R$ 2,50</td></tr>
        <tr><td>Caderno</td><td>R$ 15,00</td></tr>
    </tbody>
    <tfoot>
        <tr><td>Total</td><td>R$ 17,50</td></tr>
    </tfoot>
</table>
