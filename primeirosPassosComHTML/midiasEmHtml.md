Trabalhando com Mídias utilizando HTML

HTML oferece tags específicas para inserir e controlar mídias em suas páginas.

Tag ``<img>``

Usada para inserir imagens. Sempre utilize o atributo alt para acessibilidade.

Exemplo:
``
<img src="imagem.jpg" alt="Descrição da imagem" width="300">``

Tag ``<audio>``

Permite reproduzir arquivos de áudio. Pode incluir controles para play, pause, volume.

Exemplo:

`<audio controls>
  <source src="musica.mp3" type="audio/mpeg">
  Seu navegador não suporta áudio.
</audio>`

Tag ``<video>
``
Usada para incorporar vídeos. Também suporta controles nativos.

Exemplo:


<video width="640" height="360" controls>
  <source src="video.mp4" type="video/mp4">
  Seu navegador não suporta vídeo.
</video>

Tag ``<track>``

A ``<track>`` adiciona legendas ou transcrições a vídeos.
Exemplo:

<video controls>
  <source src="video.mp4" type="video/mp4">
  <track src="legenda.vtt" kind="subtitles" srclang="pt" label="Português">
</video>

Tag ``<iframe>`` para mídias

Além de páginas, o ``<iframe>`` pode ser usado para incorporar vídeos de plataformas externas, como YouTube.

Exemplo:

``<iframe width="560" height="315" src="https://www.youtube.com/watch?v=alNJiR6R5aU&list=RDalNJiR6R5aU&start_radio=1" `title="Video YouTube" frameborder="0" allowfullscreen></iframe>``
