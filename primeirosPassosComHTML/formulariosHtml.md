# Trabalhando com Formulários em HTML

Formulários são fundamentais para capturar dados de usuários em páginas web.  
Eles permitem criar campos de entrada, botões de ação e elementos de seleção.

---

## `<form>`
- Define o formulário na página.
- Contém todos os campos de entrada e botões.
- Pode ter atributos importantes:
  - `action` → URL para onde os dados serão enviados.
  - `method` → método HTTP de envio (`GET` ou `POST`).

---

## `<input>`
- Usado para criar campos de entrada.
- Tipos mais comuns:
  - `text` → texto simples.
  - `password` → senha (caracteres ocultos).
  - `email` → validação de e-mail.
  - `number` → entrada numérica.
  - `date` → seleção de data.
  - `file` → upload de arquivos.

---

## Checkbox

- Permite selecionar **múltiplas opções** independentes.  

```html
<input type="checkbox" name="interesse" value="html"> HTML
<input type="checkbox" name="interesse" value="css"> CSS
````

Radio
Permite selecionar apenas uma opção dentro de um grupo.

````html
<input type="radio" name="genero" value="masculino"> Masculino
<input type="radio" name="genero" value="feminino"> Feminino
<button>
````

Define botões de ação.

Tipos:

submit → envia o formulário.

reset → limpa os campos.

button → botão genérico para scripts.

````html
Copiar código
<button type="submit">Enviar</button>
<button type="reset">Limpar</button>
<select>
````

Cria uma lista suspensa (dropdown).

````html
<select name="cidade">
  <option value="sp">São Paulo</option>
  <option value="rj">Rio de Janeiro</option>
</select>
<textarea>
````

Campo para texto livre e de várias linhas.

````html
<textarea name="mensagem" rows="4" cols="30"></textarea>
````