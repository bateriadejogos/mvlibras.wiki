# MVLIBRAS
Bem vindo ao wiki MVLIBRAS!

Nesta página iremos introduzir a documentação geral do sistema.

Para utilizar nosso sistema você terá de instalar as seguintes tecnologias, passaremos as mesmas em suas devidas  versões para garantir funcionamento:
* [Python 2.7.8](https://www.python.org/downloads/release/python-278/)
* [Django 1.6.5](https://www.djangoproject.com/download/) -> Instale com o [Pip](https://bootstrap.pypa.io/get-pip.py), depois use o comando `pip install Django==1.6.5`.
* [NLTK 3.0.1](http://www.nltk.org/install.html) -> Deverá instalar também o Numpy, a versão tem de ser relativa ao Python, em nosso caso a 2.7.8, logo você terá de instalar o [numpy-1.8.1-win32-superpack-python2.7](http://sourceforge.net/projects/numpy/files/NumPy/1.8.1/numpy-1.8.1-win32-superpack-python2.7.exe/download) no Windows, no MAC/Unix use o comando `pip install -U numpy==1.8.1` para manter a versão para este aplicativo.

Em caso de erros com o Numpy, execute o seguinte comando `sudo apt-get install python-numpy python-scipy libblas-dev liblapack-dev gfortran python-dev`. Isso irá instalar diversos recursos que possam ser necessários ao Python. Depois execute `sudo pip install numpy --upgrade` e `sudo pip install scipy --upgrade`.

As tecnologias acima são suficientes para rodar a aplicação. Vale ressaltar que além do Python, utilizamos também o HTML5, Javascript e JQuery 2.03 como linguagens de implementação. Bem como as seguintes frameworks e bibliotecas:
* [Semantic-UI](http://semantic-ui.com/) -> utilizada para criar layout responsivos e amigáveis aos usuários.
* [Dicionário INES](http://www.acessibilidadebrasil.org.br/libras/) -> Vídeos em LIBRAS. A biblioteca tem de ser adquirida pelos usuários, não podemos compartilha-la. Mas a aplicação será disposta com algumas palavras, cerca de 1300. O restante deve ser adquirido pelos administradores e alimentada pelos usuários. Vale lembrar que existem diversos dicionários que podem substituir este, dese de que seja em vídeo mp4, com codec H.264 que é recomendável para web (você pode converter os videos a este formato).

Configurações bem sucedidas em instalação Ubuntu Desktop versão 14.04 LST.