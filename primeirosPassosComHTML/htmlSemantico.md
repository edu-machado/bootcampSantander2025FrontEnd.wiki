# Entendendo HTML Semântico

HTML semântico utiliza tags que descrevem claramente o conteúdo, facilitando a leitura por humanos e máquinas, além de melhorar acessibilidade e SEO.

Melhorias nas versões do HTML

Novos elementos criados: ``<main>``, ``<header>``, ``<footer>``, ``<section>``, ``<article>``, ``<aside>``, ``<figure>``, ``<figcaption>``.

Elementos descartados: ``<font>, <center>, <big>, <strike>`` e outros elementos obsoletos.

Acessibilidade

Acessibilidade garante que todas as pessoas possam acessar seu conteúdo:

img alt → texto alternativo para imagens, essencial para leitores de tela.

aria-* → atributos WAI-ARIA para melhorar navegação assistiva.

Web Scraping

Técnicas de coleta de dados de páginas web:

Crawler → robô que percorre páginas para indexação ou extração de dados.

Googlebot → crawler do Google que analisa páginas para SEO.

Principais Tags Semânticas

Estrutura geral: ``<main>, <header>, <footer>``

Navegação e seções: ``<nav>, <section>, <aside>``

Conteúdo independente: ``<article>``

Citações: ``<blockquote>, <q>``

Imagens com legenda: ``<figure>, <figcaption>, <picture>``

Exemplo:

`````<main>
    <header>`
        <h1>Meu Site</h1>
    </header>
    <nav>
        <ul>
            <li><a href="#sobre">Sobre</a></li>
            <li><a href="#contato">Contato</a></li>
        </ul>
    </nav>
    <section id="sobre">
        <article>
            <h2>Artigo 1</h2>
            <p>Conteúdo do artigo.</p>
        </article>
    </section>
    <aside>
        <p>Links úteis e anúncios.</p>
    </aside>
    <footer>
        <p>© 2025 Meu Site</p>
    </footer>
</main>
````

Resenha: O que é SEO?

SEO (Search Engine Optimization) é a otimização de páginas para mecanismos de busca, visando melhor posicionamento e visibilidade.

Googlebot → robô que analisa páginas para indexação.

Google Ads → plataforma de anúncios, que também pode influenciar na estratégia de SEO e tráfego pago.
