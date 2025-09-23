# 📘 Wiki de Estudos – HTML (Trilha DIO)

## 🔹 Introdução ao HTML na prática

### 🛠 Ferramentas utilizadas

- **VS Code** – IDE principal para edição de código  
  - *Live Server (plugin)* → atualiza a página em tempo real ao salvar alterações  
- **Git** – sistema de versionamento de código  
- **GitHub** – repositório remoto para armazenar e compartilhar projetos  
- **Google Chrome** – navegador para testes  
  - *Inspetor de Elementos (DevTools)* → permite visualizar e editar código em tempo real  
- **Notion** – ferramenta para organização de estudos e anotações  

### 🔍 Inspetor de Elementos

Ferramenta presente nos navegadores modernos que permite:  
- Visualizar o código HTML e CSS da página  
- Editar elementos em tempo real para testes  
- Analisar performance e erros no console  

### 🏗 Estrutura básica do HTML

Todo documento HTML segue uma estrutura mínima:  

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Título da Página</title>
    <meta charset="UTF-8">
  </head>
  <body>
    <h1>Olá, mundo!</h1>
    <p>Meu primeiro parágrafo em HTML.</p>
  </body>
</html>
```

### 🏷 Sobre as Tags

Tags são elementos que definem a estrutura e o conteúdo da página

São abertas e fechadas: ```<p>conteúdo</p>```

Algumas são auto-fechadas: ````<img />, <br />````

### 🔖 Atributos das tags

Fornecem informações adicionais para as tags

Exemplo:

```html
<img src="imagem.jpg" alt="Descrição da imagem">
<a href="https://dio.me" target="_blank">Visite a DIO</a>
```

✍️ Textos
Tags básicas para textos:

````html
<h1> ... <h6> → títulos

<p> → parágrafo

<br> → quebra de linha
````

📑 Listas ordenadas e não ordenadas
Ordenada (numerada):

````html
<ol>
  <li>Item 1</li>
  <li>Item 2</li>
</ol>
````

Não ordenada (com marcadores):

````html
<ul>
  <li>Item A</li>
  <li>Item B</li>
</ul>
````

🔗 Links
Criados com a tag ````<a>````

````html
<a href="https://dio.me" target="_blank">Ir para a DIO</a>
````